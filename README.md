# Qubership Testing Platform Newman Collections Runner

## Description of CI/CD process

### Main flow

```mermaid
flowchart TD
    subgraph p_cicd_pipeline["Project CI/CD Pipeline"]
        direction LR
        git_job1(("Prepare<br>Env"))
        git_job2(("Deploy<br>Apps"))
        git_job3(("Env<br>Check"))
        git_job4(("Run<br>Newman<br>Test"))
        git_job1 --> git_job2 --> git_job3 --> git_job4
    end

    subgraph p_argo_pipeline["Project Argo Pipeline"]
        direction LR
        argo_job1["Get Input EnvVars
            ENV_NAME
            GIT_COLLECTIONS_REPO_URL
            GIT_COLLECTIONS_BRANCH
            GIT_TOKEN
            TEST_PARAMS
        "]
        argo_job2(("Deploy<br>Runner"))
        argo_job3(("Launch<br>Newman<br>Runner"))
        argo_job1 --> argo_job2 --> argo_job3
    end

    subgraph atp_newman_runner["ATP Newman Runner"]
        direction LR
        runner_step1["Get Input EnvVars
            S3_API_HOST
            S3_ACCESS_KEY
            S3_SECRET_KEY
            S3_BUCKET
            S3_TYPE
            S3_UI_URL
            CURRENT_DATE
            CURRENT_TIME
            REPORT_VIEW_HOST_URL
        "] -->
        runner_step2["Check EnvVars and
            extract TEST_PARAMS
        "] -->
        runner_step3["Download Git
            repository"] -->
        runner_stepX["Launching Newman
            collections
        "] -->
        runner_step4["Uploading
            results to S3
        "]
    end

    p_cicd_pipeline --> p_argo_pipeline --> atp_newman_runner
```

### Variables description

#### Input for Project Argo Pipeline

- __ENVIRONMENT_NAME__ - Optional. Environment name (S3/report path label). Defaults to `local`
- __PROJECT_ID__ - Project identifier from the orchestrator, used as-is in the `X-B3-TraceId` header. See [OpenTelemetry (B3) trace headers](#opentelemetry-b3-trace-headers). When it or `RUN_ID` is not set, the headers are skipped with a warning in the job log
- __RUN_ID__ - Test run identifier from the orchestrator, used as-is in the `X-B3-TraceId` header. See [OpenTelemetry (B3) trace headers](#opentelemetry-b3-trace-headers)
- __NEWMAN_ENVIRONMENT_FILE__ - Optional. Postman environment file path for `execution_list` format.
  Newman always runs with the rendered `environment-configuration.json` (a Postman environment produced from the repository template).
  When this variable is unset, that rendered file is used as-is. When it is set, the file is merged into the rendered environment:
  `values` are combined by key (template-only keys stay; the same key keeps the Newman file's `value`, `type`, and `enabled`),
  and other top-level keys from the file overwrite the rendered file.
  A relative path is resolved from the cloned repository root. Missing or invalid JSON fails the job.
  If no template was rendered, the Newman file is written to `environment-configuration.json`
- __ATP_ENVGENE_CONFIGURATION__ - Optional. Contents of the rendered `environment-configuration.json` after `${VAR}` substitution. For this runner that file is a Postman environment. Refreshed after a `NEWMAN_ENVIRONMENT_FILE` merge. Empty when no template was rendered and no merge ran
- __EXTRA_VARS__ - Optional. Semicolon/comma-separated `KEY=VALUE` pairs injected into the runner (e.g. `COMMON_ENVIRONMENT=true;NEWMAN_FLAGS=--insecure`). Prefer `;` between pairs when values contain spaces
- __COMMON_ENVIRONMENT__ - Optional. When using `execution_list`, set via `EXTRA_VARS` (or env). Truthy values: `true`, `1`, `yes` (case-insensitive). Enables env chaining across collections
- __NEWMAN_FLAGS__ - Optional. When using `execution_list`, Newman CLI flags via `EXTRA_VARS` (or env), e.g. `--insecure --delay-request 100` or `--working-dir path/to/files`. JSON `flags` are ignored for this format. When `NEWMAN_FLAGS` contains `--working-dir`, it overrides `TEST_PARAMS` `working-dir`
- __MAVEN_BUILD__ - Optional. When `true` / `1` / `yes` (case-insensitive) via `EXTRA_VARS` (or env), runs `mvn install -Dmaven.wagon.http.ssl.insecure=true -s ./settings.xml` in the cloned collections repository before tests. Requires `settings.xml` at the clone root. Preferred over legacy `TEST_PARAMS.maven_build`; if both are set, env wins and a warning is logged
- __ATP_TESTS_GIT_REPO_URL__ - Git repository URL
- __ATP_TESTS_GIT_REPO_BRANCH__ - Branch to clone
- __ATP_TESTS_GIT_TOKEN__ - Git access token
- __ATP_TESTS_GIT_MODULES_IGNORE__ - Optional boolean. Set to `true` to skip Git submodule initialization; set to `false` (the default) to initialize submodules recursively. Files stored in skipped submodules will not be available. Only `true` and `false` are supported
- __ATP_TESTS_GIT_SPARSE_PATHS__ - Optional. Opt-in partial clone for repositories that mix service code with tests. When unset (the default), the full shallow clone is used. Accepted values:
  - `auto` - directories are derived from `TEST_PARAMS.execution_list` (`name` and `env` of each entry; a file contributes its parent directory)
  - a comma-separated list of paths, e.g. `tests/smoke,environments/local.json`
  - Only the blobs under the requested directories (plus root-level files) are downloaded. Submodules are initialized only when they lie under those directories.
  - Sparse mode is skipped (full clone is used) when `MAVEN_BUILD` is enabled, when any entry is `all`, or when a path is absolute or contains `..`.
  - If the Git server does not support partial clone, or the sparse clone fails, the runner logs a warning and falls back to the full shallow clone.
  - The clone mode and size (`.git` and total) are logged after the clone.
- __TEST_PARAMS__ - JSON which contains parameters for collections execution. See `TEST_PARAMS example` and `TEST_PARAMS description` section

#### Input for ATP Newman Runner

Storage variables are optional for local runs. Upload to S3 is enabled only when `ATP_STORAGE_USERNAME`, `ATP_STORAGE_PASSWORD`, `ATP_STORAGE_SERVER_URL` and `ATP_STORAGE_BUCKET` are all set. If any of them is missing, the upload is skipped and results stay in `/tmp/clone/allure-results` and `/tmp/clone/attachments`.

- __ATP_STORAGE_SERVER_URL__ - Optional. MinIO API host (required only for upload)
- __ATP_STORAGE_USERNAME__ - Optional. S3 access key (required only for upload)
- __ATP_STORAGE_PASSWORD__ - Optional. S3 secret key (required only for upload)
- __ATP_STORAGE_BUCKET__ - Optional. S3 bucket name (required only for upload)
- __ATP_STORAGE_PROVIDER__ - Optional. Storage type (`aws`, `minio`, `s3` or `gcs`), default `minio`. The value is trimmed and lower-cased
- __ATP_STORAGE_SERVER_UI_URL__ - Optional. S3 UI URL, used to build result links (not used for `gcs`)
- __ATP_STORAGE_REGION__ - Optional. Region passed to s5cmd; for `gcs` defaults to `auto`
- __STORAGE_DEBUG__ / __DEBUG_MODE__ - Optional. `true` prints the full s5cmd output and debug log instead of hiding it
- __STORAGE_PREFLIGHT__ - Optional. `true` uploads a tiny probe file before the tests start and reports whether credentials/endpoint/bucket work

##### Google Cloud Storage (`ATP_STORAGE_PROVIDER=gcs`)

Uses the S3-compatible API with an HMAC key (Cloud Storage > Settings > Interoperability):

- `ATP_STORAGE_PROVIDER=gcs`
- `ATP_STORAGE_SERVER_URL=https://storage.googleapis.com`
- `ATP_STORAGE_USERNAME` - HMAC access key (`GOOG1E...`)
- `ATP_STORAGE_PASSWORD` - HMAC secret (40 characters)
- `ATP_STORAGE_BUCKET` - bucket name; the HMAC service account needs write access to it
- `ATP_STORAGE_GCS_PROJECT` - Optional. Appended to console links as `?project=...`
- `ATP_STORAGE_GCS_CONSOLE_URL` - Optional. Console base URL, default `https://console.cloud.google.com/storage/browser`

Links are printed as `https://console.cloud.google.com/storage/browser/<bucket>/Result/<env>/<date>/<time>/allure-results/`.
The `Report view` link still comes from `ATP_REPORT_VIEW_UI_URL`.
- __CURRENT_DATE__ - Optional. Format `YYYY-MM-DD`, example: `2025-07-30`
- __CURRENT_TIME__ - Optional. Format `HH:MM:SS`, example `23:45:12`

#### TEST_PARAMS Example (execution_list — preferred)

Bruno/Playwright-style format. Collection paths are a comma-separated string in `name`. An optional Postman env file, common-env chaining, and CLI flags come from `NEWMAN_ENVIRONMENT_FILE` / `COMMON_ENVIRONMENT` / `NEWMAN_FLAGS`, not from JSON. When `NEWMAN_ENVIRONMENT_FILE` is set, it is merged into the rendered `environment-configuration.json`, and Newman runs with that rendered file.

```json
{
  "execution_list": [
    {
      "type": "newman",
      "name": "project_name/Acquire_Token.postman_collection.json,project_name/Smoke_AgreementManagement.postman_collection.json"
    }
  ],
  "env_vars": {
    "cluster": ".k8s-dev123.k8s.test.somedomain.com",
    "namespace": "project-name-ns123"
  }
}
```

To run every Postman collection in the cloned repository, set `name` to `all`. The keyword is case-insensitive and must be the only collection value:

```json
{
  "execution_list": [
    { "type": "newman", "name": "all" }
  ]
}
```

It recursively discovers `*.postman_collection.json` files, excluding `.git` and `node_modules`.

With:

```bash
ENVIRONMENT_NAME=dev
NEWMAN_ENVIRONMENT_FILE=environment/dev_env.postman_environment.json
EXTRA_VARS=COMMON_ENVIRONMENT=true;NEWMAN_FLAGS=--insecure --working-dir project_name/files
```

GitLab/ATP3 pipelines typically hardcode `TEST_PARAMS` to only `execution_list`, so set working directory via `NEWMAN_FLAGS` (as above), not JSON.

If both `execution_list` and `collections` are present, `execution_list` wins and `collections` is ignored (warning logged).

#### TEST_PARAMS Example (legacy collections)

```json
{
  "collections":[
    "project_name/Acquire_Token.postman_collection.json",
    "project_name/Smoke_AgreementManagement.postman_collection.json"
  ],
  "env":"environment/dev_env.postman_environment.json",
  "common_environment": false,
  "env_vars":{
    "core_url":"http://core-project-123.k8s-dev123.k8s.test.somedomain.com",
    "conf-url":"http://configuration-service-project-123.k8s-dev123.k8s.test.somedomain.com",
    "cluster":".k8s-dev123.k8s.test.somedomain.com",
    "namespace":"project-name-ns123",
    "private-gw":"http://private-gateway-project-123.k8s-dev123.k8s.test.somedomain.com",
    "project":"project-name",
    "protocol":"https://",
    "public-gw":"http://public-gateway-project-123.k8s-dev123.k8s.test.somedomain.com",
    "tenant_name":"some_tenant"
  },
  "maven_build": true,
  "working-dir": "project_name/files",
  "flags": [
    "--insecure",
    "--export-environment env1.yaml"
  ]
}
```

The legacy format also supports `"collections": ["all"]` with the same standalone-only rule.

#### TEST_PARAMS description

- __execution_list__ - Preferred. Array of `{ "type": "newman", "name": "path1,path2" }`. Only `type: newman` is supported. `name` is a comma-separated list of collection paths, or the standalone `all` keyword to discover every Postman collection
- __collections__ - Legacy. List of relative paths to collection files (`newman run {path}`), or `["all"]` to discover every Postman collection
- __flags__ - Legacy `collections` format only. For `execution_list`, use `NEWMAN_FLAGS` via `EXTRA_VARS`
- __env_vars__ / __globals__ - Top-level for both formats; converted to `--env-var` / `--globals`
- __working-dir__ - Top-level for both formats; passed through as Newman `--working-dir`. Used so file uploads in collections resolve relative to a known path. For GitLab/ATP3 (`execution_list` with hardcoded `TEST_PARAMS`), set via `EXTRA_VARS` → `NEWMAN_FLAGS=--working-dir <path>` instead. If both are set, `NEWMAN_FLAGS` wins
- __env__ / __common_environment__ - Legacy `collections` format only. For `execution_list`, use `NEWMAN_ENVIRONMENT_FILE` and `COMMON_ENVIRONMENT` instead
- __maven_build__ - Legacy. Boolean; when `true`, runs Maven install after clone (same as `MAVEN_BUILD`). Prefer `MAVEN_BUILD` via `EXTRA_VARS`. Requires `settings.xml` at the clone root; missing file or `mvn` failure fails the job

## OpenTelemetry (B3) trace headers

The runner stamps every request in a collection with B3 trace headers, so a tail-sampling collector can group the
calls one collection makes under a single trace.

| Header         | Value                                               | Scope                              |
|----------------|-----------------------------------------------------|------------------------------------|
| `X-B3-TraceId` | `<PROJECT_ID><RUN_ID><testcase_id>` (13 characters) | Fixed for the whole collection run |
| `X-B3-SpanId`  | 16 lowercase hex characters                         | Fresh on every request             |
| `X-B3-Sampled` | `1`                                                 | Always                             |

`PROJECT_ID` and `RUN_ID` are used as-is from the orchestrator; `testcase_id` is a random 5-character hex value the
runner generates once per collection run, since one Newman collection is one test case.

No change to your collection is required. Before each run, the runner adds a collection-level pre-request script to
the collection file in the temporary clone. It runs ahead of any collection-level pre-request script your collection
already defines, so a script of your own can still override the headers. The trace ID is passed to Newman as the
global variable `X_B3_TRACE_ID`, so your scripts can read it with `pm.globals.get('X_B3_TRACE_ID')`, for example to
log it or assert on it. Because it is a global variable, it is not written into the environment file that
`COMMON_ENVIRONMENT` chains from one collection to the next.

Headers are skipped, with a warning in the job log, when `PROJECT_ID` or `RUN_ID` is not set.

## Reporting

During the collection run, reports are generated in four formats: CLI, JSON, HTML, and Allure.

- CLI - Performs logging to the console. Required for local debugging of the service itself, as well as debugging of the collection.
- JSON - This is a built-in Newman logger that writes results to a JSON file. It is convenient for automated parsing of results.
- HTML - A static interactive report includes an execution summary and pass rate, detailed information for each request (status, assertions, timings, sizes), request/response bodies, variables, and logs. Provides filters (e.g., “failed only”), search, collapsible sections, and (with history enabled) simple trend charts. Useful to open in a browser and publish as a CI artifact.
- Allure - A system for visually displaying the results of collection runs. Ideal for visual analysis of automated test results by humans.

## Local Build

This guide explains how to prepare your local machine to run the service and Newman tests with reports.

## 1) Prerequisites
- __Node.js LTS__ (includes `npm`). Check:
  ```bash
  node -v && npm -v
  ```
- __Git__ (to use Git Bash / PowerShell).

## 2) Install CLI utilities: `jq` and `s5cmd`
Recommended on Windows: install via __Scoop__¹
```powershell
# Install Scoop (if not installed)¹
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
iwr -useb get.scoop.sh | iex

# Install jq and s5cmd
scoop install jq s5cmd
```

Alternatives:
```powershell
# Winget
winget install jqlang.jq
winget install peak.s5cmd

# Chocolatey
choco install jq
choco install s5cmd
```

Verify:
```bash
jq --version
s5cmd --version
```

> __Git Bash note:__ if commands aren’t visible, add Scoop shims to PATH:

## 3) Install project dependencies
In the repository root:
```bash
npm install
```

## 4) Newman reporters (Allure / json-summary / htmlextra)
If you see errors like “could not find <reporter>”, install Newman and reporters __globally__ (quick fix for local dev):
```bash
npm i -g newman newman-reporter-allure newman-reporter-json-summary newman-reporter-htmlextra
```

## 5) Troubleshooting
- __newman: could not find "<reporter>"__ → install reporters where Newman runs
  (use the global command above, or add reporters to `devDependencies` and run with `npx`).
- __jq: command not found__ → install via Scoop/Winget/Choco; re-open terminal.
- __s5cmd: command not found__ → ensure it’s installed and visible in PATH (see note above).
- __Invalid JSON errors__ → ensure `local_test_params.json` is valid UTF-8 without BOM and without comments/trailing commas.

## Local Run Collections without reports (via `local_start.sh`)

Below are minimal steps to run Newman collections locally via the prepared script.

### Pre-step: Prepare test data (REQUIRED)
Before running `local_start.sh`, you __must__ prepare test data for conversion:
1. Create/modify file `tools/local_test_params.json` and fill it with test data
2. Download the collection(s) and environment(s) you need to run into the local-collection folder. The paths to the collections and environment(s) must match the contents of file `tools/local_test_params.json`


__Example content for `tools/local_test_params.json`:__
```json
{"collections":["project_name/Acquire_Token.postman_collection.json""],"env":"environment/dev_env.postman_environment.json","env_vars":{"cluster":".k8s-dev123.k8s.test.somedomain.com","namespace":"project-name-ns123"},"flags":["--insecure"]}
```

### Quick Start
```bash
# from repository root

# Prepare test data
#    - create ./tools/local_test_params.json with project/job data (see example above)
# Then run
./local_start.sh
```

### What `local_start.sh` does
1. Enables strict Bash mode (`set -euo pipefail`) and defines a helper to validate JSON via `jq`.
2. Loads and validates `tools/local_test_params.json` into `TEST_PARAMS`.
3. Ensures `start_tests.sh` exists at repository root and executes it (actual Newman run and post-processing).

#### Example `tools/local_test_params.json`
Extended example (aligned with your format):
```json
{
  "collections":[
    "project_name/Acquire_Token.postman_collection.json",
    "project_name/Smoke_AgreementManagement.postman_collection.json"
  ],
  "env":"environment/dev_env.postman_environment.json",
  "env_vars":{
    "core_url":"http://core-project-123.k8s-dev123.k8s.test.somedomain.com",
    "conf-url":"http://configuration-service-project-123.k8s-dev123.k8s.test.somedomain.com",
    "cluster":".k8s-dev123.k8s.test.somedomain.com",
    "namespace":"project-name-ns123",
    "private-gw":"http://private-gateway-project-123.k8s-dev123.k8s.test.somedomain.com",
    "project":"project-name",
    "protocol":"https://",
    "public-gw":"http://public-gateway-project-123.k8s-dev123.k8s.test.somedomain.com",
    "tenant_name":"some_tenant"
  },
  "flags": [
    "--insecure",
    "--export-environment env1.yaml"
  ]
}
```

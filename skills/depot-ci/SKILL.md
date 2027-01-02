---
name: depot-ci
description: >
  Migrate, configure, run, and debug Depot CI workflows using `depot ci`, `depot tests`, or
  Depot MCP tools. Use for `.depot/` files, workflow compatibility, secrets, variables, network policies,
  Entire repositories, and CI jobs, logs, test results, artifacts, and metrics.
---

# Depot CI

Depot CI runs GitHub Actions workflows on Depot compute. Load the linked references as needed for detailed flags, output formats, and compatibility rules.

## Depot MCP Tools

Prefer Depot MCP tools to inspect and control runs. Use the CLI for tasks that need a local checkout or terminal: `depot ci migrate`, `depot ci run` with uncommitted changes, and `depot ci ssh`.

The tools act on the organization that the user selected when they connected Depot. If expected runs or workflows are missing, ask the user to confirm which organization they connected.

| Task | Tool |
| ---- | ---- |
| Find runs; filter by status, repository, commit SHA, trigger, or pull request | `list_ci_runs` |
| Find workflow executions | `list_ci_workflows` |
| Read a run's repository, trigger, and timestamps | `get_ci_run` |
| Read a run's workflow, job, and attempt status | `get_ci_run_status` |
| Read one workflow, job, or attempt | `get_ci_workflow`, `get_ci_job`, `get_ci_job_attempt` |
| Read job logs, by `attemptId` or by `jobId` for the latest attempt | `get_ci_job_attempt_logs` |
| Group a failure and get a suggested fix | `get_ci_failure_diagnosis` |
| Read a job's step summary | `get_ci_job_summary` |
| Read CPU and memory use | `get_ci_run_metrics`, `get_ci_job_metrics`, `get_ci_job_attempt_metrics` |
| List artifacts and get a download link that expires after 5 minutes | `list_ci_artifacts`, `get_ci_artifact_download_url` |
| Read parsed test results | `list_test_results` |
| Rank flaky or slow tests | `list_test_analytics` |
| Start a run from a repository, commit, workflow, or job | `start_ci_run` |
| Dispatch a `workflow_dispatch` workflow with inputs | `dispatch_ci_workflow` |
| Cancel a run, workflow, or job | `cancel_ci_run`, `cancel_ci_workflow`, `cancel_ci_job` |
| Retry one job, retry failed jobs and their dependents, or rerun a workflow | `retry_ci_job`, `retry_failed_ci_jobs`, `rerun_ci_workflow` |
| Answer a running input job | `submit_ci_job_input` |
| Read or change secret names, variants, and selectors | `list_secrets`, `get_secret`, `get_secret_variant`, `list_secret_attributes`, `update_secret_variant_metadata` |
| Delete a secret or one variant | `delete_secret`, `delete_secret_variant` |
| Search the Depot documentation | `search_docs` |

To investigate a failed run, call `list_ci_runs` with a failed status, then `get_ci_failure_diagnosis` for the run. Read `get_ci_job_attempt_logs` for the jobs it names. After a fix, call `retry_failed_ci_jobs` on the workflow.

`start_ci_run` runs committed code. To test workflow YAML that is not committed, pass the complete file contents in `workflowContent` instead of `workflow`.

The tools never return or accept secret values, and there are no tools for CI variables. Do not ask the user to paste a secret value or a Depot token into the conversation. To add a secret or a variable, or to change a value, the user runs `depot ci secrets add` or `depot ci vars add` in their own terminal, or uses the Depot dashboard.

Before calling a tool that starts, cancels, retries, changes, or deletes something, or `submit_ci_job_input`, state what it will change. Call it only when the user asked for that change or confirms it. An input job can be an approval step for a deployment, so submit only the values that the user chose.

## Common flags

Nearly every `depot ci` command (and `depot tests`) accepts:

- `--org <id>`: organization ID, required when the user belongs to multiple organizations (see Org Context Check below).
- `--token <token>`: Depot API token.
- `-o, --output json`: machine-readable output, useful for agents and scripting. Most `depot ci` subcommands accept the `-o` shorthand, but `depot tests`, `depot ci secrets`, and `depot ci vars` accept only the long `--output` form.

Reference flag tables omit `--org` and `--token`.

## Org Context Check for Multi-Org Users

If a user belongs to multiple organizations, before setup/migration or if CI commands can't find expected workflows, verify Depot org context first:

```bash
depot org show              # Current org ID
depot org list              # Orgs the user belongs to
depot org switch <org-id>   # Option A: switch default org for this shell/session

# Option B: keep current org and target explicitly per command
depot ci run --org <org-id> --workflow .depot/workflows/ci.yml
```

Use `--org <org-id>` when the workflow/repo lives in a different org than the current default.

## Getting Started

For Entire repositories, use the connection and migration steps in `references/entire.md`. The steps below cover GitHub.

### 1. Install the Depot Code Access GitHub App

Depot dashboard → Settings → GitHub Code Access → Connect to GitHub. (If you've used Claude Code on Depot, this may already be installed.)

### 2. Migrate workflows

```bash
depot ci migrate
```

This interactive wizard:

1. Checks that the Depot Code Access app is installed and configured.
1. Discovers all workflows in `.github/workflows/` and analyzes each for Depot CI compatibility.
1. Copies selected workflows to `.depot/workflows/` with inline corrections and comments, and copies local actions from `.github/actions/` to `.depot/actions/`.
1. Detects secrets and variables referenced in workflows and prints next steps for importing them.

Your `.github/` directory is untouched, so workflows run in both GitHub and Depot simultaneously. **Warning:** workflows that cause side effects (deploys, artifact updates) will execute twice.

### 3. Import secrets and variables

```bash
depot ci migrate secrets-and-vars
```

This creates and runs a one-shot GitHub Actions workflow on a temporary branch that reads your existing secrets and variables and imports them into Depot CI. You can also add them manually with `depot ci secrets add` / `depot ci vars add` (see Managing Secrets and Variables below).

**For migration detail** (the `preflight`/`workflows`/`secrets-and-vars` subcommands, their flag tables, exactly what gets transformed, and manual setup), read `references/migration.md`.

## Managing Secrets and Variables

Secrets (`${{ secrets.NAME }}`) are encrypted and never readable after creation. Variable values (`${{ vars.NAME }}`) are readable. Both use **variants**: values scoped by `--repo`, `--env`, `--branch`, and `--workflow` selectors. A variant with no selectors applies organization-wide, subject to job trust rules. Manage all four selectors through the CLI.

Secret values come from an interactive prompt, piped stdin, or `KEY=VALUE` bulk pairs (no `--value` flag for secrets). Variable values use `--value`, a prompt, or `KEY=VALUE` pairs.

```bash
# Secrets: add (prompt or piped stdin), list, remove
depot ci secrets add SECRET_NAME                                   # Prompts securely
printf '%s' "$NPM_TOKEN" | depot ci secrets add SECRET_NAME        # From stdin (scripts)
depot ci secrets add SECRET_NAME --repo owner/repo --branch main   # Scoped variant
depot ci secrets list
depot ci secrets remove SECRET_NAME

# Variables: add, list, remove
depot ci vars add VAR_NAME --value "some-value"
depot ci vars add VAR_NAME --value "prod" --repo owner/repo --env production   # Scoped variant
depot ci vars list
depot ci vars remove VAR_NAME
```

Read `references/secrets-and-variables.md` for all flags, `set`/`bulk`/`get`, and variant matching, including pull requests and local runs.

### Credential safety

Treat credentials as sensitive input and never echo them back in outputs.

- For non-interactive flows, pipe secret values via stdin (for example `printf '%s' "$NPM_TOKEN" | depot ci secrets set SECRET_NAME --from-stdin`), not command-line literals.
- Prefer interactive prompts over passing secret values as command arguments. Don't hardcode secrets or tokens in commands, scripts, workflow YAML, logs, or examples.
- In external CI systems, pass Depot credentials from the CI secret store at runtime. Depot CI reserves `DEPOT_TOKEN` and injects a job token for builds, except in untrusted pull request jobs and jobs from cross-repository reusable workflows. Do not create a Depot CI secret named `DEPOT_TOKEN`.
- Avoid force/non-interactive destructive flags unless explicitly requested. Before running credential-affecting commands, confirm scope (org, repo, workflow) and intended target.

## Running Workflows

```bash
# Run a workflow (auto-detects repo from git remotes, applies local uncommitted changes)
depot ci run --workflow .depot/workflows/ci.yml

# Run in a specific org (for multi-org users)
depot ci run --org <org-id> --workflow .depot/workflows/ci.yml

# Run specific jobs only
depot ci run --workflow .depot/workflows/ci.yml --job build --job test

# Trigger a run and stream its logs live
depot ci run --workflow .depot/workflows/ci.yml --job test --follow

# Run a job and connect via SSH
depot ci run --workflow .depot/workflows/ci.yml --job build --ssh

# Debug with a tmate session after step N (requires a single --job)
depot ci run --workflow .depot/workflows/ci.yml --job build --ssh-after-step 3

# Override the auto-detected repository (multiple remotes or no origin)
depot ci run --workflow .depot/workflows/ci.yml --repo owner/repo

# Select Depot Code explicitly for a mirrored repository
depot ci run --workflow .depot/workflows/ci.yml --forge depot
```

The CLI detects GitHub, Origin, Entire, and Depot Code from git remotes. Depot Code is automatic only when all supported remotes use Depot Code; mirrored checkouts use the other forge. Set `--forge` to `github`, `origin`, `entire`, or `depot` to select a forge. Use `--repo <name>` to select a repository. Without a matching remote, also specify `--forge` for non-GitHub repositories. Entire names include the namespace, such as `et/acme/api`; read `references/entire.md` for setup and limits.

Local patches contain unpushed changes relative to the branch's remote state, or changes relative to the default branch for local-only branches. The patch applies after `actions/checkout` for the run's repository, including jobs in same-repository reusable workflows. Download or application failures fail the job. Use the latest CLI, because older versions may still warn that reusable workflow patches are unsupported.

If an external reusable workflow checks out the run's repository, push your changes and run CI from that commit; local patches are rejected. In reusable workflows, move checkout out of a composite action with `continue-on-error`, or remove `continue-on-error`, so patch failures cannot be hidden.

Use `--ssh` / `--ssh-after-step` to start a debug session when launching a new run; both require exactly one `--job` and cannot be combined. Use `depot ci ssh` to connect to an already-running job. Pass `--follow` to stream the triggered run's logs: it follows the single requested job, or selects the only job and prompts when several are running. `--follow` cannot be combined with `--ssh` / `--ssh-after-step`.

## Dispatching Workflows

`depot ci dispatch` triggers a workflow via `workflow_dispatch` from the terminal. Inputs are validated against the workflow's declared input schema (required inputs must be supplied, typed inputs are coerced).

```bash
depot ci dispatch --repo depot/cli --workflow deploy.yml --ref main
depot ci dispatch --repo depot/cli --workflow deploy.yml --ref main \
  --input environment=staging --input dry_run=true
depot ci dispatch --repo depot/cli --workflow deploy.yml --ref main --output json
```

`--workflow` takes the workflow file's **basename** (for example `deploy.yml`), not the full path `.depot/workflows/deploy.yml`, matching GitHub's `workflow_dispatch` API convention. Required flags: `--repo <owner/repo>` (or `<namespace>/<owner>/<repo>` for Entire), `--workflow <filename>`, `--ref <branch-or-tag>`. `--input <key>=<value>` is repeatable.

To dispatch from a Depot CI job, store an organization or user API token as a secret with a non-reserved name, such as `DEPOT_ORG_TOKEN`, and pass it explicitly with `--token`. The built-in job token and job OIDC token cannot start workflow runs.

The `depot.actor` context identifies who created the run; `depot.triggering_actor` identifies who started the current attempt, including retries and reruns. Both expose `kind`, `id`, `email`, and `name`. Actor kinds are `user`, `organization_token`, `service`, and `github`; only users have an email. The corresponding environment variables are `DEPOT_ACTOR_KIND`, `DEPOT_ACTOR_ID`, `DEPOT_ACTOR_EMAIL`, `DEPOT_ACTOR_NAME`, `DEPOT_TRIGGERING_ACTOR_KIND`, `DEPOT_TRIGGERING_ACTOR_ID`, `DEPOT_TRIGGERING_ACTOR_EMAIL`, and `DEPOT_TRIGGERING_ACTOR_NAME`. GitHub actor contexts retain their GitHub meaning.

## Custom Images

Reuse a Depot CI Linux sandbox snapshot as a custom image to skip setup steps. Custom images live in your organization's Depot Registry. Custom images and cache disk mounting are Linux-only.

### Build the image

Add `snapshot:` to a setup job. Depot reuses an existing snapshot when the requested tags exist; otherwise, Depot runs the job and saves the sandbox state to Depot Registry.

```yaml
jobs:
  build-image:
    runs-on: depot-ubuntu-latest
    snapshot: ci-base:v1
    steps:
      - run: sudo apt-get update && sudo apt-get install -y your-tool
```

For advanced configuration, use the expanded `snapshot:` form. The `with:` block configures the underlying `depot/snapshot-action`; for example, `max-age` forces a rebuild after the configured age:

```yaml
jobs:
  build-image:
    runs-on: depot-ubuntu-latest
    snapshot:
      image-name: ci-base
      version: v1
      with:
        max-age: 5d
    steps:
      - run: sudo apt-get update && sudo apt-get install -y your-tool
```

If no version is given, Depot uses the `latest` tag. An explicit version like `v1` tags the snapshot as both `v1` and `latest`, so consumers can pin a version or follow `latest`.

### Use the image

Reference the image in any Depot CI job with the `runs-on` object syntax, specifying `size` and `image` (both required):

```yaml
jobs:
  test:
    runs-on:
      size: 2x8
      image: ci-base
    steps:
      - uses: actions/checkout@v4
```

The `image` value can be a shorthand name like `ci-base` (which Depot expands to `{orgId}.registry.depot.dev/depot/snapshots/ci-base`) or a full Depot Registry reference `{orgId}.registry.depot.dev/some-image`. It must reference an image created by a snapshot job, not an arbitrary image.

Pin a reviewed snapshot with `image: <org-id>.registry.depot.dev/my-ci-image@sha256:<digest>`, using its full 64-character digest from Registry → repository → tag → Details. Keep a tag on snapshots still in use: digest pinning does not prevent retention from deleting them.

Available sizes: `2x8`, `4x16`, `8x32`, `16x64`, `32x128`, `64x256` (CPUs x RAM in GB).

**Constraints:** images get pushed to and must be pulled from the Depot registry (`registry.depot.dev`), external registries are not supported.

## Parallel Steps

Use `parallel:` to run steps concurrently within a Depot CI job. GitHub Actions runners don't support `parallel:`.

Use `parallel:` inside `steps:` with individual steps or `sequential:` groups. Each branch starts from the same job state; step outputs, environment variable, and `$GITHUB_PATH` changes from all branches are merged back when the block completes.

```yaml
# Run lint, typecheck, and tests concurrently
steps:
  - uses: actions/checkout@v4
  - name: Install dependencies
    run: pnpm install
  - parallel:
      - name: Lint
        run: pnpm lint
      - name: Typecheck
        run: pnpm type-check
      - name: Test
        run: pnpm test
```

Use `sequential:` inside `parallel:` to group steps that must run in order within one branch:

```yaml
- parallel:
    - sequential:
        - name: Build
          run: npm run build
        - name: Test
          run: npm test
    - name: Lint
      run: npm run lint
```

Control failure behavior with `fail-fast:`. It defaults to `true` (cancels remaining steps in the block); `false` lets all steps run to completion:

```yaml
- fail-fast: false
  parallel:
    - name: Lint
      run: pnpm lint
    - name: Typecheck
      run: pnpm type-check
```

Set `continue-on-error: true` on an individual step inside a `parallel:` block to absorb that step's failure so the group can still succeed. This differs from `fail-fast:`, which only controls whether the remaining steps are cancelled when a failure occurs, not whether the group fails:

```yaml
- parallel:
    - name: Optional check
      continue-on-error: true
      run: pnpm optional-check
    - name: Required check
      run: pnpm required-check
```

**Limitations:**

- `parallel:` cannot be nested inside another `parallel:` (use `sequential:` inside `parallel:` instead).
- Step `id` values must be unique across the entire job (including across different parallel blocks).

## Retry Steps

Add `retry:` to retry a `run:` step after any non-zero exit, with a backoff delay. The job continues if an attempt succeeds. `retry:` on `uses:` steps is rejected because action state and cleanup cannot safely be replayed.

Shorthand form sets the number of additional attempts:

```yaml
steps:
  - run: npm ci
    retry: 3   # up to 4 total runs
```

Structured form controls backoff and delays:

```yaml
steps:
  - run: ./flaky-integration-test.sh
    retry:
      retries: 3            # additional attempts after the first run (1-10)
      backoff: exponential  # 'constant' (default) or 'exponential'
      delay-seconds: 5      # base delay before the first retry (default 5)
      max-delay-seconds: 60 # cap on a single delay (default 60)
```

`retries: N` allows `N + 1` total runs. `constant` waits `delay-seconds` between attempts; `exponential` doubles the delay up to `max-delay-seconds`. `timeout-minutes` resets per attempt; `continue-on-error` applies after all retries fail. Retries reuse sandbox state, so add cleanup when a step needs a fresh start.

## Sandbox Capabilities

- **`DEPOT_JOB_URL`**: each job's environment includes `DEPOT_JOB_URL`, a direct link to the job in the Depot dashboard.
- **GitHub checks**: Depot CI automatically reports a GitHub check for each job in a workflow run.

Completed GitHub checks include errors, annotations, step summaries from `$GITHUB_STEP_SUMMARY`, and artifact links to the Depot job. Use workflow commands such as `::error file=src/example.ts,line=10::Expected a value` for inline annotations. Checks truncate large output; open the Depot job for full summaries and artifacts.

If GitHub API limits delay check updates, organization owners can connect **Depot Checks** through **Depot Checks 5** under Settings → Connections → GitHub Checks. Depot Code Access must already be connected. Give the checks apps access to the same repositories. If an approved connection remains pending, use **Finish connecting**.

Before adding checks apps, set required Depot check sources to **Any source**, because multiple apps can publish the same name. **Any source** also permits other repository writers to satisfy that name. Keep a pinned source and skip additional apps when app-specific trust is required. Existing checks stay with their original app and can still encounter its rate limit.

## Network policies

Organization owners restrict outbound access in **Settings → Network policies → Assignments → CI workflows**. Workflow overrides take precedence over repository overrides, then **All repositories**. Use a workflow filename such as `ci.yml`; changes apply to new jobs.

Inspect a completed job's **Network** tab for DNS queries, connections, denied destinations, and the applied profile revision. Required Depot infrastructure stays allowed. See [Network policies](https://depot.dev/docs/network-policies) for rule formats and rollout steps.

## OIDC for Cloud Authentication

Depot CI issues a signed JWT to each job so workflows can authenticate to cloud providers (AWS, GCP, Azure) with short-lived tokens instead of static credentials. Set `permissions: id-token: write` in the workflow for the token to be issued; the issuer is `https://identity.depot.dev`. Depot injects the token-request credentials into the environment, so standard actions like `aws-actions/configure-aws-credentials` work without extra configuration.

For provider trust-policy setup, the `sub` spiffe claim format and wildcards, the full token claim reference, and migrating an existing GitHub Actions OIDC trust policy, read `references/oidc.md`.

## Datadog CI Visibility

Enable Datadog CI Visibility in the Depot organization settings, then add a Depot CI secret named `DD_API_KEY`. Add `DD_SITE` when the Datadog account uses a region other than `datadoghq.com`. Depot sends each workflow run as a pipeline, with its jobs and steps, directly to Datadog. Reporting is best-effort, so a Datadog failure does not fail the CI run.

## Running, Monitoring, and Debugging Runs

Common triage and inspection commands:

```bash
# Find recent/failed runs (defaults to queued + running)
depot ci run list
depot ci run list --status failed -n 10
depot ci run list --repo depot/api --status failed --pr 42

# Inspect a run's full workflow -> job -> attempt hierarchy
depot ci status <run-id>

# Wait for completion; exit 1 if the run fails or is cancelled
depot ci status <run-id> --wait --output json

# Pull logs (accepts run, job, or attempt ID; auto-selects the job if only one)
depot ci logs <run-id>
depot ci logs <run-id> --job build
depot ci logs <job-id> --follow

# Group and explain a run's failures, with a suggested fix per group
depot ci diagnose --run <run-id>

# Inspect parsed test results (Depot CI or GitHub Actions)
depot tests <attempt-id> --ci --status failed
```

Full command index, all in `references/runs-and-debugging.md`:

| Command | Purpose |
| ------- | ------- |
| `depot ci run list` | List runs (triage entrypoint); filter by status, repo, sha, trigger, PR |
| `depot ci run show` | Flat record for one run |
| `depot ci workflow list` | List workflow executions with per-job counts; filter by `--name` |
| `depot ci workflow show` | One workflow's executions, jobs, and attempts |
| `depot ci status` | Full run → workflow → job → attempt hierarchy |
| `depot ci job` | Requested runner and each attempt's actual resources, result, and end reason |
| `depot ci logs` | Fetch or `--follow` job logs; JSON/JSONL export |
| `depot ci steps` | Recorded step status and timing for one attempt |
| `depot ci summary` | GitHub Actions step summary markdown for an attempt |
| `depot ci metrics` | CPU, memory, and observed out-of-memory kills for an attempt, job, or run |
| `depot ci artifacts` | `list` run artifacts and `download` one by ID |
| `depot ci diagnose` | Diagnose a failed run/workflow/job/attempt with grouped failures and fixes |
| `depot tests` | List parsed test results; `--ci` or `--gha`, with status/suite/test filters |
| `depot ci ssh` | Interactive terminal into a running job's sandbox |
| `depot ci cancel` | Cancel a whole run, a workflow, or a single job |
| `depot ci rerun` | Re-run every terminal-state job in a workflow |
| `depot ci retry` | Retry one failed/cancelled job; `--failed` also reruns downstream jobs |

## Test Results and Timing-Based Splitting

Use `depot tests` to inspect parsed JUnit results. Use `depot tests split`, `depot tests run`, or `depot tests report` to balance tests with historical timings and upload new reports. These three subcommands run only inside Depot CI or Depot GitHub Actions runner jobs.

For candidate identity rules, matrix behavior, reporting requirements, and command examples, read `references/test-splitting.md`.

Use `depot tests analytics --ranking flaky --repo owner/repo` to find tests with passing and failing executions at the same repository, ref, and commit. Use `--ranking slowest` for p95 duration rankings. Add `--ci` or `--gha` to restrict the source, and `--output json` for structured output. Dates use inclusive UTC `--start-date` and `--end-date` values (`YYYY-MM-DD`); the default is seven days including today, with a 90-day maximum. `--limit` defaults to 20 and accepts up to 100. Inspect a returned failure owner with `depot tests <owner-id>`.

## Compatibility with GitHub Actions

Read `references/github-actions-compatibility.md` before choosing runner labels, checking feature support, or resolving migration warnings. The reference covers workflow fields, triggers, expressions, permissions, action runtimes, reusable workflows, and pull request trust.

## Directory Structure

```
your-repo/
├── .github/
│   ├── workflows/     # Original GHA workflows (keep running)
│   └── actions/       # Local composite actions
├── .depot/
│   ├── workflows/     # Depot CI copies of workflows
│   └── actions/       # Depot CI copies of local actions
```

## Common Mistakes

| Mistake                                       | Fix                                                                                      |
| --------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Removing `.github/workflows/` after migration | Keep them during transition to verify Depot CI parity                                    |
| Using a branch ref for a cross-repo reusable workflow | Use a full commit SHA or supported version tag; see the compatibility reference |
| Expecting branch/env variants need the dashboard | The CLI manages variants directly via `--repo`/`--env`/`--branch`/`--workflow` selectors |
| Running in the wrong org context              | Check `depot org show`, list with `depot org list`, then switch org or pass `--org <id>` |
| Workflows with Windows runner labels | Windows is unsupported; use supported Linux or macOS labels from the compatibility reference |

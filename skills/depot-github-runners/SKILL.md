---
name: depot-github-runners
description: >
  Use for GitHub Actions jobs that run on Depot runners. Use when the user wants to set up Depot
  runners, choose a runner label and size, use Ubuntu, Arm, Windows, or macOS runners, or set up Depot
  Cache, Tailscale, or Dependabot. Also use to find, read, and debug these jobs,
  their logs, test results, CPU and memory use, and job analytics, and when the user mentions
  `depot-ubuntu`, `depot-windows`, or `depot-macos` labels or `depot jobs`. Covers the `depot` CLI and
  the Depot MCP tools, such as `list_github_actions_jobs`, `search_github_actions_logs`, and
  `get_github_actions_job_metrics`.
---

# Depot GitHub Actions Runners

Depot provides managed, ephemeral, single-tenant GitHub Actions runners. Drop-in replacement for GitHub-hosted runners — change the `runs-on` label and everything else stays the same.

**Requirement:** Repository must be owned by a GitHub organization (not a personal account).

## Depot MCP Tools

Use the Depot MCP tools when they are available. Where there is no shell, as in ChatGPT, the tools are the only way to act on Depot. Where the `depot` CLI is also available, the tools and the `depot jobs` commands read the same data. Workflow files are still edited in the repository.

The tools act on the organization that the user selected when they connected Depot. They cover GitHub Actions jobs that run on Depot runners. For Depot CI jobs, use the Depot CI tools, such as `list_ci_runs`.

| Task | Tool |
| ---- | ---- |
| List jobs; filter by repository, status, conclusion, runner label, or time | `list_github_actions_jobs` |
| Read one job and its observed out-of-memory kills | `get_github_actions_job` |
| Read one job's CPU and memory samples | `get_github_actions_job_metrics` |
| Search job log lines | `search_github_actions_logs` |
| Read the log lines around one search result | `get_github_actions_log_context` |
| Count matching log lines, or list log filter values | `count_github_actions_logs`, `list_github_actions_log_facets` |
| Read a job's test result summary | `get_github_actions_test_results_summary` |
| Rank flaky or slow tests | `list_test_analytics` |
| Compare jobs by duration, failure rate, CPU, and memory | `list_github_actions_job_analytics`, `list_github_actions_analytics_job_trends`, `get_github_actions_analytics_overview` |
| Get runner size recommendations | `list_github_actions_recommendations` |
| Read runner usage | `list_github_actions_usage_by_repository`, `list_github_actions_usage_by_job`, `list_github_actions_usage_by_runner`, `get_github_actions_usage_projection` |
| Stop the runner of a queued or running job | `terminate_github_actions_job` |
| List GitHub App connections and their repositories | `list_github_actions_connections`, `list_github_actions_repositories` |
| Get a link to install the Depot GitHub App | `create_github_actions_installation_url` |
| Disconnect a GitHub App installation | `delete_github_actions_connection` |
| Search the Depot documentation | `search_docs` |

To investigate a failed job, call `list_github_actions_jobs` with a failure conclusion, then `get_github_actions_job`. Call `search_github_actions_logs` with an error message or a step name, and `get_github_actions_log_context` for the lines around a match. If the job ended without a clear error, check `get_github_actions_job_metrics` for memory pressure.

Before calling `terminate_github_actions_job` or `delete_github_actions_connection`, state what will change. Call it only when the user asked for that change or confirms it.

## Setup

1. Depot dashboard → GitHub Actions → Connect to GitHub → Install Depot GitHub App
2. For public repos: GitHub org settings → Actions → Runner groups → Default → "Allow public repositories"
3. Update `runs-on` in your workflow files

### Run runners in your AWS account

Use Depot Managed when runner compute and cache data must stay in your AWS account. Depot operates the deployment in a dedicated AWS sub-account, with supported Depot runner labels such as `depot-ubuntu-24.04`. Confirm the available labels with Depot during setup; do not assume every hosted runner type is available.

Depot Managed requires the Business plan and organization enablement by Depot. Contact `contact@depot.dev` before deploying infrastructure. See https://depot.dev/docs/managed/on-aws for setup.

## Org Context Check for Multi-Org Users

If a user belongs to multiple organizations and expected repos/settings/runners are not visible, verify Depot org context first:

```bash
depot org show              # Current org ID
depot org list              # Orgs the user belongs to
depot org switch <org-id>   # Optional: set default org
```

For commands that support it, pass `--org <org-id>` to target the org where the workflow/repo lives.

## Runner Labels

Use a single label. Format: `depot-{os}-{version}[-{arch}][-{size}]`

### Ubuntu (x86, AMD)

| Label | CPUs | RAM | Disk | $/min | Minutes multiplier |
|-------|------|-----|------|-------|--------------------|
| `depot-ubuntu-24.04` | 2 | 8 GB | 100 GB | $0.006 | 1x |
| `depot-ubuntu-24.04-4` | 4 | 16 GB | 130 GB | $0.012 | 2x |
| `depot-ubuntu-24.04-8` | 8 | 32 GB | 150 GB | $0.024 | 4x |
| `depot-ubuntu-24.04-16` | 16 | 64 GB | 180 GB | $0.048 | 8x |
| `depot-ubuntu-24.04-32` | 32 | 128 GB | 200 GB | $0.096 | 16x |
| `depot-ubuntu-24.04-64` | 64 | 256 GB | 250 GB | $0.192 | 32x |

The minutes multiplier is the billing driver: billed minutes = elapsed minutes × multiplier, so larger runners consume your included minutes faster.

Ubuntu 22.04 also available: `depot-ubuntu-22.04`, `depot-ubuntu-22.04-4`, etc.

### Ubuntu (ARM — Graviton4)

Same sizes and pricing as Intel. Add `-arm` suffix:
`depot-ubuntu-24.04-arm`, `depot-ubuntu-24.04-arm-4`, `depot-ubuntu-24.04-arm-8`, etc.

### Windows Server

| Label | CPUs | RAM | $/min | Minutes multiplier |
|-------|------|-----|-------|--------------------|
| `depot-windows-2025` | 2 | 8 GB | $0.008 | 2x |
| `depot-windows-2025-4` | 4 | 16 GB | $0.016 | 4x |
| `depot-windows-2025-8` through `-64` | 8–64 | 32–256 GB | $0.032–$0.256 | 8x–64x |

Windows Server 2022 also available: `depot-windows-2022`, etc.
**Windows limitation:** No Hyper-V (AWS EC2 limitation), so Docker workloads that require it are unlikely to work.

### macOS (Apple M2 on macOS 15, M4 on macOS 26 and 27)

| Label | Disk | $/min |
|-------|------|-------|
| `depot-macos-27` | 400 GB | $0.08 |
| `depot-macos-26` | 400 GB | $0.08 |
| `depot-macos-15` | 400 GB | $0.08 |

For current job CPU and memory allocations, see https://depot.dev/docs/github-actions/runner-types#macos-runners. macOS 14 is no longer available; replace `depot-macos-14` with a supported label.

macOS jobs queue when demand exceeds available capacity. Allow for hardware-related delays when planning concurrent jobs.

### Aliases

`depot-ubuntu-latest` → Ubuntu 24.04, `depot-windows-latest` → Windows 2025. Use an explicit macOS label to pin the OS version.

## Migration Example

```yaml
jobs:
  build:
    # Before:
    # runs-on: ubuntu-latest
    # After:
    runs-on: depot-ubuntu-24.04-4
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm test
```

## Common Mistakes

```yaml
# ❌ WRONG — multiple labels cause stability issues
runs-on: [self-hosted, depot-ubuntu-24.04]

# ✅ CORRECT — always use a single Depot runner label
runs-on: depot-ubuntu-24.04-4
```

## Caching

Actions using the GitHub Actions cache API automatically use **Depot Cache** — no config changes needed. This includes `actions/cache`, `actions/setup-node`, `actions/setup-python`, `actions/setup-java`, and any action using `@actions/cache`.

**Pre-configured build tool caches** (zero config on Depot runners):

|Tool     |What's pre-configured                                         |
|---------|--------------------------------------------------------------|
|Turborepo|`TURBO_API` env var set — just run `turbo build`              |
|Bazel    |`~/.bazelrc` pre-populated — just run `bazel build //...`     |
|sccache  |`SCCACHE_WEBDAV_ENDPOINT` set — use `RUSTC_WRAPPER: 'sccache'`|
|Maven    |`settings.xml` pre-populated (cache id `depot-cache`)         |
|Pants    |`pants.toml` pre-configured — just run `pants package ::`     |
|moonrepo |Env vars set — just run `moon run build`                      |
|Xcode 26+|Compilation caching uses Depot Cache automatically on Depot macOS runners|

Cache behavior: repository-scoped, encrypted, up to 1000 MiB/s throughput, configurable retention (7/14/30 days).

With branch isolation enabled, GitHub Actions cache entries follow these scopes:

| Job | Can restore from | Can save to |
| --- | ---------------- | ----------- |
| Default branch | Default branch only | Default branch |
| Feature branch | Its own branch and the default branch | Its own branch |
| Pull request | The same pull request, its target branch, and the default branch | The same pull request |
| Merge queue (`merge_group`) | Its temporary branch and the default branch | Its temporary branch |

Different merge queue branches cannot restore each other's entries, even with matching keys. Save shared entries from a default-branch workflow for reuse across merge groups and pull requests.

Read-only cache access can restore permitted entries but cannot save new ones. Cache keys and `restore-keys` match within these scopes. See https://depot.dev/docs/cache/integrations/github-actions for details.

To disable auto-cache: org settings → turn off "Allow Actions jobs to automatically connect to Depot Cache."

For Xcode, the runner sets `XCODE_XCCONFIG_FILE` only when the job does not supply its own configuration file. Set `DEPOT_XCODE_CACHE_ENABLED: '0'` to opt out for a job or workflow. Add `depot/xcode-compilation-cache-summary@v1` after the build to report cache statistics. Xcode compilation caching is not supported on local workstations. See https://depot.dev/docs/cache/integrations/xcode for build settings and troubleshooting.

## Access Private Endpoints with Tailscale

Use Tailscale when jobs need to reach private services (internal APIs, databases, private subnets) without static IP allowlists.

How it works on Depot:
- Depot GitHub Actions runners join your tailnet as ephemeral nodes at job start.
- Access is controlled with your Tailscale ACLs (recommended tag: `tag:depot-runner`).
- No workflow YAML changes are required just to connect runners to private endpoints.

Setup:
1. In Tailscale ACLs, create a runner tag (for example `tag:depot-runner`) under `tagOwners`.
2. Create a Tailscale OAuth client with `Keys > Auth Keys` write scope and choose that tag.
3. In Depot org settings, open Tailscale settings and connect using the OAuth client ID/secret.
4. Add ACLs allowing `tag:depot-runner` to access target hosts/subnets.

Optionally grant `Devices > Core` write scope so Depot can remove leftover offline nodes after machines stop abruptly. The scope permits listing and removing devices across the whole tailnet. Depot removes only offline, ephemeral nodes with the Depot tag and no running Depot machine. Without the scope, Tailscale removes ephemeral nodes later. To add the scope, create a new OAuth client with both scopes and reconnect Depot.

ACL examples:

```json
{
  "acls": [
    {
      "action": "accept",
      "src": ["tag:depot-runner"],
      "dst": ["database-hostname"]
    }
  ]
}
```

```json
{
  "acls": [
    {
      "action": "accept",
      "src": ["tag:depot-runner"],
      "dst": ["192.0.2.0/24:*"]
    }
  ]
}
```

Reference docs:
- https://depot.dev/docs/github-actions/how-to-guides/access-private-resources
- https://depot.dev/docs/integrations/tailscale

## Dependabot

Enable "Dependabot on self-hosted runners" in GitHub org settings. Jobs auto-run on `depot-ubuntu-latest`.

**Important:** OIDC is not supported for Dependabot. Use `token:` input with a `DEPOT_TOKEN` secret instead.

## Inspect Jobs and Resource Usage

Use `depot jobs` for GitHub Actions jobs on Depot. Depot CI jobs use `depot ci` commands instead.

```bash
depot jobs --repo owner/repo --conclusion failure --output json
depot jobs <github-job-id> --repo owner/repo --output json
depot jobs metrics <github-job-id> --repo owner/repo --output json
depot jobs analytics --repo owner/repo --job test --output json
```

All four forms accept `--org`, `--token`, and `--output` with `auto`, `table`, or `json`. Piped output defaults to JSON without prompting for login. Inspecting one job or its metrics requires exactly one `--repo`.

Listings support repeatable `--repo`, `--status`, `--conclusion`, and `--runner-label`, plus `--query`. Status values are `queued`, `waiting`, `running`, and `finished`; conclusions are `success`, `failure`, `cancelled`, `skipped`, and `neutral`. Analytics filters are `--repo`, `--workflow`, `--workflow-path`, `--job`, and `--runner-label`.

Listings and analytics return one page at a time. Use `--page-size` (1–250, default 50) and the returned `nextPageToken` with `--page-token`; keep filters and time ranges unchanged. Both default to the last 30 days. Supply `--start` and `--end` together as RFC 3339 timestamps for a positive range of at most 90 days.

Per-job metrics include CPU and memory samples, statistics, and availability. JSON utilization is a fraction from 0 to 1; tables show percentages. Missing measurements remain absent, not zero. Execution windows are limited to seven days and 5,000 returned samples; statistics use all observed samples before downsampling. Aggregate analytics can lag completed jobs by 15 minutes. Step timings are unavailable.

Job inspection and `depot jobs metrics` also report observed out-of-memory (OOM) kernel kills. No observed events does not rule out OOM; events can arrive after completion. At most 100 events are returned, with truncation indicated in JSON.

For test-level rankings, use `depot tests analytics --gha --ranking flaky --repo owner/repo` or `--ranking slowest`. Flaky rankings find passing and failing executions at the same repository, ref, and commit; slowest ranks by p95 duration. Use inclusive UTC `--start-date` and `--end-date` values (`YYYY-MM-DD`) for up to 90 days; the default is seven days including today. `--limit` defaults to 20, with a maximum of 100. Use `--output json` and inspect returned failure owners with `depot tests <owner-id> --gha`.

## SSH Debugging

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: mxschmitt/action-tmate@v3
  - run: npm test
```

## Troubleshooting

|Error                                       |Fix                                                                                                |
|--------------------------------------------|---------------------------------------------------------------------------------------------------|
|"No space left on device"                   |OS uses ~70 GB disk; upgrade to larger runner or clean disk in workflow                            |
|"Lost communication with server"            |Check status.depot.dev; check org usage caps                                                       |
|"Operation was canceled"                    |Manual cancel, concurrency cancel-in-progress, or OOM — check memory in dashboard                  |
|"Unable to get ACTIONS_ID_TOKEN_REQUEST_URL"|Dependabot doesn't support OIDC — use `DEPOT_TOKEN` secret                                         |
|Workflows not starting                      |Verify single runner label; check runner group allows the repo; verify Depot GitHub App permissions|
|Stuck workflows                             |Force cancel via GitHub API: `POST /repos/{owner}/{repo}/actions/runs/{id}/force-cancel`           |

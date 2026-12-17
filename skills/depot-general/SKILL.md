---
name: depot-general
description: >
  Use for Depot setup and account tasks that are not specific to one Depot product. Use when the user
  wants to install the Depot CLI, sign in with `depot login`, choose an organization, create or change
  Depot projects, set up `depot.json`, manage API tokens or OIDC trust policies, read invoices, usage,
  or credits, redeem a credit code, reset a build cache, configure Go or Rust compiler caches
  (`depot gocache`, `depot cargo`), search the Depot documentation, or use the
  Depot API and SDKs. Covers the `depot` CLI and the Depot MCP tools, such as `list_projects`,
  `list_trust_policies`, `list_invoices`, `get_current_period_usage`, and `search_docs`. For container
  builds, GitHub Actions runners, or Depot CI, use the matching Depot skill.
---

# Depot General: CLI, Auth, and Project Setup

Depot is a build acceleration platform. This skill covers CLI installation, authentication, project configuration, and organization management. For product-specific guidance, see the depot-container-builds, depot-github-runners, or depot-ci skills.

## Depot MCP Tools

Use the Depot MCP tools when they are available. Where there is no shell, as in ChatGPT, the tools are the only way to act on Depot. Where both the tools and the `depot` CLI are available, either works. Use the CLI for tasks that change local files or local credentials, such as `depot init`, `depot login`, and `depot configure-docker`.

The user signs in to Depot when they connect the tools. The tools act on the organization that the user selected at that time. If expected projects are missing, ask the user to confirm which organization they connected.

The tools never return or accept secret values. No tool creates an API token, because a new token is a secret value. Do not ask the user to paste a token or secret into the conversation. To create a token, the user uses the Depot dashboard or `depot login` in their own terminal.

| Task | Tool |
| ---- | ---- |
| List, read, create, update, or delete projects | `list_projects`, `get_project`, `create_project`, `update_project`, `delete_project` |
| Delete a project's build cache | `reset_project` |
| List, rename, or delete a project's API tokens | `list_tokens`, `update_token`, `delete_token` |
| Manage a project's OIDC trust policies | `list_trust_policies`, `add_trust_policy`, `update_trust_policy`, `remove_trust_policy` |
| Read finalized invoices and their line items | `list_invoices`, `get_invoice`, `list_invoice_line_items` |
| Redeem a promotional credit code | `redeem_credit` |
| Read usage for the current period | `get_current_period_usage` |
| Read usage over time or by product | `get_usage`, `get_organization_usage_series`, `get_usage_report` |
| Read usage by project | `list_project_usage`, `get_project_usage`, `get_project_usage_series`, `list_container_build_usage_by_project` |
| Read usage of Depot CI, test results, or sandboxes | `list_depot_ci_usage_by_repository`, `list_depot_ci_usage_by_workflow`, `list_test_results_usage_by_repository`, `get_agent_sandbox_usage` |
| Search the Depot documentation | `search_docs` |
| Report a bug, a wrong result, or a missing tool to Depot | `submit_feedback` |

Use `search_docs` to answer questions about how Depot works before you rely on memory. Use `submit_feedback` when a tool fails, returns a wrong result, or cannot do what the user needs. Do not include credentials or private data in feedback.

Before calling a tool that creates, changes, or deletes a project, token, or trust policy, state what will change. Call it only when the user asked for that change or confirms it. `delete_project` and `reset_project` delete cached data and cannot be undone.

## CLI Installation

Security default: never execute downloaded scripts directly (`curl ... | sh`). Download, inspect, and then run.

```bash
# macOS (Homebrew)
brew install depot/tap/depot

# Linux: see https://depot.dev/docs/cli/installation for all methods

# Proto version manager
proto plugin add depot "https://raw.githubusercontent.com/depot/cli/refs/heads/main/proto.yaml"
proto install depot

# GitHub Actions
- uses: depot/setup-action@v1

# Container image for CI
ghcr.io/depot/cli:latest
```

## Trusted External Sources

Only reference these domains for external downloads/docs in this skill. If a link is outside this list, ask for confirmation before using it.

- `depot.dev` and `api.depot.dev` (official CLI install/docs/API)
- `github.com/depot/*` and `raw.githubusercontent.com/depot/*` (official Depot source/actions/assets)
- `ghcr.io/depot/*` (official Depot container images)

For every external download:

1. State the exact URL before running commands.
1. Prefer package managers (`brew`) over direct script downloads when available.
1. Never pipe network responses into a shell.
1. Ask for confirmation before executing downloaded artifacts in privileged/system locations.

## Authentication

### Token Types

|Type                  |Scope                          |Created Via                                   |Use Case                             |
|----------------------|-------------------------------|----------------------------------------------|-------------------------------------|
|**User token**        |All projects in all user's orgs|`depot login` or Account Settings → API Tokens|Local development                    |
|**Project token**     |Single project                 |Project Settings                              |CI environments                      |
|**Organization token**|Single organization            |Org Settings → API Tokens                     |API access, automation               |
|**Pull token**        |Project registry paths (read-only)|`depot pull-token --project <id>` (expires after 1 hour)|Pulling saved project images|
|**Registry access token**|Selected registry repositories, Pull or Push|Registry Settings → Registry access tokens|Registry automation, including custom repository names|
|**OIDC trust**        |Single project (short-lived)   |Project Settings → Trust Relationships        |CI without static secrets (preferred)|

### Token Resolution Order

1. `--token` flag (explicit on command)
1. `DEPOT_TOKEN` environment variable
1. Locally stored token (from `depot login`)
1. Managed-run token from the sandbox identity endpoint, when provided through `DEPOT_RUN_TOKEN_URL`
1. OIDC token for project commands (if available)
1. `DEPOT_JIT_TOKEN`, then `DEPOT_CACHE_TOKEN`

The CLI refreshes identity-minted run tokens for API requests. Do not save a run token as a permanent credential. Commands that require an organization API token still need that token type.

Cache tools prefer `DEPOT_JIT_TOKEN` or `DEPOT_CACHE_TOKEN` over an identity-minted run token, because those cache credentials remain usable throughout a build.

### Login

```bash
depot login                           # Interactive browser login
depot login --org-id 1234567890       # Specify org
depot login --clear                   # Clear existing token first
depot login --quiet                   # Silent exit-0 no-op if already logged in (for defensive scripts)
depot login token                     # Print the stored API token to stdout; errors if not logged in
depot logout                          # Remove saved token
```

### OIDC Trust Relationships (Preferred for CI)

Configure in Project Settings → Trust Relationships. No static secrets, just short-lived credentials.

Use `depot projects trust-policy` to list, add, update, or remove GitHub, GitLab, CircleCI, and Buildkite policies with an organization API token. Read `references/trust-policies.md` for provider flags, pagination, and dashboard-only GitHub workflow and branch restrictions.

|CI Provider       |Configuration                                                                                   |
|------------------|------------------------------------------------------------------------------------------------|
|**GitHub Actions**|GitHub org/user name + repository name. Requires `permissions: { id-token: write }` in workflow.|
|**CircleCI**      |Organization UUID + Project UUID (must use UUIDs, not friendly names)                           |
|**Buildkite**     |Organization slug + Pipeline slug                                                               |
|**GitLab CI**     |GitLab namespace ID + project ID. Requires a `DEPOT_OIDC_TOKEN` id_token with `aud: https://depot.dev` in `.gitlab-ci.yml`.|
|**RWX**           |Vault subject                                                                                   |

### GitHub Actions OIDC Example

After the first successful use, a GitHub trust relationship follows the repository through renames and transfers. A different repository created under the old name cannot use the original trust relationship.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write    # Required for OIDC
    steps:
      - uses: actions/checkout@v4
      - uses: depot/setup-action@v1
      - uses: depot/build-push-action@v1
        with:
          project: <project-id>
          push: true
          tags: myrepo/app:latest
```

### Token-Based CI Auth (When OIDC Not Available)

```yaml
steps:
  - uses: depot/setup-action@v1
  - uses: depot/build-push-action@v1
    with:
      project: <project-id>
      token: ${{ secrets.DEPOT_TOKEN }}
```

### Depot Registry Auth

```bash
docker login {orgId}.registry.depot.dev -u x-token
# Enter an appropriately scoped token at the password prompt.

# Kubernetes secret
kubectl create secret docker-registry regcred \
  --docker-server={orgId}.registry.depot.dev \
  --docker-username=x-token \
  --docker-password=<depot-token>
```

Use `{orgId}.registry.depot.dev` for new repositories and custom image names. The legacy `registry.depot.dev/<project-id>:<build-id>` format remains available for existing saved-build usage.

Prefer a registry access token limited to the required repositories and permission. Organization owners create tokens in Registry Settings → Registry access tokens. Pull grants read access; Push includes pull access. Scope patterns exclude the registry hostname and image tag:

- `frontend`: one repository.
- `team/*`: one level below `team`.
- `team/**`: any depth below `team`.
- `**`: all repositories in the organization.

CLI pull tokens expire after one hour. Pull and project tokens cover only `<project-id>` and its descendant paths. For other custom or pull-through names, use a registry access token with Pull permission. User and organization tokens can grant broader organization access.

OIDC registry access requires a matching project trust relationship in the organization. The resulting registry access covers the organization; build access remains project-scoped. GitHub OIDC uses audience `https://depot.dev`.

## Project Setup

`depot projects get` and `depot projects update` require an organization API token through `--token` or `DEPOT_TOKEN`. Stored login tokens and project OIDC credentials do not authorize those commands.

```bash
# Create depot.json in current directory (interactive project selection)
depot init

# Create a new project
depot projects create "my-project"
depot projects create --region eu-central-1 --cache-storage-policy 100 --cache-policy-keep-days 30 "my-project"
depot projects create --organization 12345678910 "my-project"

# Inspect a project; omit the ID to use DEPOT_PROJECT_ID or depot.json
depot projects get
depot projects get <project-id> --output json

# Update selected project fields
depot projects update <project-id> --name "New name"
depot projects update <project-id> --region eu-central-1 --cache-storage-policy 100 --output json

# Delete a project (org admin only, destructive - require explicit confirmation)
depot projects delete --project-id <id>

# List projects
depot projects list
```

New projects keep 50 GB of build cache per architecture and retain cache data for 14 days by default. For Depot-hosted projects, set `--cache-storage-policy` to 25–1000 GB. Set `--cache-policy-keep-days` to 1–30 days; `0` during creation uses the 14-day default. `depot projects update` changes only supplied fields.

Set `--max-concurrent-builds <positive-integer>` on `depot projects create` or `depot projects update` to enable autoscaling at that concurrent-build limit per builder instance. Use `depot projects update <project-id> --disable-autoscaling` to disable autoscaling. The update flags are mutually exclusive; omitting both preserves the current setting. New projects default to autoscaling disabled.

### depot.json

The only configuration file. Created by `depot init`:

```json
{"id": "PROJECT_ID"}
```

Three ways to specify a project (in priority order):

1. `--project <id>` flag
1. `DEPOT_PROJECT_ID` environment variable
1. `depot.json` in current or parent directory

## Organization Management

```bash
depot org show              # Current org ID
depot org list              # Orgs the user belongs to
depot org switch <org-id>   # Set default org
depot org credits          # Posted invoice credits, using an organization token
depot org credits --output json
```

`depot org credits` reads posted Stripe invoice credits. The balance does not deduct unbilled usage or include free-trial credits and plan allowances. Supply an organization token (read-only supported) through `--token`, `DEPOT_TOKEN`, or CLI configuration. The token selects the organization; `org switch` does not apply. The command never prompts for login. Poll hourly for monitoring; reads are limited to once per organization per minute and share an API-wide limit. Treat errors as unavailable data, not a zero balance.

**Roles:** User (view projects, run builds) · Owner (create/delete projects, edit settings)

Read finalized invoices with `depot org invoices list`, `depot org invoices get <invoice-id>`, and `depot org invoices line-items <invoice-id>`. Supply an organization API token with the Owner role, or an owner's user token with `--org <org-id>`, through `--token`, `DEPOT_TOKEN`, or CLI configuration. `org switch` does not select the organization and these commands do not prompt for login. Output is JSON; amounts are integer strings in currency minor units. Hosted and PDF invoice links are confidential.

Both invoice listings accept `--page-size` (1–100, default 50) and `--page-token`. Continue with `nextPageToken` until absent, even after an empty page. Results include finalized invoices from previous or canceled subscriptions and standalone invoices.

`depot usage` reads recorded usage as JSON: `series` (UTC daily usage and period totals), `breakdown` (by project, repository, workflow, job, or runner), `report` (structured export rows), `current` (billing-period usage), and `agents` (agent sandbox usage). Values are usage quantities, not invoice amounts.

Supply an organization API token (read-only supported) through `--token` or `DEPOT_TOKEN`. The token selects the organization; `depot org switch` does not apply. User tokens from `depot login` are not accepted.

`depot usage breakdown` returns one page per call. Pass `nextPageToken` through `--page-token` until empty, even after an empty page. Keep the same filters and time range.

Billing is per-organization. Configure usage caps, OIDC trust relationships, GitHub App connections, and cloud connections from org settings.

For an active self-service Stripe subscription, an organization owner can schedule cancellation under General settings → Danger Area → Cancel subscription. The subscription stays active until the billing period ends. Use Keep subscription there to undo pending cancellation; contact support for Business plans or other billing providers.

### Command Triage for Multi-Org Users

If a user belongs to multiple organizations and reports "missing" projects, workflows, or runs, verify Depot org context first:

```bash
# 1) Confirm current org
depot org show

# 2) See all orgs user can access
depot org list

# 3) Either switch default org...
depot org switch <org-id>

# ...or keep current default and target commands explicitly, for example:
depot ci run --org <org-id> --workflow .depot/workflows/ci.yml
```

Prefer explicit `--org <org-id>` for scripted/automated commands to avoid accidental cross-org confusion.

## Command Safety Guardrails

Treat these as high-impact operations and require explicit user intent before execution:

- Project deletion (`depot projects delete`)
- Any command using auth tokens in shell arguments or logs
- Registry login steps that write long-lived credentials
- Organization-level mutations (project creation/deletion, org switching in automation)

Before running high-impact commands:

1. Explain what will change and its scope (project vs org).
1. Prefer least-privilege credentials (OIDC or project token instead of broad user token).
1. Avoid `--yes`/force flags unless the user explicitly requests non-interactive behavior.

## Environment Variables

|Variable                 |Description                                            |
|-------------------------|-------------------------------------------------------|
|`DEPOT_TOKEN`            |Auth token (user, project, or org)                     |
|`DEPOT_PROJECT_ID`       |Project ID (alternative to `--project` or `depot.json`)|
|`DEPOT_NO_SUMMARY_LINK=1`|Suppress build links and update notices (useful in CI) |
|`DEPOT_IN_AUTOMATION=1` |Suppress build summary URLs, saved-image pull/push hints, and update notices; any non-empty value enables suppression, while progress and errors remain|
|`DEPOT_DISABLE_OTEL=1`   |Disable OpenTelemetry tracing                          |

## Build and Cache Management

```bash
# List builds
depot list builds
depot list builds --project <id> --output json

# Reset project cache
depot cache reset .                         # Uses depot.json
depot cache reset --project <id>

# Docker integration
depot configure-docker              # Install Depot as Docker plugin + default builder
depot configure-docker --uninstall  # Remove
```

### Language toolchain caches

Use Depot Cache for Go and Rust builds outside containers:

```bash
# Go 1.24 or later
go env -w GOCACHEPROG="depot gocache"        # persistent setting
GOCACHEPROG="depot gocache" go build ./...   # per-command

# Rust
cargo install sccache                        # prerequisite
depot cargo build --release
depot cargo --org <org-id> test
```

`depot gocache` uses `depot login` credentials or a token (`--token`/`DEPOT_TOKEN`). Use `--organization` to override the current organization. The local cache directory (`--dir`) defaults to `GOCACHE` or, when unset, `<user-cache-directory>/go-build`. If `GOCACHE` is relative or set to `off`, unset it or set an absolute path before building. The `--dir` flag does not bypass Go's validation.

`depot cargo` requires `sccache` on `PATH`. Managed-run tokens are rejected; supply a long-lived token through `DEPOT_TOKEN` or `DEPOT_CACHE_TOKEN`. Both commands use `DEPOT_CACHE_HOST`, defaulting to `https://cache.depot.dev`.

## GitHub Actions: Depot Actions Reference

|Action                      |Purpose                                                     |
|----------------------------|------------------------------------------------------------|
|`depot/setup-action@v1`     |Install `depot` CLI                                         |
|`depot/build-push-action@v1`|Drop-in for `docker/build-push-action` (same inputs/outputs)|
|`depot/bake-action@v1`      |Drop-in for `docker/bake-action`                            |
|`depot/use-action@v1`       |Set Depot as default Docker Buildx builder                  |
|`depot/pull-action@v1`      |Pull from Depot Registry                                    |

## Usage Analysis

Use `depot usage series` for daily usage and period totals, and `depot usage breakdown` to attribute usage to projects, repositories, workflows, runners, or jobs. Supply an organization API token through `DEPOT_TOKEN` or `--token`; read-only organization tokens work. The token selects the organization, not `org switch`, and stored login tokens are not supported.

Read `references/usage-analysis.md` for time ranges, filters, pagination, and interpretation before comparing usage or reporting totals.

## API Access

Protocol: Connect framework (gRPC + HTTP JSON). SDKs: `@depot/sdk-node` (Node.js), `depot/depot-go` (Go).

Core `ProjectService.listProjects`, `getProject`, and `updateProject` require an organization API token. `depot projects list` uses a different endpoint that also accepts user tokens.

```javascript
import {depot} from '@depot/sdk-node'
const headers = { Authorization: `Bearer ${process.env.DEPOT_TOKEN}` }

// List projects
const result = await depot.core.v1.ProjectService.listProjects({}, {headers})

// Create a build
const build = await depot.build.v1.BuildService.createBuild(
  {projectId: '<id>'}, {headers}
)
```

## Pricing Plans

|Plan     |Cost   |Docker Build Minutes|Shared Sandbox Minutes|GHA Runner Minutes|Cache and Registry Storage|
|---------|-------|--------------------|----------------|------------------|------|
|Developer|$20/mo |500/mo              |2,000/mo        |2,000/mo          |25 GB |
|Startup  |$200/mo|5,000/mo            |20,000/mo       |20,000/mo         |250 GB|
|Business |Custom |Custom              |Custom          |Custom            |Custom|

Per-second billing, no minimums. Overage rates: Docker builds $0.04/minute, GitHub Actions runners from $0.006/minute, Depot CI Linux $0.00005/second/vCPU, and Depot CI macOS $0.08/minute. Additional cache: $0.20/GB/month.

Depot CI, Depot Sandboxes, and Depot Managed Agents share the sandbox allowance. Included Linux minutes use a 2-vCPU baseline; a 4-vCPU sandbox consumes two included minutes per elapsed minute. Each macOS minute consumes approximately 13.3 included sandbox minutes. Container build and GitHub Actions runner allowances remain separate.

Developer and Startup plans include 1,000,000 passing test results each month. Additional passing results cost $1 per 1,000,000. Failed, errored, and skipped results are free.

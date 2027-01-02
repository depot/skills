---
name: depot-container-builds
description: >
  Build, push, and load Docker images with Depot; inspect, cancel, and debug builds. Use for `depot build`,
  `depot bake`, Docker Compose, multi-platform builds, build caching, builder sizing and
  autoscaling, outbound network policies, and migrations from Docker Buildx. Also manage Depot Registry repositories,
  images, tokens, retention, and upstreams through the CLI or Depot MCP tools.
---

# Depot Container Builds

Depot runs Docker image builds on remote high-performance builders (16 CPU, 32 GB RAM, NVMe SSD cache). `depot build` is a drop-in replacement for `docker build` / `docker buildx build`. `depot bake` replaces `docker buildx bake`.

## Depot MCP Tools

Use Depot MCP tools to inspect and manage builds. Starting a build requires a local build context and the CLI: run `depot build` or `depot bake`, or give the user the command if no shell is available.

The tools act on the organization that the user selected when they connected Depot.

| Task | Tool |
| ---- | ---- |
| Find a project ID | `list_projects`, `get_project` |
| List builds, newest first | `list_builds` |
| Read one build's status and metadata | `get_build` |
| List a build's steps, with cache state and errors | `get_build_steps` |
| Read one step's logs, by the step `digest` | `get_build_step_logs` |
| Cancel a running build | `cancel_build` |
| Create a link to a build for people outside the organization | `share_build` |
| List or delete tagged images in a project's Depot Registry | `list_images`, `delete_image` |
| Change a project's name, region, cache policy, builder size, build timeout, or autoscaling limit | `update_project` |
| Delete a project's cache and stop its builders | `reset_project` |
| Read CPU and memory use of completed builds | `get_project_build_metrics`, `list_build_metrics` |
| Search the Depot documentation | `search_docs` |

To investigate a failed build, call `list_builds` with the project ID, then `get_build_steps` for the failed build. Call `get_build_step_logs` with the `digest` of the step that has an error.

Before calling `cancel_build`, `share_build`, `delete_image`, `update_project`, or `reset_project`, state what will change. Call it only when the user asked for that change or confirms it. `reset_project` deletes all cached data for the project, so the next builds run without cache. A `share_build` link lets anyone who has it read the build details and logs without signing in, until sharing is stopped.

## Project Selection for Multi-Org Users

Container build commands target a specific project, not an organization. If expected projects aren't visible or a build unexpectedly prompts to select a project, the current default org may be wrong:

```bash
depot org show              # Current org ID
depot org list              # Orgs the user belongs to
depot org switch <org-id>   # Optional: set default org
```

## Key Concepts

- Builds run on ephemeral EC2 instances; images stay in remote cache by default.
- Layer caching is automatic on persistent NVMe SSDs and shared by the project's team.
- Multi-platform builds use native amd64 and arm64 builders simultaneously, without QEMU emulation.

## `depot build`: Essential Patterns

```bash
# Build remotely (image stays in remote cache)
depot build -t repo/image:tag .

# Build + download to local Docker daemon
depot build -t repo/image:tag . --load

# Push directly from the builder to the registry
depot build -t repo/image:tag . --push

# Multi-platform build (native CPUs, no emulation)
depot build --platform linux/amd64,linux/arm64 -t repo/image:tag . --push

# Save to Depot Registry (retention configured in project settings)
depot build --save .
depot build --save --save-tag my-tag .

# Suppress provenance metadata (fixes "unknown/unknown" platform in registries)
depot build -t repo/image:tag --push --provenance=false .

# Lint Dockerfile before building
depot build -t repo/image:tag . --lint

# Build with secrets
depot build --secret id=mysecret,src=./secret.txt -t repo/image:tag .

# Build with SSH forwarding
depot build --ssh default -t repo/image:tag .

# Specify a Depot project explicitly
depot build --project <project-id> -t repo/image:tag .
```

### Key Flags

|Flag              |Description                                                        |
|------------------|-------------------------------------------------------------------|
|`--load`          |Download image to local Docker daemon                              |
|`--push`          |Push to registry                                                   |
|`--save`          |Save to Depot ephemeral registry                                   |
|`--save-tag`      |Custom tag for Depot Registry                                      |
|`--platform`      |Target platforms: `linux/amd64`, `linux/arm64` (native, no emulation), plus `linux/arm/v6`, `linux/arm/v7`, `linux/386`|
|`--build-platform`|Force build to run on specific arch (`dynamic` default)            |
|`--project`       |Depot project ID                                                   |
|`--token`         |Depot API token                                                    |
|`--lint`          |Lint Dockerfile before build                                       |
|`--provenance`    |Control provenance attestation (set `false` to fix unknown/unknown)|
|`--sbom`          |Generate an SBOM attestation (shorthand for `--attest type=sbom`)  |
|`--sbom-dir`      |Directory to store SBOM attestations                              |
|`--attest`        |Attestation parameters (for example `type=sbom,generator=image`)   |
|`--no-cache`      |Disable cache for this build                                       |
|`-f` / `--file`   |Path to Dockerfile                                                 |
|`-t` / `--tag`    |Image name and tag                                                 |
|`--target`        |Build specific stage                                               |
|`--build-arg`     |Set build-time variables                                           |
|`--secret`        |Expose secrets (`id=name[,src=path]`)                              |
|`--ssh`           |Expose SSH agent                                                   |
|`--output` / `-o` |Custom output (`type=local,dest=path`)                             |

## Cancel Container Builds

Use `depot build cancel` only when cancellation is requested. Supply an organization API token through `--token` or `DEPOT_TOKEN`; project tokens, reader tokens, legacy login tokens, and CI OIDC credentials cannot cancel builds.

```bash
depot build cancel <build-id> <another-build-id>
depot build cancel --all-running --project <project-id> --dry-run
depot build cancel --all-running --project <project-id> --yes --output json
```

Choose explicit build IDs or `--all-running --project`, not both. Bulk selection requires an explicit project; `depot.json` and `DEPOT_PROJECT_ID` do not supply it. Preview bulk cancellation with `--dry-run`; use `--yes` only for authorized non-interactive cancellation. Selection excludes builds started afterward.

Cancellation is asynchronous: success means the request was accepted, not that execution stopped. Finished builds are successful no-ops. JSON reports each build's outcome or error; any failed request makes the command fail.

## `depot bake`: Multi-Image Builds

Drop-in replacement for `docker buildx bake`. Builds multiple images in parallel.

```bash
depot bake                                    # Default file lookup
depot bake -f docker-bake.hcl                 # Specific HCL file
depot bake -f docker-compose.yml --load       # Build compose services + load locally
depot bake --save --save-tag v1               # Save as v1-<target-name> in Depot Registry
depot bake --print                            # Print resolved config without building
```

**Default file lookup order:** compose.yaml → compose.yml → docker-compose.yml → docker-compose.yaml → docker-bake.json → docker-bake.hcl → docker-bake.override.json → docker-bake.override.hcl

Without target arguments, `depot bake` builds the `default` group. Saved tags use `<build-id>-<target-name>`; `--save-tag v1` adds `v1-<target-name>`. Use `--save --push` to save in Depot Registry and push the configured target tags. Set `project_id` in an HCL target to select its Depot project.

### HCL Bake File Example

```hcl
variable "TAG" {
  default = "latest"
}

group "default" {
  targets = ["app", "worker"]
}

target "app" {
  dockerfile = "Dockerfile"
  platforms  = ["linux/amd64", "linux/arm64"]
  tags       = ["myrepo/app:${TAG}"]
  args = { NODE_VERSION = "20" }
}

target "worker" {
  dockerfile = "Dockerfile.worker"
  tags       = ["myrepo/worker:${TAG}"]
  contexts   = { app = "target:app" }  # Share base between targets
}
```

Override variables: `TAG=v2.0 depot bake`

### Docker Compose with Per-Service Project IDs

```yaml
services:
  api:
    build:
      dockerfile: ./Dockerfile.api
      x-depot:
        project-id: abc123
  web:
    build:
      dockerfile: ./Dockerfile.web
      x-depot:
        project-id: def456
```

## Docker Compose Integration

```bash
# Preferred: build all services in parallel, then load
depot bake -f docker-compose.yml --load
docker compose up

# Alternative: zero code change (less efficient, each service = separate build)
depot configure-docker
docker compose build
```

## Migration from Docker

```bash
# docker build → depot build (same flags, one-line swap)
depot build -t my-image .

# docker buildx bake → depot bake
depot bake -f docker-bake.hcl

# Zero code change via Docker plugin
depot configure-docker
docker build .  # Routes through Depot (look for [depot] prefix in logs)
```

Depot handles caching automatically. When migrating, remove:

- `--cache-from type=gha`: causes "services aren't available" errors
- `--cache-to type=gha`: same issue
- Any manual BuildKit cache configuration

## Common Mistakes

|Mistake                                               |Fix                                                                                                    |
|------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
|Using `--cache-from type=gha` or `--cache-to type=gha`|Remove them. Depot caches automatically on NVMe SSDs.                                                  |
|Multi-platform image shows `unknown/unknown` platform |Add `--provenance=false`                                                                               |
|Expecting image locally after `depot build`           |Add `--load` to download, or `--push` to push to registry                                              |
|`.git` directory missing in build context             |Add `--build-arg BUILDKIT_CONTEXT_KEEP_GIT_DIR=1`                                                      |
|Build hangs or "failed to mount" errors               |Reset cache in project settings or via `depot cache reset`                                             |
|"401 Unauthorized" pulling base images                |Docker Hub rate limit: authenticate with `docker login` or use `public.ecr.aws/docker/library/` mirror|
|`--load` fails with "client version 1.43 is too old"  |Docker Engine v29 raised the minimum API version to 1.44: prefix the build with `DOCKER_API_VERSION=1.52 depot build --load .`|
|"Keep alive ping failed" / OOM                        |Scale up builder size in project settings or enable autoscaling                                        |

## Builder Sizes

|Size       |CPUs|RAM   |Per-Minute|Minutes multiplier|Plans   |
|-----------|----|------|----------|------------------|--------|
|Default    |16  |32 GB |$0.04     |1x                |All     |
|Large      |32  |64 GB |$0.08     |2x                |Startup+|
|Extra Large|64  |128 GB|$0.16     |4x                |Startup+|

Billed per-second. Large and Extra Large builders consume your included build minutes faster (via the multiplier) in addition to costing more per minute.

## Build Autoscaling

Autoscaling is disabled by default, so Depot routes a project's builds for each architecture to one builder. Enable horizontal autoscaling in the project settings when concurrent builds need separate builders. The settings form preselects 16 builds per instance; Depot starts another builder when concurrent builds reach the configured limit.

Each builder has an independent cache. Heavy autoscaling can reduce cache efficiency, so try a larger builder first when one build needs more CPU or memory. Autoscaling is available on all plans without an additional fee.

One `depot bake` invocation counts as one build for autoscaling, regardless of its target count. Separate project IDs create separate build requests.

Configure autoscaling from the CLI with an organization API token:

```bash
depot projects update <project-id> --max-concurrent-builds 3
depot projects update <project-id> --disable-autoscaling
```

The positive limit applies per builder instance. The two update flags are mutually exclusive; omitting both preserves the current setting. `depot projects create <name> --max-concurrent-builds 3` enables autoscaling for a new project; creation without the flag leaves autoscaling disabled.

## Network policies

Organization owners assign profiles under **Settings → Network policies → Depot container builds**. A project override replaces **All projects**. Policies cover the entire builder, including Dockerfile `RUN` steps, and changes apply at the next builder start.

Policies and network logs require Depot-hosted builders in AWS regions; your own AWS account and other builder regions aren't covered. Required infrastructure stays allowed. Inspect organization-wide **Network Logs** for blocked build destinations. See [Network policies](https://depot.dev/docs/network-policies#depot-container-builds).

## Depot Registry

Use `depot registry` to manage organization repositories, images, access tokens, retention, and upstreams. Commands require an organization API token and return JSON. Read `references/registry-management.md` for commands, pagination, and deletion behavior.

Depot Registry stores build output, images built with any tool, and OCI artifacts up to 50 GB. Each organization has a CDN-backed registry at `{orgId}.registry.depot.dev`. Browse repositories, tags, and attestations in the dashboard's Registry Explorer.

```bash
# Save a Depot build's output to the registry (project-scoped, no tagging step)
depot build --save -t myapp .

# Push any image to Depot Registry as a primary registry
docker push {orgId}.registry.depot.dev/your/app:v1

# Pull a saved project image (by build ID or by tag)
depot pull --project <id> <build-id>
depot pull --project <id> my-image:tag
depot pull --project <id> --platform linux/arm64 <build-id>   # pull a specific platform

# Generate a 1-hour read-only token for the project's registry paths
depot pull-token --project <id>
depot pull-token --project <id> <build-id>                    # scoped to a specific build

# Push saved image to another registry
depot push --project <id> -t registry/image:tag <build-id>

# List saved images as JSON
depot image list --project <id> --output json

# Delete selected image tags only when requested
depot image rm --project <id> app:old app:staging

# Docker auth for Depot Registry (each org has its own subdomain)
docker login {orgId}.registry.depot.dev -u x-token
# Enter a scoped registry access token at the password prompt.
# Registry URL: {orgId}.registry.depot.dev/your/app:tag
# (the legacy registry.depot.dev/<project-id>:<build-id> form still works for existing usage)
```

For images saved with `depot build --save`, configure Image Retention Policy in project settings: 1, 7, 14, or 30 days, or Unlimited (the default). For other repositories, configure tagged-manifest retention in repository settings: 1–30 days or the most recent 1–1000 images.

For custom image names, use a registry access token. Organization owners create tokens in Registry Settings → Registry access tokens. Select Pull or Push permission; Push includes pull access. Scope tokens to exact paths (`frontend`), one level (`team/*`), any depth (`team/**`), or all repositories (`**`). Exclude registry hostnames and image tags from scopes.

Use `depot pull` for saved project builds and tags, and `docker pull` for custom or pull-through repositories. CLI pull tokens cover only `<project-id>` and its descendant paths. Use a registry access token with Pull permission for other names.

For Docker pulls in Depot CI steps, save a Pull registry access token as the `DEPOT_REGISTRY_TOKEN` secret and pass the secret through the step environment. Log in before pulling; do not rely on the automatic registry login used by Depot GitHub Actions runners:

```bash
printf '%s' "$DEPOT_REGISTRY_TOKEN" | docker login <org-id>.registry.depot.dev -u x-token --password-stdin
```

**Pull-through cache**: Cache external registry layers on Depot's CDN. Configure an upstream in Registry Settings for Docker Hub, GitHub Container Registry, GitLab Container Registry, Quay.io, AWS ECR, Google Artifact Registry, Azure Container Registry, or a custom registry. Enable pull-through when creating the repository; existing repositories cannot add it.

Cached mutable tags such as `latest` are not refreshed from upstream on every pull. Use a new immutable tag or digest to select updated content. Missing or reclaimed content still requires the upstream registry, so caching does not guarantee availability during an upstream outage.

## Special Output Formats

```bash
# estargz (lazy-pulling for faster container startup)
depot build --output "type=image,name=repo/image:tag,push=true,compression=estargz,oci-mediatypes=true,force-compression=true" .

# zstd compression (faster Fargate/K8s startup)
depot build --output type=image,name=repo/image:tag,oci-mediatypes=true,compression=zstd,compression-level=3,force-compression=true,push=true .

# SOCI v2 (lazy-loading for faster startup of large images, for example CUDA/PyTorch)
depot build -t repo/image:tag --push --output type=image,soci=true,compression=gzip,force-compression=true,oci-mediatypes=true .
```

SOCI requires gzip layers; use `force-compression=true` to include base-image layers. The build writes the index alongside the layers, with no post-push step. Layers under 10 MB are skipped; change the threshold with `soci-min-layer-size`. Lazy loading requires the SOCI snapshotter: Fargate enables it automatically; EKS, EC2, and other hosts need it enabled in containerd.

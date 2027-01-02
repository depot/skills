# Depot CI OIDC for cloud authentication

Authenticate Depot CI jobs to cloud providers with short-lived OpenID Connect (OIDC) tokens.

Contents:

- How it works and the token
- Configure a cloud provider (AWS example)
- The `sub` claim and wildcards
- Migrating from GitHub Actions OIDC
- Token claim reference

## How it works and the token

Set `permissions: id-token: write` to let a job request a signed JWT. The cloud provider verifies the signature and grants access based on the token's claims.

- **Issuer (`iss`)**: `https://identity.depot.dev`
- **JWKS endpoint**: `https://identity.depot.dev/keys`
- **Expiry (`exp`)**: 5 minutes from issuance
- **Subject (`sub`)**: a sandbox identity scoped to the repository forge and ref when available; see the formats below.

## Configure a cloud provider

The general steps are the same for any OIDC-compatible provider:

1. Add `https://identity.depot.dev` as a trusted OIDC issuer.
2. Create a role or service account that grants access based on token claims.
3. Request the token in the workflow and use it to authenticate.

### AWS example

1. Add Depot CI as an identity provider in AWS IAM: provider URL `https://identity.depot.dev`, audience `sts.amazonaws.com`.
2. Create an IAM role with a trust policy scoped by the `sub` and `aud` claims:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Principal": {"Federated": "arn:aws:iam::ACCOUNT:oidc-provider/identity.depot.dev"},
         "Action": "sts:AssumeRoleWithWebIdentity",
         "Condition": {
           "StringEquals": {"identity.depot.dev:aud": "sts.amazonaws.com"},
           "StringLike": {"identity.depot.dev:sub": "spiffe://identity.depot.dev/org/<orgID>/ci/github/my-org/my-repo/*"}
         }
       }
     ]
   }
   ```

3. Use the role in a workflow. Depot injects the token-request credentials into the environment, so `aws-actions/configure-aws-credentials` works without extra configuration:

   ```yaml
   jobs:
     deploy:
       runs-on: depot-ubuntu-latest
       permissions:
         id-token: write
         contents: read
       steps:
         - uses: actions/checkout@v4
         - uses: aws-actions/configure-aws-credentials@v4
           with:
             role-to-assume: arn:aws:iam::123456789012:role/my-role
             aws-region: us-east-1
         - run: aws s3 ls
   ```

## The `sub` claim and wildcards

Scope trust policies by matching the `sub` claim from left to right. Full form for GitHub:

```
spiffe://identity.depot.dev/org/<orgID>/ci/github/<owner>/<repo>/ref/<ref>/sandbox/<sandboxID>
```

Use the forge recorded on the run and token when selecting a trust policy; a GitHub upstream alone doesn't determine the subject. Origin runs use `ci/origin`; Depot Code runs use `ci/code`. Entire uses `ci/entire/<namespace>/<owner>/<repo>`; see `entire.md` for its namespaces. The token's `forge` claim is `github`, `origin`, `code`, or `entire` and matches the subject's forge segment.

For runs reporting `forge: origin` or `forge: code`, update older policies from `ci/github` to `ci/origin` or `ci/code`, respectively. Keep `ci/github` for runs reporting `forge: github`. If the repository name lacks the expected segments or the run has no ref, the subject falls back to `spiffe://identity.depot.dev/org/<orgID>/sandbox/<sandboxID>`.

Match the stable segments you need, then wildcard the remainder. The trust domain, organization ID, repository owner and name, and full Git ref are stable for their respective resources. Depot creates a new sandbox ID for every job, so never pin the final `sandbox/<sandboxID>` segment.

Wildcard matches:

- Everything in a GitHub org: `spiffe://identity.depot.dev/org/<orgID>/ci/github/<owner>/*`
- A specific repository: `spiffe://identity.depot.dev/org/<orgID>/ci/github/<owner>/<repo>/*`
- A specific branch: `spiffe://identity.depot.dev/org/<orgID>/ci/github/<owner>/<repo>/ref/<ref>/sandbox/*`

GitHub `pull_request`, `pull_request_review`, and `pull_request_review_comment` runs use `refs/pull/<number>/merge`; Origin uses `refs/changes/<number>/merge`. Merged `pull_request` runs with activity `closed` use the destination branch; `pull_request_target` uses the default branch. Runs with uploaded workflow content or a workspace patch use the checked-out commit SHA as their OIDC ref, so branch-scoped policies don't match.

AWS IAM exposes standard OIDC claims such as `aud` and `sub`, but it does not expose Depot's GitHub-compatible custom claims as condition keys. On AWS, match `identity.depot.dev:sub` with `StringLike`. Providers that map arbitrary claims into trust conditions can instead match flat claims such as `repository`, `repository_owner`, and `ref`.

## Migrating from GitHub Actions OIDC

`permissions: id-token: write` is required just as in GitHub Actions. What changes on the cloud-provider side:

| | GitHub Actions | Depot CI |
|---|---|---|
| Issuer (`iss`) | `https://token.actions.githubusercontent.com` | `https://identity.depot.dev` |
| Subject (`sub`) | Immutable: `repo:owner@123456/repo@456789:ref:refs/heads/main`; legacy: `repo:owner/repo:ref:refs/heads/main` | `spiffe://identity.depot.dev/org/<orgID>/ci/github/<owner>/<repo>/ref/<ref>/sandbox/<sandboxID>` |
| Repo/branch scoping | `sub` (encoded in the subject) | `sub`; match stable segments and wildcard the per-job sandbox suffix |
| JWKS endpoint | `https://token.actions.githubusercontent.com/.well-known/jwks.json` | `https://identity.depot.dev/keys` |

GitHub.com uses immutable subjects for repositories created, renamed, or transferred after July 15, 2026, and for repositories that opt in. Match the actual subject, including owner and repository IDs when present, while preserving branch or environment restrictions. See [GitHub's immutable subject announcement](https://github.blog/changelog/2026-04-23-immutable-subject-claims-for-github-actions-oidc-tokens/).

Add `https://identity.depot.dev` as a new identity provider and create a new trust policy rather than modifying the existing GitHub Actions one, so both providers work in parallel during the transition.

## Token claim reference

Standard claims: `iss`, `sub`, `aud` (set by the workload request, for example `sts.amazonaws.com`), `exp`, `iat`.

GitHub Actions-compatible claims: `repository`, `repository_owner`, `repository_id`, `repository_owner_id`, `repository_visibility`, `ref`, `ref_type`, `sha`, `actor`, `actor_id`, `event_name`, `head_ref`, `base_ref`, `workflow`, `workflow_ref`, `workflow_sha`, `run_id`, `run_number`, `run_attempt`.

Depot-specific claims: `org_id` (Depot organization ID), `job_id` (Depot CI job ID), `forge` (repository forge).

The ID claims depend on the repository forge:

| `forge` | `repository_id` | `repository_owner_id` |
|---|---|---|
| `github` | GitHub repository ID | GitHub user or organization ID |
| `origin` | Cursor Origin repository ID | Cursor Origin owner ID |
| `entire` | Entire repository ID | Entire project ID |
| `code` | Depot Code repository ID | Depot organization ID (`org_id`) |

IDs can overlap across forges. Match `forge` alongside either ID in trust policies. For mirrored repositories, use the IDs reported by the run's forge rather than assuming the upstream repository's IDs.

Use the exact organization ID from Depot settings for `org_id` and the `/org/<orgID>/` subject segment. Do not add an `org_` prefix.

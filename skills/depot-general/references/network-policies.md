# Network policies

Manage outbound access in [Settings → Network policies](https://depot.dev/orgs/_/settings/network-policies). The dashboard requires an organization owner. Without an assigned or inherited profile, outbound access is unrestricted.

## Configure and verify a profile

1. Inspect the workload's existing DNS queries and connections in its **Network** tab or organization-wide **Network Logs**. Identify required destinations before restricting access.
2. Create a profile with **When no rule matches** set to **Deny**, then add **Allow** rules for required destinations.
3. Assign the profile to one representative workflow or build project. Creating a profile alone doesn't apply it.
4. Start a new job or builder and check the applied revision and denied traffic. Verify required operations before assigning the profile more broadly.

## Rules

Profiles accept up to 500 rules:

| Destination | Example | Match |
| --- | --- | --- |
| Hostname | `registry.npmjs.org` | Exact hostname |
| Domain | `*.example.com` | Apex domain and all subdomains |
| IP address | `192.0.2.10`, `2001:db8::1` | One IPv4 or IPv6 address |
| CIDR | `10.0.0.0/8`, `2001:db8::/32` | Address range |

Enter hostnames without schemes, ports, or paths. Only a leading `*.` wildcard is accepted; bare `*` and single-label hosts such as `localhost` are invalid. Use the default action to allow or deny unmatched traffic.

Evaluation order is required infrastructure destinations, deny rules, allow rules, then the default action. Depot's required infrastructure remains allowed even when a profile denies it. Deny wins over overlapping allow rules; reordering rules doesn't change the result.

## Assignments and scope

- **CI workflows**: Applies to Depot CI and supported Depot GitHub Actions runners. A workflow override wins over its repository override, which wins over **All repositories**. Use the workflow filename, such as `release.yml`. Remove an override to inherit its parent profile.
- **Depot container builds**: A project override replaces **All projects**; rules aren't combined. Only Depot-hosted builders in AWS regions support policies and network logs. Builds in your own AWS account aren't covered. Other builder regions remain unrestricted and don't record network traffic.

For GitHub Actions, Windows EC2 runners don't enforce profiles; pooled macOS runners use only **All repositories**, not repository or workflow overrides.

Assignment and rule changes apply to new jobs or the next builder start. Running workloads keep their current revision. For container builds, enforcement covers the whole builder, including Dockerfile `RUN` steps.

## Revisions and deletion

Changing rules or the default action creates an immutable revision; renaming a profile or changing its description doesn't. Restore an older revision through **History**, review the draft, then save it as a new revision. Unassign a profile everywhere before deleting it. Historical logs retain the profile name and revision.

## Diagnose blocked traffic

Check a completed CI job's **Network** tab for DNS queries, attempted connections, decisions, and the applied profile revision. Organization-wide [Network Logs](https://depot.dev/orgs/_/network) support UTC ranges up to 31 days, destination and decision filters, and source links to jobs or builds. Check the revision used by the workload, not just the profile's current rules.

See [Network policies](https://depot.dev/docs/network-policies) for dashboard steps and supported workload configurations.

# vcs.perforce()

Checks out your project from a Perforce/Helix Core depot. Supports workspace templates and direct depot mappings, with incremental syncs for fast builds.

## Usage

```groovy
stages {
    vcs.perforce()
    // ...
}
```

With overrides:

```groovy
stages {
    vcs.perforce(
        P4_HOST: 'ssl:perforce.buas.nl:1666',
        P4_FORCE_CLEAN: true
    )
    // ...
}
```

## Prerequisites

- **Plugin**: [P4 Plugin](https://plugins.jenkins.io/p4/)
- **Credential**: Perforce Password or Ticket credential in Jenkins (see [Server Setup - Perforce Credentials](../Server-Setup#perforce-credentials))
- **Workspace**: A Perforce workspace template or depot mapping (see [Server Setup - Perforce Workspace Setup](../Server-Setup#perforce-workspace-setup))

## Parameters

| Parameter | Default | Description |
| --- | --- | --- |
| `P4_CREDENTIAL` | _(empty)_ | Jenkins credential ID for Perforce |
| `P4_HOST` | `ssl:perforce.buas.nl:1666` | Perforce server host |
| `P4_WORKSPACE` | _(empty)_ | Perforce workspace template name |
| `P4_MAPPING` | _(empty)_ | Perforce depot view mapping (for depot source mode) |
| `P4_FORCE_CLEAN` | `false` | Force a clean sync (re-downloads all files) |
| `P4_USE_DEPOT_SOURCE` | `false` | Use depot mapping directly instead of workspace template |

## How It Works

1. Connects to the Perforce server using the provided credential
2. Creates or reuses a Jenkins workspace based on the template or depot mapping
3. Performs an incremental sync (only changed files) by default
4. Sets `ctx.vcsType`, `ctx.revision`, and `ctx.changelist` for downstream stages
5. On cleanup, reverts any pending changes in the workspace

### Sync Modes

- **Workspace template** (`P4_USE_DEPOT_SOURCE = false`): Uses an existing workspace spec as a template. Workspace named `jenkins-<JOB_NAME>`. Simplest option.
- **Depot source** (`P4_USE_DEPOT_SOURCE = true`): Uses the raw depot mapping from `P4_MAPPING`. Workspace named `jenkins-<JOB_NAME>-<NODE_NAME>`. No template needed.

### Force Clean

When `P4_FORCE_CLEAN` is enabled, the sync discards all local files and re-downloads everything. Use this when:

- You suspect corrupted local files
- Build artifacts are interfering with the sync
- You want a guaranteed clean state

## Direct-Use Methods

These methods are available on the `vcs` object for advanced usage outside the standard pipeline:

| Method | Description |
| --- | --- |
| `vcs.createTicket(config)` | Create a Perforce login ticket |
| `vcs.getLatestChangelist(config)` | Get the latest submitted changelist number |
| `vcs.unshelve(config)` | Unshelve a changelist |
| `vcs.getChangelistDescription(config)` | Get a changelist's description |
| `vcs.publish(config)` | Submit pending changes |

## Troubleshooting

| Issue | Solution |
| --- | --- |
| "Trust not established" | Run `p4 trust` on the agent. See [Server Setup - SSL Fingerprint](../Server-Setup#trusting-the-ssl-fingerprint). |
| "Client 'xxx' unknown" | Workspace name doesn't match. Check `P4_WORKSPACE` against P4V. |
| Sync takes too long | Narrow your view mapping. Only map folders needed for building. |
| "File(s) up-to-date" | Normal — nothing changed since last sync. |
| Ticket expired | Re-run `p4 login -p` and update the credential in Jenkins. |

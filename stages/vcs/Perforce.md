# perforce.sync()

Checks out your project from a Perforce/Helix Core depot. Supports workspace templates and direct depot mappings, with incremental syncs for fast builds.

## Usage

```groovy
stages {
    perforce.sync()
    // ...
}
```

With overrides:

```groovy
stages {
    perforce.sync(
        P4_HOST: 'ssl:perforce.buas.nl:1666',
        P4_FORCE_CLEAN: true
    )
    // ...
}
```

## Prerequisites

- **Plugin**: [P4 Plugin](https://plugins.jenkins.io/p4/)
- **Credential**: Perforce Password or Ticket credential in Jenkins (see [Server Setup - Perforce Credentials](../Server-Setup#perforce-credentials))
- **Workspace**: A Perforce workspace template or depot mapping (see [Workspace Setup](#workspace-setup) below)

## Parameters

| Parameter | Default | Description |
| --- | --- | --- |
| `P4_CREDENTIAL` | _(empty)_ | **Required.** Jenkins credential ID for Perforce |
| `P4_HOST` | `ssl:perforce.buas.nl:1666` | Perforce server host |
| `P4_WORKSPACE` | `jenkins-<JOB_NAME>` | Perforce workspace name (used as template if `P4_VIEW` is empty) |
| `P4_VIEW` | _(empty)_ | Workspace view mapping — if set, overrides `P4_WORKSPACE` template (see [Sync Modes](#sync-modes)) |
| `P4_FORCE_CLEAN` | `false` | Force a clean sync (re-downloads all files) |

## How It Works

1. Connects to the Perforce server using the provided credential
2. Creates or reuses a Jenkins workspace based on the template or depot mapping
3. Performs an incremental sync (only changed files) by default
4. Sets `ctx.vcsType`, `ctx.revision`, and `ctx.changelist` for downstream stages
5. On cleanup, reverts any pending changes in the workspace

### Sync Modes

- **Workspace template** (default): Uses the existing Perforce workspace named in `P4_WORKSPACE` as a template. Simplest option — create the workspace once in P4V and the pipeline reuses its view mapping.
- **View mapping** (`P4_VIEW` set): Defines the workspace view directly in the parameter. No existing workspace template needed. Format:

  ```text
  //depot/MyProject/... //${P4_WORKSPACE}/...
  ```

  Use `${P4_WORKSPACE}` as the client name in the right side of the mapping.

### Force Clean

When `P4_FORCE_CLEAN` is enabled, the sync discards all local files and re-downloads everything. Use this when:

- You suspect corrupted local files
- Build artifacts are interfering with the sync
- You want a guaranteed clean state

## Workspace Setup

You have two options for configuring how the pipeline syncs your Perforce depot:

### Option 1: Workspace Template (recommended)

Create a Perforce workspace to use as a template. The pipeline will clone its view mapping.

**In P4V:**

1. Right-click an existing template workspace (e.g., `jenkins-TemplatePipeline`)
2. Select **Create/Update Workspace from...**
3. Name it to match `P4_WORKSPACE` (defaults to `jenkins-<JOB_NAME>`, e.g., `jenkins-MyProject`)
4. Set **Root** to `C:\Jenkins\<JOB_NAME>`
5. Set **View** to your project's depot path:

   ```text
   //depot/MyProject/... //jenkins-MyProject/...
   ```

**Via CLI:**

```sh
p4 client -t jenkins-TemplatePipeline jenkins-MyProject
p4 client jenkins-MyProject  # edit root and view
```

### Option 2: View Mapping

Set `P4_VIEW` directly in the pipeline parameters — no workspace template needed:

```text
//depot/MyProject/... //${P4_WORKSPACE}/...
```

Use `${P4_WORKSPACE}` as the client name on the right side. The pipeline creates the workspace automatically.

> **Tip:** Only map the folder containing your `.uproject` file. Mapping the entire depot wastes sync time and disk space.

## Direct-Use Methods

These methods are available on the `perforce` object for advanced usage outside the standard pipeline:

| Method | Description |
| --- | --- |
| `perforce.createTicket(config)` | Create a Perforce login ticket |
| `perforce.getLatestChangelist(config)` | Get the latest submitted changelist number |
| `perforce.unshelve(config)` | Unshelve a changelist |
| `perforce.getChangelistDescription(config)` | Get a changelist's description |
| `perforce.publish(config)` | Submit pending changes |

## Troubleshooting

| Issue | Solution |
| --- | --- |
| "Trust not established" | Run `p4 trust` on the agent. See [Server Setup - SSL Fingerprint](../Server-Setup#trusting-the-ssl-fingerprint). |
| "Client 'xxx' unknown" | Workspace name doesn't match. Check `P4_WORKSPACE` against P4V. |
| Sync takes too long | Narrow your view mapping. Only map folders needed for building. |
| "File(s) up-to-date" | Normal — nothing changed since last sync. |
| Ticket expired | Re-run `p4 login -p` and update the credential in Jenkins. |

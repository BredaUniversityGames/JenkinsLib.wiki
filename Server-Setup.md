# Jenkins Server Setup

Administration guide for setting up and configuring a Jenkins server for BUAS game development projects. This guide covers plugin installation, security configuration, credential management, and multi-tenant isolation for student teams.

## Required Plugins

Install these plugins via **Manage Jenkins > Plugins > Available plugins**:

| Plugin                                                          | Purpose                                            |
| --------------------------------------------------------------- | -------------------------------------------------- |
| [**Pipeline**](https://plugins.jenkins.io/workflow-aggregator/) | Core pipeline support (usually pre-installed)      |
| [**P4**](https://plugins.jenkins.io/p4/)                        | Perforce/Helix Core integration                    |
| [**Git**](https://plugins.jenkins.io/git/)                      | Git SCM integration                                |
| [**Credentials**](https://plugins.jenkins.io/credentials/)      | Credential storage (usually pre-installed)         |
| [**Folders**](https://plugins.jenkins.io/cloudbees-folder/)     | Organize jobs into folders with scoped credentials |
| [**Workspace Cleanup**](https://plugins.jenkins.io/ws-cleanup/) | Clean workspaces after builds                      |

Optional plugins depending on which stages you use:

| Plugin                                         | Required for                                       |
| ---------------------------------------------- | -------------------------------------------------- |
| [**JUnit**](https://plugins.jenkins.io/junit/) | `test.ue5()`, `test.vs()` — test result publishing |

## Folder Structure

Use Jenkins Folders to isolate student teams. Each folder gets its own credential store, preventing teams from accessing each other's credentials.

```
Jenkins
├── Team-Alpha/              (Folder)
│   ├── Credentials          (only visible to Team-Alpha jobs)
│   │   ├── p4-alpha         (Perforce credential)
│   │   └── steam-alpha      (Steam credential)
│   └── Alpha-Build          (Pipeline job)
├── Team-Beta/               (Folder)
│   ├── Credentials          (only visible to Team-Beta jobs)
│   │   ├── p4-beta
│   │   └── discord-beta
│   └── Beta-Build
└── Shared/                  (Folder - optional)
    └── Credentials          (shared credentials, if any)
```

### Creating a Folder

1. Click **New Item**
2. Enter the team name (e.g., `Team-Alpha`)
3. Select **Folder**
4. Click **OK**

All pipeline jobs and credentials for that team go inside this folder.

## Credential Management

See the [Credentials](Credentials) page for full setup instructions covering Perforce tickets, Git PATs, SSH keys, GitHub Apps, and service credentials.

## Agent/Node Setup

JenkinsLib pipelines expect a Windows build agent.

### Requirements

- Windows 10/11 or Windows Server
- Node label: `Windows` (the pipeline uses `node('Windows')`)
- Tools installed on the agent:
  - Perforce CLI (`p4.exe`) if using `vcs.perforce()`
  - UE5 engine if using `build.ue5()`
  - MSBuild/Visual Studio if using `build.vs()`
  - SteamCMD if using `deploy.steam()`
  - Butler if using `deploy.itch()`
  - Python 3 if using `deploy.gdrive()` or `build.ue5()` with `MATCH_BUILD_ID`
  - BuildPatchTool if using `deploy.epic()`
  - sentry-cli if using `symbols.sentry()`

### Workspace Path

The pipeline uses a fixed workspace path: `C:\Jenkins\<JOB_NAME>`. This ensures workspace reuse between builds for faster incremental syncs.

Make sure the Jenkins agent has write access to `C:\Jenkins\`.

## Security Configuration

### Access Control

For a multi-student environment, use **Role-Based Access Control** (install the [Role-based Authorization Strategy](https://plugins.jenkins.io/role-strategy/) plugin) or **Matrix-based security**:

1. Go to **Manage Jenkins > Security**
2. Under **Authorization**, select your strategy
3. Configure so that:
   - Admins have full access
   - Students can only view/build jobs in their own folder
   - Students cannot access **Manage Jenkins** or **Credentials** at the top level

### Per-Folder Permissions

With the Folders plugin + Role-based Authorization:

1. Create a role per team (e.g., `team-alpha-developer`)
2. Grant the role:
   - `Job/Build`, `Job/Read`, `Job/Cancel` within their folder
   - No access to other folders or global settings
3. Assign students to their team's role

This ensures:
- Students can only see and run their own team's jobs
- Students cannot view or use other teams' credentials
- Students cannot modify Jenkins system settings

### Credential Isolation Checklist

- [ ] All student credentials are folder-scoped (not global)
- [ ] Each team has its own folder
- [ ] Students don't have access to **Manage Jenkins > Credentials**
- [ ] Perforce tickets are per-team (not a shared service account, unless intentional)
- [ ] Global credentials (if any) contain only shared, non-sensitive items

## Perforce Workspace Setup

### Creating a Workspace for a Project

Create a Perforce workspace that maps the depot paths needed for the build.

**In P4V:**

1. Right-click an existing template workspace (e.g., `jenkins-TemplatePipeline`)
2. Select **Create/Update Workspace from...**
3. Name it `jenkins-<ProjectName>` (e.g., `jenkins-MyProject`)
4. Set **Root** to `C:\Jenkins\<JOB_NAME>`
5. Set **View** to your project's depot path:

   ```
   //depot/MyProject/... //jenkins-MyProject/MyProject/...
   ```

**Via CLI:**

```sh
p4 client -t jenkins-TemplatePipeline jenkins-MyProject
p4 client jenkins-MyProject  # edit root and view
```

> **Tip:** Only map the folder containing your `.uproject` file. Mapping the entire depot wastes sync time and disk space.

### Workspace Template vs Depot Source

The `vcs.perforce()` stage supports two sync modes:

- **Workspace template** (`P4_USE_DEPOT_SOURCE = false`): Uses an existing workspace spec as a template. Jenkins creates a workspace named `jenkins-<JOB_NAME>` based on `P4_WORKSPACE`. Simplest option.

- **Depot source** (`P4_USE_DEPOT_SOURCE = true`): Uses the raw depot mapping from `P4_MAPPING` directly. Jenkins creates a workspace named `jenkins-<JOB_NAME>-<NODE_NAME>`. More flexible, no template workspace needed.

## Recommended Configuration

### Build Retention

Under **Manage Jenkins > System > Usage Statistics** or per-job configuration:

- Keep last 5-10 builds (game builds are large)
- Discard old builds to save disk space

### Executors

- Set executors per agent based on available CPU/RAM
- UE5 builds are resource-intensive — 1-2 executors per agent is typical
- VS builds are lighter — 2-4 executors may work

### Build Triggers

Configure per-job under job configuration:

- **Poll SCM**: check for changes on schedule (e.g., `H/15 * * * *` for every 15 min)
- **Webhook**: configure Git/Perforce to notify Jenkins on push/submit
- **Build periodically**: fixed schedule (e.g., `H 2 * * *` for nightly at 2 AM)

## Troubleshooting

| Issue                                     | Solution                                                                                                                     |
| ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| "Trust not established"                   | Server uses SSL and agent hasn't trusted the fingerprint. See [Trusting the SSL Fingerprint](Credentials#trusting-the-ssl-fingerprint). |
| "Client 'xxx' unknown"                    | Workspace name in `P4_WORKSPACE` doesn't match an existing workspace. Check name in P4V.                                     |
| Sync takes too long                       | View mapping is too broad. Narrow to only folders needed for building.                                                       |
| "File(s) up-to-date"                      | Normal — nothing changed since last sync.                                                                                    |
| Students can see other teams' credentials | Credentials are stored globally. Move them to folder-scoped credentials.                                                     |
| Ticket expired                            | Re-run `p4 login -p` to generate a new ticket and update the credential in Jenkins.                                          |

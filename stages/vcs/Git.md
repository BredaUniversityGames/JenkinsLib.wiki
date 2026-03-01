# git.sync()

Checks out your project from a Git repository using the Jenkins Git plugin.

## Usage

```groovy
stages {
    git.sync()
    // ...
}
```

With overrides:

```groovy
stages {
    git.sync(
        GIT_BRANCH: 'develop'
    )
    // ...
}
```

## Prerequisites

- **Plugin**: Git plugin (usually pre-installed)
- **Credential**: Git credential in Jenkins for private repos (see [Server Setup - Git Credentials](../Server-Setup#git-credentials))

## Parameters

| Parameter | Default | Description |
| --- | --- | --- |
| `GIT_REPO_URL` | _(empty)_ | Git repository URL |
| `GIT_BRANCH` | `main` | Git branch to build |
| `GIT_CREDENTIALS_ID` | _(empty)_ | Jenkins credential ID for Git auth (leave empty for public repos) |

## How It Works

1. Clones or fetches from the Git repository
2. Checks out the specified branch
3. Sets `ctx.vcsType = 'Git'` and `ctx.revision` (commit hash) for downstream stages

## Direct-Use Methods

| Method | Description |
| --- | --- |
| `git.getCommitHash()` | Get the current HEAD commit hash |
| `git.getCommitMessage()` | Get the latest commit message |

## Credential Setup

For private repositories, create a credential in your team's Jenkins folder:

**HTTPS:**
- **Kind**: `Username with password`
- **Username**: your Git username
- **Password**: personal access token
- **ID**: e.g., `git-myproject`

**SSH:**
- **Kind**: `SSH Username with private key`
- **Username**: `git`
- **Private Key**: paste your SSH private key

Use the credential ID as the `GIT_CREDENTIALS_ID` parameter.

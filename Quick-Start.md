# Quick Start

Set up a Jenkins pipeline for your project in 5 steps.

## Step 1: Add the Jenkinsfile to Your Project

Copy the root `Jenkinsfile` from this repository into the root of your project repository. Uncomment the modules you need:

```groovy
library identifier: 'JenkinsLib@main',
    retriever: modernSCM([$class: 'GitSCMSource',
        remote: 'https://github.com/BredaUniversityGames/JenkinsLib'])

stages {
    vcs.perforce()
    build.ue5()
    // deploy.steam()
    notify.discord()
}
```

If your project uses Git, commit and push the Jenkinsfile to the branch you want to build (e.g., `main`). If your project uses Perforce, submit it to the depot.

## Step 2: Create a Pipeline Job

1. Log in to your Jenkins server
2. Click **New Item** in the left sidebar
3. Enter a name for your job (e.g., `MyGame-Build`)
4. Select **Pipeline** as the job type
5. Click **OK**

## Step 3: Configure the Pipeline Source

Under the **Pipeline** section at the bottom of the job configuration page:

**For Git repositories:**

1. Set **Definition** to `Pipeline script from SCM`
2. Set **SCM** to `Git`
3. Enter your **Repository URL**
4. If private, select the appropriate **Credentials** (see [Server Setup - Git Credentials](Server-Setup#git-credentials))
5. Set **Branch Specifier** to `*/main` (or your build branch)
6. Leave **Script Path** as `Jenkinsfile`

**For Perforce repositories:**

1. Set **Definition** to `Pipeline script from SCM`
2. Set **SCM** to `Perforce Software`
3. Select your **Perforce Credentials** (see [Server Setup - Perforce Credentials](Server-Setup#perforce-credentials))
4. Set **Workspace behaviour** to `Manual (custom view)`
5. Configure the workspace fields:
   - **Workspace name**: your workspace name (e.g., `jenkins-MyProject`)
   - **Options**: check `CLOBBER`
   - **View Mappings**: your depot-to-workspace mapping (e.g., `//depot/MyProject/... //jenkins-MyProject/MyProject/...`)
6. Under **Populate options**, select `Auto cleanup and sync` with **REPLACE** and **DELETE** checked, **QUIET** checked
7. Leave **Script Path** as `Jenkinsfile`
8. **Uncheck** **Lightweight checkout** (required for Perforce — Jenkins needs a full sync to find the Jenkinsfile)

## Step 4: First Run (Parameter Population)

1. Click **Save**
2. Click **Build Now**
3. This first build will likely fail — that is expected. It registers all pipeline parameters with Jenkins.
4. After it completes, you should see **Build with Parameters** in the left sidebar.

## Step 5: Configure Parameters and Build

1. Click **Build with Parameters**
2. Fill in the parameters relevant to your project (paths, credentials, etc.)
3. Click **Build**

Each stage has its own set of parameters. See the [stage reference pages](Home#stage-reference) for details on what each parameter does.

> **Tip:** Jenkins remembers the last parameter values you used. You only need to configure them once.

## Next Steps

- [Server Setup](Server-Setup) — If you need to install plugins or configure credentials
- [Stage Reference](Home#stage-reference) — Detailed documentation for each stage
- [Architecture](Architecture) — How the module system works

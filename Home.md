# JenkinsLib

A Jenkins Shared Library for Breda University of Applied Sciences game development projects. Provides a modular, composable pipeline that supports UE5 and Visual Studio builds with multiple deployment targets.

## Example Jenkinsfile

```groovy
library identifier: 'JenkinsLib@main',
    retriever: modernSCM([$class: 'GitSCMSource',
        remote: 'https://github.com/BredaUniversityGames/JenkinsLib'])

stages {
    vcs.perforce()
    build.ue5()
    test.ue5()
    deploy.steam()
    deploy.itch()
    notify.discord()
}
```

Comment or uncomment modules to add or remove stages and their parameters. Each module can accept overrides for default parameter values:

```groovy
stages {
    vcs.perforce(P4_HOST: 'ssl:custom.host:1666')
    build.ue5(BUILD_CONFIG: 'Shipping')
    deploy.steam()
    notify.discord()
}
```

## Documentation

### Getting Started

- [Quick Start](Quick-Start) - Set up your first pipeline in 5 minutes
- [Server Setup](Server-Setup) - Jenkins server administration (plugins, security, credentials)

### Stage Reference

Pick one module from each category. Comment out what you don't need.

**Version Control** (pick one)

- [vcs.perforce()](stages/VCS-Perforce) - Perforce/Helix Core
- [vcs.git()](stages/VCS-Git) - Git/GitHub

**Build** (pick one)

- [build.ue5()](stages/Build-UE5) - Unreal Engine 5
- [build.vs()](stages/Build-VS) - Visual Studio / MSBuild

**Testing** (optional, must match build engine)

- [test.ue5()](stages/Test-UE5) - UE5 Automation Tests
- [test.vs()](stages/Test-VS) - CTest / GoogleTest

**Deployment** (optional, any combination)

- [deploy.steam()](stages/Deploy-Steam) - Steam via SteamCMD
- [deploy.itch()](stages/Deploy-Itch) - itch.io via Butler
- [deploy.gdrive()](stages/Deploy-GDrive) - Google Drive upload
- [deploy.epic()](stages/Deploy-Epic) - Epic Games Store via BuildPatchTool

**Code Review** (optional)

- [review.swarm()](stages/Review-Swarm) - Helix Swarm

**Debug Symbols** (optional)

- [symbols.sentry()](stages/Symbols-Sentry) - Sentry symbol upload

**Notifications** (optional)

- [notify.discord()](stages/Notify-Discord) - Discord webhooks

### Reference

- [Architecture](Architecture) - Module system, design principles, how to extend

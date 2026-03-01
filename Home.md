# JenkinsLib

A Jenkins Shared Library for Breda University of Applied Sciences game development projects. Provides a modular, composable pipeline that supports UE5 and Visual Studio builds with multiple deployment targets.

## Example Jenkinsfile

```groovy
library identifier: 'JenkinsLib@main',
    retriever: modernSCM([$class: 'GitSCMSource',
        remote: 'https://github.com/BredaUniversityGames/JenkinsLib'])

stages {
    perforce.sync()
    ue5.build()
    ue5.test()
    steam.deploy()
    itch.deploy()
    discord.notify()
}
```

Comment or uncomment modules to add or remove stages and their parameters. Each module can accept overrides for default parameter values:

```groovy
stages {
    perforce.sync(P4_HOST: 'ssl:custom.host:1666')
    ue5.build(UE5_BUILD_CONFIG: 'Shipping')
    steam.deploy()
    discord.notify()
}
```

## Documentation

### Getting Started

- [Quick Start](Quick-Start) - Set up your first pipeline in 5 minutes
- [Server Setup](Server-Setup) - Jenkins server administration (plugins, security, agents)
- [Credentials](Credentials) - Perforce tickets, Git PATs, SSH keys, GitHub Apps

### Stage Reference

Pick one module from each category. Comment out what you don't need.

**Version Control** (pick one)

- [perforce.sync()](stages/vcs/Perforce) - Perforce/Helix Core
- [git.sync()](stages/vcs/Git) - Git/GitHub

**Build** (pick one)

- [ue5.build()](stages/build/Build-UE5) - Unreal Engine 5
- [vs.build()](stages/build/Build-VS) - Visual Studio / MSBuild

**Testing** (optional, must match build engine)

- [ue5.test()](stages/test/Test-UE5) - UE5 Automation Tests
- [vs.test()](stages/test/Test-VS) - CTest / GoogleTest

**Deployment** (optional, any combination)

- [steam.deploy()](stages/deploy/Steam) - Steam via SteamCMD
- [itch.deploy()](stages/deploy/Itch) - itch.io via Butler
- [gdrive.deploy()](stages/deploy/GDrive) - Google Drive upload
- [epic.deploy()](stages/deploy/Epic) - Epic Games Store via BuildPatchTool

**Code Review** (optional)

- [swarm.review()](stages/review/Swarm) - Helix Swarm

**Debug Symbols** (optional)

- [sentry.upload()](stages/symbols/Sentry) - Sentry symbol upload

**Notifications** (optional)

- [discord.notify()](stages/notify/Discord) - Discord webhooks

### Reference

- [Architecture](Architecture) - Module system, design principles, how to extend

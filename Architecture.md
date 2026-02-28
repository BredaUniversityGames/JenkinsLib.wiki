# Architecture

## Module Organization

Modules are organized as grouped `vars/` scripts with implementation classes in `src/com/buas/`:

| Script | Methods | Purpose |
| --- | --- | --- |
| `vcs.groovy` | `vcs.perforce()`, `vcs.git()` | Version control |
| `build.groovy` | `build.ue5()`, `build.vs()` | Build systems |
| `test.groovy` | `test.ue5()`, `test.vs()` | Testing |
| `deploy.groovy` | `deploy.steam()`, `deploy.itch()`, `deploy.gdrive()`, `deploy.epic()` | Deployment |
| `notify.groovy` | `notify.discord()` | Notifications |
| `review.groovy` | `review.swarm()` | Code reviews |
| `symbols.groovy` | `symbols.sentry()` | Debug symbols |
| `stages.groovy` | `stages { ... }` | Pipeline orchestrator |

Utilities (unchanged):

| Script | Purpose |
| --- | --- |
| `log.groovy` | Logging (`log()`, `log.warning()`, `log.error()`) |
| `testRunner.groovy` | Generic test runner (CTest, GoogleTest) |
| `utilWin.groovy` | Windows path helpers |
| `utilZip.groovy` | Zip/unzip operations |
| `utilPython.groovy` | Python script runner |

## How It Works

### Registration Phase

When you write:

```groovy
stages {
    vcs.perforce()
    build.ue5()
    deploy.steam()
    notify.discord()
}
```

Each method (e.g., `deploy.steam()`) creates an implementation class and registers a module with the orchestrator:

```groovy
def steam(Map overrides = [:]) {
    def impl = new com.buas.deploy.Steam(this)
    ModuleRegistry.register(
        category: 'deploy',
        name: 'Steam',
        params: impl.pipelineParams(overrides),
        execute: { params, ctx -> impl.execute(params, ctx) },
        hasCleanup: false
    )
}
```

### Execution Phase

`stages.groovy` collects all registered modules, then executes them in order:

1. **Parameter collection** — all module parameters are merged and registered with Jenkins
2. **Sequential execution** by category: `vcs` > `build` > `test` > `review` > `deploy` > `symbols`
3. **Deploy stages run in parallel** — multiple deploy targets execute simultaneously
4. **Notifications** run in the `finally` block (always execute, even on failure)
5. **Cleanup** runs for modules that registered a cleanup closure

### Context Passing

A `ctx` map is passed through all stages, allowing modules to share data:

```
vcs.perforce() → sets ctx.revision, ctx.changelist, ctx.vcsType
build.ue5()    → sets ctx.buildConfig, ctx.buildPlatform, ctx.engineRoot
test.ue5()     → sets ctx.testResults
deploy.steam() → reads ctx.outputDir, ctx.buildPlatform
notify.discord() → reads ctx.revision, ctx.buildConfig, ctx.testResults
```

## Design Principles

1. **Stateless modules** — no module-level mutable state. All config passed via Map parameters.
2. **Pluggable modules** — add new implementations by creating a class in `src/com/buas/` and a registration method in the corresponding `vars/` script.
3. **Parallel deployments** — independent deploy stages run simultaneously.
4. **Secure credentials** — all secrets use Jenkins `withCredentials`, never raw parameters.
5. **Closure-based dispatch** — modules register execute/cleanup/notify closures, allowing multiple modules per `vars/` script.

## src/ Class Pattern

Each implementation class follows this pattern:

```groovy
package com.buas.deploy

class Steam implements Serializable {
    def steps  // pipeline context for Jenkins DSL steps

    Steam(steps) {
        this.steps = steps
    }

    def pipelineParams(Map overrides = [:]) {
        return [
            steps.string(name: 'STEAM_APP_ID', defaultValue: overrides.STEAM_APP_ID ?: '',
                   description: 'Steam App ID'),
            // ...
        ]
    }

    def execute(Map params, Map ctx) {
        deploy(appId: params.STEAM_APP_ID, /* ... */)
    }

    def deploy(Map config) {
        steps.bat(label: "Deploy to Steam", script: "...")
    }
}
```

Jenkins DSL calls (`bat`, `withCredentials`, `writeFile`, etc.) are accessed via `steps.bat(...)`, `steps.withCredentials(...)`, etc.

## Adding a New Module

### Example: Adding a Slack Notification Channel

1. **Create the implementation class** at `src/com/buas/notify/Slack.groovy`:

   ```groovy
   package com.buas.notify

   class Slack implements Serializable {
       def steps

       Slack(steps) { this.steps = steps }

       def pipelineParams(Map overrides = [:]) {
           return [
               steps.string(name: 'SLACK_WEBHOOK', defaultValue: overrides.SLACK_WEBHOOK ?: '',
                      description: 'Slack webhook URL')
           ]
       }

       def executeNotify(String status, Map params, Map ctx) {
           if (!params.SLACK_WEBHOOK) return
           // Send Slack notification...
       }
   }
   ```

2. **Add a registration method** to `vars/notify.groovy`:

   ```groovy
   def slack(Map overrides = [:]) {
       def impl = new com.buas.notify.Slack(this)
       ModuleRegistry.register(
           category: 'notify',
           name: 'Slack',
           params: impl.pipelineParams(overrides),
           notify: { status, params, ctx -> impl.executeNotify(status, params, ctx) },
           hasCleanup: false
       )
   }
   ```

3. **Use it in a Jenkinsfile:**

   ```groovy
   stages {
       vcs.perforce()
       build.ue5()
       notify.discord()
       notify.slack()
   }
   ```

## Groups System (Swarm/Discord Integration)

The `review.swarm()` and `notify.discord()` modules use a JSON groups format for managing team participants and Discord mentions:

```json
{
  "groups": [
    {
      "name": "TeamLead",
      "discordID": "123456789",
      "swarmID": ["swarmuser1"],
      "type": "user"
    },
    {
      "name": "Developers",
      "discordID": "987654321",
      "swarmID": ["dev1", "dev2"],
      "type": "role"
    }
  ]
}
```

Types control Discord mention format:

| Type | Discord Format |
| --- | --- |
| `user` | `<@ID>` |
| `role` | `<@&ID>` |
| `channel` | `<#ID>` |

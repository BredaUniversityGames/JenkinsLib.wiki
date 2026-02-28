# build.ue5()

Builds an Unreal Engine 5 project using RunUAT. Supports Blueprint, Precompiled, and Custom build methods.

## Usage

```groovy
stages {
    vcs.perforce()
    build.ue5()
    // ...
}
```

With overrides:

```groovy
stages {
    vcs.perforce()
    build.ue5(
        BUILD_CONFIG: 'Shipping',
        UE5_BUILD_METHOD_CHOICES: ['Precompiled', 'Blueprint']
    )
    // ...
}
```

## Prerequisites

- UE5 engine installed on the build agent
- The `.uproject` file accessible in the workspace

## Parameters

| Parameter | Default | Description |
| --- | --- | --- |
| `UE5_BUILD_METHOD` | `Blueprint` | Build method: `Blueprint`, `Precompiled`, or `Custom` |
| `UE5_ENGINE_ROOT` | _(empty)_ | Path to UE5 engine root (e.g., `C:\UE_5.3`) |
| `UE5_PROJECT_PATH` | _(empty)_ | Absolute path to `.uproject` file |
| `UE5_PROJECT_NAME` | _(empty)_ | Project name (without extension) |
| `UE5_CUSTOM_FLAGS` | `-Cook -Allmaps -Build -Stage -Pak -Rocket -Prereqs -Package` | Custom RunUAT flags (only for Custom method) |
| `BUILD_CONFIG` | `Development` | Build configuration (`Development`, `Shipping`, `DebugGame`, `Debug`, `Test`) |
| `BUILD_PLATFORM` | `Win64` | Target platform (`Win64`, `Linux`, `PS5`) |
| `MATCH_BUILD_ID` | `false` | Run MatchBuildID.py before build (for precompiled engines with plugins) |

## Build Methods

### Blueprint

Standard packaging for Blueprint-only or full-source projects. Compiles everything from source.

### Precompiled

For projects using a precompiled engine (e.g., installed via Epic Games Launcher or a shared prebuilt engine). Skips editor compilation. Uses `-nocompileeditor -skipbuildeditor -nocompile -nocompileuat`.

### Custom

Uses the flags specified in `UE5_CUSTOM_FLAGS`. Use this when Blueprint or Precompiled don't match your needs.

## How It Works

1. Optionally runs `MatchBuildID.py` to sync build IDs between engine and project plugins
2. Runs `RunUAT.bat BuildCookRun` with the appropriate flags for the selected method
3. Archives the build output to `ctx.outputDir`
4. Sets `ctx.buildConfig`, `ctx.buildPlatform`, `ctx.engineRoot`, `ctx.projectPath`, `ctx.buildEngine` for downstream stages

## Direct-Use Methods

These methods are available on the `build` object:

| Method | Description |
| --- | --- |
| `build.runTests(config)` | Run UE5 automation tests |
| `build.getTestResults()` | Read test results JSON |
| `build.getJUnitXMLFromJSON(json)` | Convert UE5 test JSON to JUnit XML |
| `build.fixupRedirects(config)` | Fix up redirectors in the project |

## Troubleshooting

| Issue | Solution |
| --- | --- |
| "Unknown UE5 build method" | Check `UE5_BUILD_METHOD` is one of: Blueprint, Precompiled, Custom |
| Build fails with precompiled engine | Try enabling `MATCH_BUILD_ID` to sync build IDs |
| Missing engine path | Set `UE5_ENGINE_ROOT` to the engine installation root (the folder containing `Build/BatchFiles/`) |
| Cook errors | Ensure all content is saved and there are no broken references |

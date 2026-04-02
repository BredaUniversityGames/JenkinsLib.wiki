<!-- markdownlint-disable MD001 MD041 -->
# zip.pack()

Creates a ZIP archive from a source directory. Works with any build system — no CPack configuration or `install()` rules required.

## Usage

```groovy
stages {
    git.sync()
    cmake.build()
    zip.pack(ZIP_SOURCE_DIR: 'build/${CMAKE_BUILD_PRESET}/bin/game')
    github.release()
}
```

Inside a matrix:

```groovy
stages {
    git.sync()
    matrix(CMAKE_BUILD_PRESET: ['Developer-Packaging', 'Release-Game']) {
        cmake.build()
        zip.pack(ZIP_SOURCE_DIR: 'build/${CMAKE_BUILD_PRESET}/bin/game')
    }
    github.release()
}
```

## Parameters

| Parameter | Default | Description |
| --- | --- | --- |
| `ZIP_SOURCE_DIR` | _(required)_ | Directory to archive. Supports `${PARAM}` placeholders resolved from pipeline parameters |
| `ZIP_ARCHIVE_NAME` | _(source dir name)_ | Output filename without `.zip` extension. Supports `${PARAM}` placeholders |
| `ZIP_METHOD` | `7z` | Compression tool: `7z` (requires 7-Zip on agent) or `powershell` |

## How It Works

1. Resolves `${PARAM}` placeholders in `ZIP_SOURCE_DIR` and `ZIP_ARCHIVE_NAME` against pipeline parameters (including matrix axis values)
2. Verifies the source directory exists
3. Creates a `.zip` archive in the workspace root using 7-Zip or PowerShell
4. Sets `ctx.outputDir` to the archive path

The archive is placed in the workspace root so deploy modules like `github.release()` (with `GH_RELEASE_ASSETS = '*.zip'`) can find it.

## Troubleshooting

| Issue | Solution |
| --- | --- |
| "source directory does not exist" | Check that the `ZIP_SOURCE_DIR` path is correct and that a build stage ran first |
| "'7z' is not recognized" | Install 7-Zip on the Jenkins agent, or set `ZIP_METHOD` to `powershell` |
| `github.release()` can't find the zip | Ensure `GH_RELEASE_ASSETS` glob matches the archive name (default `*.zip` works) |

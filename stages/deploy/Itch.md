# itch.deploy()

Deploys your build to itch.io via [Butler](https://itch.io/docs/butler/).

## Usage

```groovy
stages {
    perforce.sync()
    ue5.build()
    itch.deploy()
    discord.notify()
}
```

## Prerequisites

- [Butler](https://itch.io/docs/butler/) installed on the build agent
- An itch.io account with a game page created
- Butler API key stored as a Jenkins credential

## Parameters

| Parameter | Default | Description |
| --- | --- | --- |
| `ITCH_BUTLER_PATH` | _(empty)_ | Path to Butler executable |
| `ITCH_CREDENTIALS_ID` | _(empty)_ | Jenkins credential ID for Butler API key |
| `ITCH_TARGET` | _(empty)_ | itch.io target (`user/game:channel`) |

## Credential Setup

1. Get your Butler API key from [itch.io API keys](https://itch.io/user/settings/api-keys)
2. Navigate to your team's folder in Jenkins
3. **Credentials** > **Add Credentials**
4. **Kind**: `Secret text`
5. **Secret**: paste your Butler API key
6. **ID**: e.g., `itch-myproject`

## How It Works

1. Locates the platform-specific build output directory
2. Pushes the build to itch.io using `butler push`
3. Butler handles diffing and incremental uploads automatically

## Target Format

The `ITCH_TARGET` parameter uses the format `username/game-name:channel`:

- `myteam/awesome-game:win64` — uploads to the win64 channel
- `myteam/awesome-game:linux` — uploads to the linux channel

Channels are created automatically if they don't exist.

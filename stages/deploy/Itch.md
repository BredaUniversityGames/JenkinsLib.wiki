# itch.deploy()

Deploys your build to itch.io via [Butler](https://itch.io/docs/butler/).

## Usage

```groovy
stages {
    perforce.sync()
    ue5.build()
    itch.deploy()
    discord.alert()
}
```

## Prerequisites

- [Butler](https://itch.io/docs/butler/) installed on the build agent
- `ITCH_BUTLER_PATH` environment variable set on the Jenkins node (see [Server Setup — Environment Variables](../../Server-Setup#environment-variables))
- A game page created on itch.io (see [Creating a Game Page](#creating-a-game-page))
- Butler API key stored as a Jenkins credential (see [Credential Setup](#credential-setup))

## Parameters

| Parameter | Default | Description |
| --- | --- | --- |
| `ITCH_CREDENTIALS_ID` | _(empty)_ | Jenkins credential for Butler API key (Secret text) |
| `ITCH_TARGET` | _(empty)_ | itch.io target (`user/game:channel`) — see [Target Format](#target-format) |

## Creating a Game Page

Butler pushes to an existing game page — it does not create one. You must create the page on itch.io before running the pipeline.

1. Go to [https://itch.io/game/new](https://itch.io/game/new)
2. Fill in the **Title** field — itch.io generates a URL slug from this (e.g., `Awesome Game` becomes `awesome-game`)
3. Set **Kind of project** to **Downloadable** (the default)
4. Set **Pricing** and **Visibility** as desired
5. Click **Save** — the page does not need to be public for Butler uploads to work

> **Note:** For HTML5 games, set **Kind of project** to **HTML** instead of **Downloadable**, and after the first Butler push, tag the channel as playable in browser from the **Edit game** page.

## Credential Setup

1. Get your Butler API key from [itch.io API keys](https://itch.io/user/settings/api-keys) — look for the key with source `wharf`, or generate a new one
2. Navigate to your team's folder in Jenkins
3. **Credentials** > **Add Credentials**
4. **Kind**: `Secret text`
5. **Secret**: paste your Butler API key
6. **ID**: e.g., `itch-myproject`

> **Security:** Your API key is a secret. If it ever appears in build logs, revoke it immediately from the [API keys page](https://itch.io/user/settings/api-keys) and create a new one.

## Target Format

The `ITCH_TARGET` parameter uses the format `user/game:channel`:

- **`user`** — your itch.io username or organization name
- **`game`** — the URL slug of your game page (visible in the URL: `https://user.itch.io/game`)
- **`channel`** — a label for this upload slot (e.g., `win64`, `linux`, `osx`)

### Examples

- `myteam/awesome-game:win64` — uploads to the win64 channel
- `myteam/awesome-game:linux` — uploads to the linux channel
- `myteam/awesome-game:osx` — uploads to the macOS channel

### Channel Platform Auto-Detection

Butler automatically tags uploads based on keywords in the channel name:

| Keyword in channel name | Tagged as |
| --- | --- |
| `win` or `windows` | Windows |
| `linux` | Linux |
| `mac` or `osx` | macOS |
| `android` | Android |

A channel name can contain multiple platform keywords (e.g., `win-linux-mac-stable`). Use lowercase with dashes (kebab-case) for channel names.

Channels are created automatically on the first push — no manual setup required. Subsequent pushes to the same channel update the existing upload, and Butler handles diffing and incremental uploads automatically.

## How It Works

1. Locates the platform-specific build output directory
2. Pushes the build to itch.io using `butler push`
3. Butler handles diffing and incremental uploads automatically

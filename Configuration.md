# Configuration

Octopal configuration lives at `~/.octopal/config.toml` (or `$OCTOPAL_HOME/config.toml`).

## Config File

Create a default config with [`octopal init`](CLI-Reference), or let [`octopal setup`](Getting-Started) generate one during onboarding.

```toml
# Octopal configuration

# Git remote URL for your PARA vault
vaultRemoteUrl = "https://github.com/youruser/my-vault.git"

[server]
# Port for the octopal daemon (default: 3847)
port = 3847

# Set via: octopal serve --set-password
# passwordHash = ""

# Auto-generated on first login
# tokenSecret = ""

[scheduler]
# Whether the scheduler is enabled (default: true)
enabled = true

# How often the scheduler checks for due tasks, in seconds (default: 60)
tickIntervalSeconds = 60

[discord]
# Bot token for the Discord connector
# botToken = ""

# Discord user IDs allowed to interact with the bot
# allowedUsers = []

# Channel IDs where the bot listens and creates threads automatically
# channels = []
```

## Config Options Reference

### Root

| Key | Type | Description |
|-----|------|-------------|
| `vaultRemoteUrl` | string | Git remote URL for the vault repository |
| `vaultBaseUrl` | string | Base URL for the web vault viewer (e.g., `https://vault.example.com`). When set, note references become clickable links |

### `[server]`

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `port` | number | `3847` | Port for the HTTP/WebSocket daemon |
| `passwordHash` | string | — | scrypt hash of the admin password (set via `--set-password`) |
| `tokenSecret` | string | — | Secret for signing JWT tokens (auto-generated) |

### `[scheduler]`

See [Scheduler](Scheduler) for full documentation on scheduled tasks.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enabled` | boolean | `true` | Enable/disable the task scheduler |
| `tickIntervalSeconds` | number | `60` | How often to check for due tasks |

### `[discord]`

See [Connectors](Connectors) for Discord setup instructions.

| Key | Type | Description |
|-----|------|-------------|
| `botToken` | string | Discord bot token |
| `allowedUsers` | string[] | Discord user IDs allowed to message the bot |
| `channels` | string[] | Channel IDs where the bot creates threads on new messages |

### `[voice]`

See [Connectors § Discord Voice](Connectors#discord-voice) for setup instructions.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `sttProvider` | string | `"openai-whisper"` | STT provider name (must be registered in the provider registry) |
| `ttsProvider` | string | `"openai-tts"` | TTS provider name |
| `vadSilenceMs` | number | `800` | Silence duration (ms) before considering speech ended |
| `vadEnergyThreshold` | number | `0.01` | RMS energy threshold (0–1) to detect speech |

### `[voice.openai]`

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `apiKey` | string | `$OPENAI_API_KEY` | OpenAI API key for STT/TTS |
| `sttModel` | string | `"whisper-1"` | Whisper model name |
| `ttsModel` | string | `"tts-1"` | TTS model name |
| `ttsVoice` | string | `"alloy"` | TTS voice (alloy, ash, coral, echo, fable, onyx, nova, sage, shimmer) |

## Environment Variables

Environment variables override config file values:

| Variable | Overrides | Description |
|----------|-----------|-------------|
| `OCTOPAL_HOME` | Config directory | Default: `~/.octopal` |
| `OCTOPAL_VAULT_PATH` | `vaultRemoteUrl` (local path) | Direct path to vault directory |
| `OCTOPAL_VAULT_REMOTE` | `vaultRemoteUrl` | Git remote URL |
| `OCTOPAL_SERVER_PORT` | `server.port` | Daemon port |
| `OCTOPAL_DISCORD_BOT_TOKEN` | `discord.botToken` | Discord bot token |
| `OCTOPAL_DISCORD_ALLOWED_USERS` | `discord.allowedUsers` | Comma-separated user IDs |
| `OCTOPAL_DISCORD_CHANNELS` | `discord.channels` | Comma-separated channel IDs |
| `OCTOPAL_VAULT_BASE_URL` | `vaultBaseUrl` | Web vault viewer URL |

## File Locations

| Path | Purpose |
|------|---------|
| `~/.octopal/config.toml` | Main configuration file |
| `~/.octopal/vault/` | Cloned vault directory |
| `~/.octopal/skills/` | User-installed skills |
| `<vault>/Meta/conventions.md` | User-defined agent behavior overrides |
| `<vault>/Meta/identity.md` | User self-description (injected into agent context) |
| `<vault>/Meta/schedules/*.toml` | Scheduled task definitions |
| `<vault>/Meta/schedules/history.md` | Schedule execution log |
| `<vault>/Meta/skills/` | Vault-synced [skills](Skills-System) |

## Vault-Level Configuration

Two special files inside the vault customize agent behavior:

### `Meta/identity.md`

Describe yourself so the agent knows who you are:

```markdown
I'm a software engineer working at Acme Corp. I use he/him pronouns.
My main projects are the internal dashboard and the public API.
```

### `Meta/conventions.md`

Override default agent behaviors:

```markdown
- Always use American English spelling
- Prefer creating tasks in project-specific files, not a global task list
- When ingesting meeting notes, always create a separate journal entry
```

These files are loaded into the agent's system prompt at session creation.

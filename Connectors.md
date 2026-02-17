# Connectors

Connectors allow Octopal to be accessed from different channels — Discord, remote machines, or custom integrations.

## Connector Types

### In-Process Connectors

Run inside the daemon process. They have direct access to the `SessionStore` and don't use WebSocket.

**Example:** Discord connector (`@octopal/connector-discord`)

### Remote Connectors

Standalone processes that connect to the daemon via WebSocket. They can run on any machine with network access to the daemon.

**Example:** Remote shell connector (`@octopal/connector`)

## Discord Connector

The Discord connector (`@octopal/connector-discord`) turns Octopal into a Discord bot.

### Setup

1. Create a Discord bot at [discord.com/developers](https://discord.com/developers/applications)
2. Enable the **Message Content** intent
3. Invite the bot to your server with appropriate permissions
4. Configure in [`config.toml`](Configuration):

```toml
[discord]
botToken = "your-bot-token"
allowedUsers = ["your-discord-user-id"]
channels = ["channel-id-1", "channel-id-2"]
```

Or via environment variables:
```bash
export OCTOPAL_DISCORD_BOT_TOKEN="your-bot-token"
export OCTOPAL_DISCORD_ALLOWED_USERS="user-id-1,user-id-2"
export OCTOPAL_DISCORD_CHANNELS="channel-id-1,channel-id-2"
```

### Behavior

- **DMs**: The bot responds directly to allowed users. Session ID: `discord-dm-{userId}`
- **Channels**: When a message is sent in a configured channel, the bot:
  1. Creates a new thread (using a Haiku model to generate the title)
  2. Responds in the thread
  3. Subsequent messages in the thread continue the same session
  Session ID: `discord-th-{threadId}`
- **Threads**: Messages in existing threads are routed to the corresponding session

### Discord-Specific Tools

The Discord connector registers additional tools with the session store:
- Embed formatting
- Channel reading
- Message sending

These tools are available in all sessions when the Discord connector is active.

### Discord Voice

Octopal can join Discord voice channels for real-time voice conversations. When an allowed user joins a voice channel, Octopal auto-joins, listens via speech-to-text, and responds via text-to-speech.

#### Voice Setup

1. Enable the **Server Members** intent in the Discord Developer Portal (required for `GuildVoiceStates`)
2. Configure voice providers in [`config.toml`](Configuration):

```toml
[voice]
sttProvider = "openai-whisper"
ttsProvider = "openai-tts"

[voice.openai]
# Falls back to OPENAI_API_KEY env var if omitted
# apiKey = ""
ttsVoice = "alloy"
```

3. Restart the daemon — voice support activates automatically when both `sttProvider` and `ttsProvider` are set

#### Voice Behavior

- **Auto-join**: When an allowed user (from `discord.allowedUsers`) joins any voice channel, Octopal joins and starts listening
- **Turn-taking**: Energy-based voice activity detection (VAD) detects when the user finishes speaking. Configurable via `vadSilenceMs` (default: 800ms) and `vadEnergyThreshold` (default: 0.01)
- **No barge-in**: Octopal finishes speaking before listening again
- **Single user**: One allowed user per voice channel session
- **Session ID**: `voice-discord-{userId}`

#### Voice Mode Agent

During voice calls, the agent operates in a special conversational mode:
- **Concise responses** — 1-3 sentences, spoken-friendly (no markdown, no bullet points)
- **Limited inline tools** — only `search_vault`, `read_note`, `read_vault_structure`, `list_category`, and background task tools
- **Background dispatch** — write operations and heavy tools (web search, remote execute) are dispatched via `spawn_background_task`
- **Auto-transcript** — every voice call is logged and saved to the vault on disconnect

#### Voice Pipeline Architecture

```
Discord Voice Channel → Opus decode → PCM mono 48kHz
    → VAD (silence detection) → STT (Whisper) → Agent session → TTS (OpenAI)
    → PCM mono → stereo → Discord playback
```

The voice pipeline (`@octopal/voice`) is platform-agnostic — Discord is the first implementation, but the STT/TTS provider interfaces and VAD can be reused for WebRTC, Twilio, or other voice platforms.

## Remote Connector

The remote connector (`@octopal/connector`) lets you connect external machines to the daemon. It includes a CLI binary (`octopal-connector`) and a built-in shell handler.

### How It Works

1. The connector process starts on a remote machine
2. It connects to the daemon via WebSocket (with auto-reconnect)
3. It registers its capabilities (e.g., `shell`)
4. The agent can then use `remote_execute` to run commands on that machine

### Quick Start

```bash
# On the daemon host — generate a connector token (must include "connector" scope)
curl -s -X POST http://localhost:3847/auth/token \
  -H 'Content-Type: application/json' \
  -d '{"password": "your-admin-password", "scopes": ["chat", "read", "connector"]}' \
  | jq -r .token

# On the remote machine — run the connector
npx octopal-connector \
  --daemon-url ws://daemon-host:3847/ws \
  --token "<token>"
```

> **Note:** The token **must** include the `connector` scope. Tokens created without specifying scopes default to `["chat", "read"]` and will be rejected with "Missing connector scope" when the connector tries to register.

Or using environment variables:

```bash
export OCTOPAL_DAEMON_URL="ws://daemon-host:3847/ws"
export OCTOPAL_TOKEN="<token>"
export OCTOPAL_CONNECTOR_NAME="work-laptop"   # optional, defaults to hostname
octopal-connector
```

### Network Resilience

The connector handles intermittent connectivity gracefully:

- **Initial connection**: If the daemon is unreachable at startup, the connector retries with exponential backoff (1s → 2s → … → 30s cap) until the daemon comes online. Authentication errors exit immediately.
- **Reconnection**: If the connection drops (network change, daemon restart, laptop sleep/wake), the connector auto-reconnects with exponential backoff and ±25% jitter.
- **Connection timeout**: Each connection attempt times out after 15s (configurable via `connectTimeoutMs`) to avoid hanging on unreachable hosts.
- **Graceful shutdown**: SIGINT/SIGTERM cleanly disconnects and stops reconnection.

### Programmatic Usage

```typescript
import { OctopalRemoteConnector, shellHandler } from "@octopal/connector";

const connector = new OctopalRemoteConnector({
  daemonUrl: "ws://daemon-host:3847/ws",
  token: "bearer-token-with-connector-scope",
  name: "work-laptop",
  capabilities: ["shell"],
  metadata: {
    os: process.platform,
    hostname: os.hostname(),
  },
});

connector.onRequest("shell", shellHandler());
await connector.connect();
```

### Agent Interaction

Once connected, the agent can use the [`remote_execute` tool](Agent-Tools):

```
> List my connected devices
- work-laptop: shell (os: darwin, hostname: ryans-mbp)

> Run "df -h" on work-laptop
Filesystem      Size  Used Avail Use% Mounted on
/dev/disk1s1    500G  200G  300G  40% /
...
```

### Running as a macOS LaunchAgent

To keep the connector running automatically (surviving reboots, sleep/wake, etc.), install it as a macOS LaunchAgent.

#### 1. Install the connector

```bash
# Clone the repo and build (or install globally)
npm install -g @octopal/connector
```

#### 2. Create a LaunchAgent plist

```bash
cat > ~/Library/LaunchAgents/com.octopal.connector.plist << 'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>com.octopal.connector</string>

  <key>ProgramArguments</key>
  <array>
    <string>/usr/local/bin/node</string>
    <string>/usr/local/lib/node_modules/@octopal/connector/dist/cli.js</string>
  </array>

  <key>EnvironmentVariables</key>
  <dict>
    <key>OCTOPAL_DAEMON_URL</key>
    <string>ws://YOUR_DAEMON_HOST:3847/ws</string>
    <key>OCTOPAL_TOKEN</key>
    <string>YOUR_CONNECTOR_TOKEN</string>
    <key>OCTOPAL_CONNECTOR_NAME</key>
    <string>work-laptop</string>
  </dict>

  <!-- Start on login, restart on failure -->
  <key>RunAtLoad</key>
  <true/>
  <key>KeepAlive</key>
  <true/>

  <!-- Throttle restarts to every 10 seconds -->
  <key>ThrottleInterval</key>
  <integer>10</integer>

  <!-- Logs -->
  <key>StandardOutPath</key>
  <string>/tmp/octopal-connector.log</string>
  <key>StandardErrorPath</key>
  <string>/tmp/octopal-connector.log</string>
</dict>
</plist>
EOF
```

> **Note:** Adjust the `node` and `cli.js` paths to match your installation. Use `which node` and `npm root -g` to find them. If using `fnm` or `nvm`, use the full resolved path (e.g. `~/.local/share/fnm/node-versions/v24.0.0/installation/bin/node`).

#### 3. Load and start

```bash
launchctl load ~/Library/LaunchAgents/com.octopal.connector.plist
```

#### 4. Manage the service

```bash
# Check status
launchctl list | grep octopal

# View logs
tail -f /tmp/octopal-connector.log

# Stop
launchctl unload ~/Library/LaunchAgents/com.octopal.connector.plist

# Restart (unload + load)
launchctl unload ~/Library/LaunchAgents/com.octopal.connector.plist
launchctl load ~/Library/LaunchAgents/com.octopal.connector.plist
```

#### What happens when…

| Scenario | Behavior |
|----------|----------|
| Laptop sleeps/wakes | Connector reconnects automatically with backoff |
| Daemon restarts | Connector detects disconnect, reconnects |
| Daemon is offline at boot | Connector retries indefinitely until daemon is reachable |
| Network changes (WiFi) | TCP connection drops, connector reconnects |
| Token expires/invalid | Connector logs auth error and exits (launchd restarts it) |

### Running as a Linux systemd User Service

To keep the connector running automatically on a Linux desktop (surviving reboots, sleep/wake, etc.), install it as a systemd user service.

#### 1. Install the connector

```bash
npm install -g @octopal/connector
```

#### 2. Create the systemd unit file

```bash
mkdir -p ~/.config/systemd/user

cat > ~/.config/systemd/user/octopal-connector.service << 'EOF'
[Unit]
Description=Octopal Remote Connector
After=network-online.target
Wants=network-online.target

[Service]
ExecStart=/usr/bin/node /usr/lib/node_modules/@octopal/connector/dist/cli.js
Restart=on-failure
RestartSec=10

Environment=OCTOPAL_DAEMON_URL=ws://YOUR_DAEMON_HOST:3847/ws
Environment=OCTOPAL_TOKEN=YOUR_CONNECTOR_TOKEN
Environment=OCTOPAL_CONNECTOR_NAME=linux-desktop

[Install]
WantedBy=default.target
EOF
```

> **Note:** Adjust the `node` and `cli.js` paths to match your installation. Use `which node` and `npm root -g` to find them. If using `fnm` or `nvm`, use the full resolved path (e.g., `~/.local/share/fnm/node-versions/v24.0.0/installation/bin/node`).

#### 3. Enable and start

```bash
# Reload units after creating the file
systemctl --user daemon-reload

# Enable (start on login) and start now
systemctl --user enable --now octopal-connector
```

#### 4. Manage the service

```bash
# Check status
systemctl --user status octopal-connector

# View logs (live)
journalctl --user -u octopal-connector -f

# Stop
systemctl --user stop octopal-connector

# Restart
systemctl --user restart octopal-connector

# Disable (don't start on login)
systemctl --user disable octopal-connector
```

#### 5. Survive reboots without being logged in (optional)

By default, systemd user services only run while you have an active login session. To keep the connector running even when you're not logged in (e.g., headless server):

```bash
sudo loginctl enable-linger $USER
```

#### What happens when…

| Scenario | Behavior |
|----------|----------|
| Machine sleeps/wakes | Connector reconnects automatically with backoff |
| Daemon restarts | Connector detects disconnect, reconnects |
| Daemon is offline at boot | Connector retries indefinitely until daemon is reachable |
| Network changes (WiFi) | TCP connection drops, connector reconnects |
| Token expires/invalid | Connector logs auth error and exits (systemd restarts it) |

## Building a Custom Connector

### In-Process Connector

Implement the `OctopalConnector` interface from `@octopal/core`:

```typescript
import { OctopalConnector } from "@octopal/core";

class MyConnector implements OctopalConnector {
  async start(): Promise<void> {
    // Initialize your channel (e.g., connect to a service)
  }

  async stop(): Promise<void> {
    // Clean up
  }
}
```

In-process connectors are wired in `server.ts` and use the `SessionStore` directly to create/manage sessions.

### Remote Connector

For a remote connector, extend `OctopalRemoteConnector` or create a WebSocket client that:

1. Connects to `ws://<daemon>/ws?token=<token>`
2. Sends `connector.register` with name, capabilities, and metadata
3. Listens for `connector.request` messages
4. Responds with `connector.response`

### Connector Protocol

See [[Daemon and API]] for the full WebSocket protocol, specifically the `connector.*` message types.

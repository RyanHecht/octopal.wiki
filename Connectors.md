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
4. Configure in `config.toml`:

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

## Remote Connector

The remote connector (`@octopal/connector`) lets you connect external machines to the daemon.

### How It Works

1. The connector process starts on a remote machine
2. It connects to the daemon via WebSocket
3. It registers its capabilities (e.g., `shell`, `screenshot`)
4. The agent can then use `remote_execute` to run commands on that machine

### Usage

```typescript
import { OctopalRemoteConnector } from "@octopal/connector";

const connector = new OctopalRemoteConnector({
  serverUrl: "ws://daemon-host:3847/ws",
  token: "bearer-token-with-connector-scope",
  name: "work-laptop",
  capabilities: ["shell"],
  metadata: {
    os: process.platform,
    hostname: os.hostname(),
  },
});

await connector.start();
```

The connector includes a built-in shell handler that executes commands and returns `{ stdout, stderr, exitCode }`.

### Agent Interaction

Once connected, the agent can:

```
> List my connected devices
- work-laptop: shell (os: linux, hostname: dev-machine)

> Run "df -h" on work-laptop
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1       100G   45G   55G  45% /
...
```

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

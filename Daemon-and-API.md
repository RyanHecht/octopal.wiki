# Daemon and API

Octopal can run as a background daemon with HTTP and WebSocket APIs for multi-client access.

## Starting the Daemon

```bash
# First time: set the admin password
octopal serve --set-password

# Start with defaults (port 3847, localhost)
octopal serve

# Custom port and host
octopal serve --port 8080 --host 0.0.0.0
```

The daemon:
- Initializes a single [`OctopalAgent`](Architecture) instance
- Starts the [scheduler](Scheduler) for recurring tasks
- Launches the [Discord connector](Connectors) if configured
- Listens for HTTP and WebSocket connections

## Authentication

### Getting a Token

All API endpoints (except `/health`) require a bearer token. Tokens are minted via the password:

```bash
curl -X POST http://localhost:3847/auth/token \
  -H 'Content-Type: application/json' \
  -d '{"password": "your-password", "scopes": ["chat", "read"]}'
```

Response:
```json
{
  "token": "eyJhbGc...",
  "scopes": ["chat", "read"]
}
```

### Auth Scopes

| Scope | Grants |
|-------|--------|
| `read` | Read vault structure, notes, and search |
| `chat` | Send messages to the agent |
| `connector` | Register as a connector |
| `admin` | Manage tokens, full access |

### Token Management

```bash
# List all issued tokens
curl http://localhost:3847/auth/tokens \
  -H 'Authorization: Bearer <admin-token>'

# Revoke a token
curl -X DELETE http://localhost:3847/auth/token/<token-id> \
  -H 'Authorization: Bearer <admin-token>'
```

## REST API

### `GET /health`

Health check (no auth required).

```json
{
  "status": "ok",
  "uptime": 3600.5,
  "sessions": 2
}
```

### `POST /auth/token`

Mint a new bearer token.

**Body:** `{ "password": "...", "scopes": ["chat", "read"] }`

**Required scope:** None (password auth)

### `GET /auth/tokens`

List all issued tokens.

**Required scope:** `admin`

### `DELETE /auth/token/:id`

Revoke a specific token.

**Required scope:** `admin`

### `POST /chat`

One-shot chat — send a message and get a complete response.

**Body:** `{ "message": "What projects am I working on?", "sessionId": "optional-id" }`

**Required scope:** `chat`

### `GET /vault/structure`

Get the full PARA vault structure as a tree.

**Required scope:** `read`

### `GET /vault/note/*`

Read a specific note by path.

**Example:** `GET /vault/note/Projects/website/index.md`

**Required scope:** `read`

### `POST /vault/search`

Full-text search across the vault.

**Body:** `{ "query": "search term" }`

**Required scope:** `read`

## WebSocket Protocol

Connect to `ws://localhost:3847/ws?token=<bearer-token>` for real-time streaming.

### Authentication

Authenticate via query parameter or first message:

```javascript
// Option 1: Query parameter
const ws = new WebSocket('ws://localhost:3847/ws?token=eyJhbGc...');

// Option 2: First message
ws.send(JSON.stringify({ type: 'auth', token: 'eyJhbGc...' }));
```

### Client → Daemon Messages

#### `chat.send`

Send a chat message. The daemon responds with streaming deltas.

```json
{
  "type": "chat.send",
  "text": "What projects am I working on?",
  "sessionId": "optional-session-id"
}
```

#### `connector.register`

Register as a remote connector.

```json
{
  "type": "connector.register",
  "name": "work-laptop",
  "channelTypes": ["shell"],
  "capabilities": ["shell", "screenshot"],
  "metadata": { "os": "linux", "hostname": "dev-machine" }
}
```

#### `connector.message`

Forward a channel message to the agent.

```json
{
  "type": "connector.message",
  "channelId": "channel-123",
  "authorId": "user-456",
  "authorName": "Alice",
  "text": "What's on my agenda today?"
}
```

#### `connector.response`

Reply to a daemon request (e.g., shell execution result).

```json
{
  "type": "connector.response",
  "requestId": "req-abc",
  "result": { "stdout": "...", "exitCode": 0 }
}
```

#### `ping`

Heartbeat.

```json
{ "type": "ping" }
```

#### `vault.files_changed`

Notify the daemon that vault files were edited (e.g., by the user in code-server). The daemon will commit and push the changes.

```json
{
  "type": "vault.files_changed",
  "paths": ["Projects/website/index.md", "Areas/health/log.md"]
}
```

### Daemon → Client Messages

#### `chat.delta`

Streaming content chunk.

```json
{
  "type": "chat.delta",
  "sessionId": "sess-123",
  "content": "Here are your "
}
```

#### `chat.tool_call`

Tool invocation notification.

```json
{
  "type": "chat.tool_call",
  "sessionId": "sess-123",
  "tool": "read_vault_structure",
  "args": {}
}
```

#### `chat.complete`

Full response text when streaming finishes.

```json
{
  "type": "chat.complete",
  "sessionId": "sess-123",
  "text": "Here are your current projects: ..."
}
```

#### `chat.error`

Error during processing.

```json
{
  "type": "chat.error",
  "sessionId": "sess-123",
  "error": "Session expired"
}
```

#### `connector.ack`

Confirms connector registration.

```json
{ "type": "connector.ack", "name": "work-laptop" }
```

#### `connector.request`

Requests an action from a connector (e.g., execute a shell command).

```json
{
  "type": "connector.request",
  "requestId": "req-abc",
  "capability": "shell",
  "action": "execute",
  "params": { "command": "ls -la" }
}
```

#### `connector.reply`

Agent reply routed back to a connector channel.

```json
{
  "type": "connector.reply",
  "channelId": "channel-123",
  "text": "Here's what's on your agenda..."
}
```

#### `pong`

Heartbeat response.

```json
{ "type": "pong" }
```

#### `vault.committed`

Confirms that user-edited vault files have been committed and pushed.

```json
{
  "type": "vault.committed",
  "paths": ["Projects/website/index.md"]
}
```

#### `vault.error`

An error occurred while committing vault changes.

```json
{
  "type": "vault.error",
  "error": "Merge conflict in Projects/website/index.md"
}
```

## Session Management

The daemon maintains persistent sessions via the `SessionStore`:

- Each client connection gets a session (identified by `sessionId`)
- Sessions persist across reconnections (the agent remembers context)
- Discord sessions use the format `discord-dm-{userId}` or `discord-th-{threadId}`
- Sessions can be destroyed when a client disconnects or via admin actions

### Session IDs

| Format | Source |
|--------|--------|
| Auto-generated | CLI WebSocket connections |
| `discord-dm-{userId}` | Discord DMs |
| `discord-th-{threadId}` | Discord threads |
| `vscode-{timestamp}` | VS Code extension (code-server) |
| Custom | Provided by client in `chat.send` |

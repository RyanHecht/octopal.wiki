# Docker Deployment

Octopal can be deployed with Docker Compose for production use. This bundles the daemon with code-server (VS Code in the browser) as a web-based vault viewer and chat interface.

## Quick Start

```bash
# Copy the environment template
cp .env.example .env

# Edit .env with your settings
# At minimum, set: VAULT_REMOTE, OCTOPAL_PASSWORD, CODE_SERVER_PASSWORD
vim .env

# Start all services
docker compose up -d

# View logs
docker compose logs -f
```

Once running:
- **Vault viewer:** http://localhost:8443 (code-server with your vault)
- **Daemon API:** http://localhost:3847 ([REST + WebSocket](Daemon-and-API))

## Services

### `octopal` — Daemon

The central agent daemon. Builds from the project `Dockerfile`.

- Exposes port 3847 (HTTP + WebSocket)
- Manages the vault (git clone, commit, push)
- Runs the [scheduler](Scheduler) and [Discord connector](Connectors)

### `token-init` — Service Token Provisioner

An init container that runs once after the daemon is healthy. It mints a bearer token for the code-server extension and writes it to a shared volume.

### `code-server` — Web Vault Viewer

VS Code running in the browser via [code-server](https://github.com/coder/code-server). Builds from `Dockerfile.code-server`.

- Opens the vault as a workspace
- Pre-installs Foam, Markdown All in One, and Markdown Preview GitHub Styles
- Mounts the Octopal VS Code extension for Agent HQ chat
- PWA installable as "Octopal"

## Configuration

All configuration is via environment variables in `.env` (see [Configuration](Configuration) for the full reference):

```bash
# Required
VAULT_REMOTE=https://github.com/youruser/octopal-vault.git
OCTOPAL_PASSWORD=changeme
CODE_SERVER_PASSWORD=changeme

# Web viewer URL — how users reach code-server
VAULT_BASE_URL=http://localhost:8443

# Optional: custom ports
OCTOPAL_PORT=3847
CODE_SERVER_PORT=8443

# Optional: Discord connector
DISCORD_BOT_TOKEN=
DISCORD_ALLOWED_USERS=user1,user2
DISCORD_CHANNELS=channel1,channel2
```

## Production with TLS (Traefik)

For HTTPS with auto-managed certificates:

```bash
docker compose -f docker-compose.yml -f docker-compose.traefik.yml up -d
```

Additional `.env` variables for Traefik:

```bash
DOMAIN=yourdomain.com
ACME_EMAIL=you@example.com
VAULT_BASE_URL=https://vault.yourdomain.com
```

This sets up:
- `vault.yourdomain.com` → code-server (vault viewer)
- `api.yourdomain.com` → daemon API

Traefik automatically obtains and renews Let's Encrypt certificates.

## Authentication

There are two auth layers:

1. **code-server password** (`CODE_SERVER_PASSWORD`): Protects who can open the web IDE in their browser
2. **Daemon token** (auto-provisioned): The VS Code extension authenticates with the daemon automatically via a token written to a shared volume by the `token-init` service

Users never need to manually sign in to the agent — it's handled by Docker's service orchestration.

## Vault Sync

The daemon is the single git owner — only `VaultManager` does git operations:

- **User edits in code-server** → VS Code extension detects file saves → sends `vault.files_changed` to daemon → daemon commits and pushes
- **Agent edits** → `VaultManager` writes files, commits, pushes → code-server's file watcher refreshes the editor

This avoids merge conflicts from concurrent git actors.

## VS Code Extension

The Octopal VS Code extension appears in the Agents panel (Agent HQ) and provides:

- Chat with the agent directly in VS Code
- Auto-connection to the daemon (reads token from shared volume)
- Vault sync (file save → daemon commit)
- Status bar showing connection state

The extension uses the `chatSessionsProvider` proposed API, enabled via `--enable-proposed-api` in the code-server entrypoint.

## Extension Development

To develop the extension with hot reload:

```bash
# Build the extension
cd extensions/octopal-vscode
npm install
npm run watch

# The extension is mounted from the host into code-server
# Changes are picked up on reload (Ctrl+Shift+P → Developer: Reload Window)
```

## Volumes

| Volume | Purpose |
|--------|---------|
| `vault` | Shared vault filesystem (daemon + code-server) |
| `octopal-config` | Daemon config (`~/.octopal/`) |
| `cs-data` | code-server user data |
| `shared` | Ephemeral token exchange between services |

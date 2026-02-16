# CLI Reference

Octopal provides a command-line interface for all interactions.

```
octopal — personal AI assistant with persistent knowledge vault
```

## Commands

### `octopal init`

Create a default [`config.toml`](Configuration) to `~/.octopal/`.

```bash
octopal init           # Create config (errors if exists)
octopal init --force   # Overwrite existing config
```

### `octopal setup`

Interactive first-time onboarding wizard. Asks for your vault repo, clones it, and walks you through an AI-assisted interview to populate your vault.

```bash
octopal setup
```

### `octopal chat <text>`

Chat with Octopal. Automatically connects to the daemon if it's running; otherwise runs in standalone mode.

```bash
octopal chat "What projects am I working on?"
octopal chat "Create a new project called Website Redesign"
octopal chat "What tasks are due this week?"
```

**Dual-mode behavior:**
- If the daemon (`octopal serve`) is running and a token secret is configured, the CLI connects via WebSocket for streaming responses
- Otherwise, it starts a one-shot standalone agent session

### `octopal ingest <text>`

Ingest raw text — notes, brain dumps, meeting transcripts — into the vault.

```bash
# Direct text
octopal ingest "Met with Alice about the website redesign. New colors by Friday."

# From stdin
cat meeting-notes.txt | octopal ingest -
echo "Quick thought about the API" | octopal ingest -
```

The agent processes the input through the full [[PARA Method]] ingestion pipeline:
1. Calls `analyze_input` to match against the knowledge base
2. Creates/updates notes in the appropriate location
3. Extracts tasks in Obsidian Tasks format
4. Saves new knowledge entries
5. Commits and pushes changes

### `octopal skills list`

List all available skills and their sources.

```bash
octopal skills list
```

Output shows skills from all three tiers (see [Skills System](Skills-System)):
- **Bundled** — shipped with Octopal (e.g., `para`, `github`)
- **Vault** — in your vault's `Meta/skills/` directory
- **Local** — in `~/.octopal/skills/`

### `octopal skills create <name>`

Create a new skill in `~/.octopal/skills/<name>/SKILL.md`.

```bash
octopal skills create my-custom-skill
# Creates ~/.octopal/skills/my-custom-skill/SKILL.md with a template
```

### `octopal serve [options]`

Start the daemon — a Fastify HTTP + WebSocket server for multi-client access.

```bash
# First time: set the admin password
octopal serve --set-password

# Start with defaults (port 3847, host 127.0.0.1)
octopal serve

# Custom port and host
octopal serve --port 8080 --host 0.0.0.0
```

**Options:**
| Flag | Description |
|------|-------------|
| `--port <n>` | Port to listen on (default: 3847) |
| `--host <h>` | Host to bind to (default: 127.0.0.1) |
| `--set-password` | Prompt for and set admin password before starting |

See [[Daemon and API]] for full API documentation.

### `octopal --help`

Display the help text.

## Environment Variables

| Variable | Description |
|----------|-------------|
| `OCTOPAL_HOME` | Override config/data directory (default: `~/.octopal`) |
| `OCTOPAL_VAULT_PATH` | Override local vault path |
| `OCTOPAL_VAULT_REMOTE` | Override git remote URL |
| `OCTOPAL_SERVER_PORT` | Override server port (default: 3847) |
| `OCTOPAL_DISCORD_BOT_TOKEN` | Discord bot token (overrides config) |
| `OCTOPAL_DISCORD_ALLOWED_USERS` | Comma-separated Discord user IDs |
| `OCTOPAL_DISCORD_CHANNELS` | Comma-separated Discord channel IDs |

See [[Configuration]] for the full config file reference.

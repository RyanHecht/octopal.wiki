# 🐙 Octopal

**A personal AI assistant with a persistent knowledge vault.**

Give Octopal your notes, brain dumps, or voice transcripts — it files them into your [Obsidian](https://obsidian.md)-compatible vault, creates actionable tasks, and builds a searchable knowledge base. Powered by the [GitHub Copilot SDK](https://github.com/github/copilot-sdk).

---

## What is Octopal?

Octopal is a TypeScript-based AI agent that manages a personal knowledge vault using the [PARA method](https://fortelabs.com/blog/para/). It can:

- **Ingest** raw notes, meeting transcripts, and brain dumps into organized vault notes
- **Create tasks** in [Obsidian Tasks](https://github.com/obsidian-tasks-group/obsidian-tasks) emoji format
- **Build a knowledge base** of people, organizations, and terms — with automatic recognition across interactions
- **Run as a daemon** with HTTP/WebSocket API for multi-client access
- **Connect channels** like Discord for conversational access
- **Execute remotely** on connected devices via the connector system
- **Schedule recurring tasks** like daily digests or periodic vault syncs

## Quick Links

| Topic | Description |
|-------|-------------|
| [[Getting Started]] | Install, configure, and run Octopal for the first time |
| [[CLI Reference]] | All CLI commands with options and examples |
| [[PARA Method]] | How the vault is organized and how ingestion works |
| [[Architecture]] | System design — packages, data flow, key classes |
| [[Configuration]] | `config.toml` options and environment variables |
| [[Agent Tools]] | The 18 tools available to the AI agent |
| [[Skills System]] | Extending Octopal with custom skills |
| [[Daemon and API]] | REST endpoints and WebSocket protocol |
| [[Connectors]] | Discord bot, remote connectors, building your own |
| [[Knowledge Base]] | People, terms, organizations — automatic enrichment |
| [[Scheduler]] | Recurring and one-off scheduled tasks |
| [[Contributing]] | Development setup, building, and extending Octopal |

## Project Status

| Phase | Status |
|-------|--------|
| Core agent + vault + CLI | ✅ Complete |
| Skills system + extensibility | ✅ Complete |
| Daemon architecture (server, WebSocket, sessions) | ✅ Complete |
| Discord connector | 🚧 In progress |
| Desktop connectors (screenshots, audio, proactive) | 📋 Planned |

## License

MIT

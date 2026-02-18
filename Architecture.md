# Architecture

Octopal is a TypeScript monorepo with a central-daemon architecture. This page covers the high-level system design.

## Package Overview

```
octopal/
├── packages/
│   ├── core/                 # @octopal/core — shared library (brain)
│   ├── cli/                  # @octopal/cli — command-line entry point
│   ├── server/               # @octopal/server — Fastify daemon (HTTP + WS)
│   ├── connector/            # @octopal/connector — remote connector runtime
│   ├── connector-discord/    # @octopal/connector-discord — Discord bot
│   └── voice/                # @octopal/voice — voice call pipeline (STT/TTS/VAD)
├── skills/                   # Bundled skills (para, github, octopal)
├── extensions/
│   └── octopal-vscode/       # VS Code extension for Agent HQ chat
├── vault-template/           # Starter vault for new users
└── vendor/                   # Vendored @github/copilot-sdk tarball
```

### @octopal/core

The shared library containing all domain logic. Every other package depends on it.

| Module | Class/Function | Purpose |
|--------|---------------|---------|
| `agent.ts` | `OctopalAgent` | Manages Copilot SDK client, sessions, tools, hooks, and skill loading |
| `vault.ts` | `VaultManager` | Git operations (clone, pull, push) and file I/O with a write lock |
| `para.ts` | `ParaManager` | [PARA](PARA-Method) directory structure management |
| `tasks.ts` | `TaskManager` | Obsidian Tasks emoji format parser and formatter |
| `tools.ts` | `buildVaultTools()` | Defines all [agent tools](Agent-Tools) via SDK's `defineTool()` |
| `hooks.ts` | `buildSessionHooks()` | SDK lifecycle hooks for [knowledge](Knowledge-Base) retrieval and ingestion |
| `qmd.ts` | `QmdSearch` | Wraps [QMD](https://github.com/tobi/qmd) CLI for BM25/vector/hybrid search |
| `prompts.ts` | `SYSTEM_PROMPT`, `VOICE_PROMPT_ADDENDUM` | Core agent identity prompt, voice mode instructions |
| `config.ts` | `loadConfig()` | [TOML config](Configuration) loading with env var overrides |
| `auth.ts` | `hashPassword()`, `mintToken()` | scrypt password hashing, HS256 JWT |
| `preprocessor.ts` | `runPreprocessor()` | 2-phase input analysis (deterministic + semantic) |
| `knowledge.ts` | `buildAliasLookup()` | Scans `Resources/Knowledge/` for deterministic matching (cached with 30s TTL) |
| `diary.ts` | `writeDiaryEntry()` | Session-end diary summaries and agent observations via Haiku |
| `scheduler.ts` | `Scheduler` | Loads TOML [schedules](Scheduler), cron ticking, task execution |
| `schedule-types.ts` | `toCron()` | Cron parser (5-field, no external deps) |
| `session-logger.ts` | `SessionLogger` | Session transcripts with 🧠 knowledge audit tagging |
| `connector.ts` | `OctopalConnector` | Interface for [channel integrations](Connectors) |

### @octopal/cli

The user-facing CLI. Routes commands to handlers and supports dual-mode operation (daemon or standalone).

| Module | Purpose |
|--------|---------|
| `index.ts` | [CLI](CLI-Reference) entry point — parses args, routes to `chat`, `ingest`, `setup`, `serve`, `skills` |
| `setup.ts` | Interactive onboarding wizard (uses SDK's `onUserInputRequest`) |
| `skills.ts` | `skills list` and `skills create` commands |
| `client.ts` | `DaemonClient` — WebSocket client for connecting to the daemon |

### @octopal/server

The central daemon. Owns the single `OctopalAgent` instance.

| Module | Purpose |
|--------|---------|
| `server.ts` | Fastify app, agent init, scheduler/connector wiring |
| `ws.ts` | WebSocket handler (auth, chat streaming, connector routing) |
| `sessions.ts` | `SessionStore` — maps session IDs to persistent SDK sessions |
| `connector-registry.ts` | `ConnectorRegistry` — tracks connected devices |
| `protocol.ts` | WebSocket message type definitions |
| `routes/auth.ts` | Token minting and management endpoints |
| `routes/chat.ts` | One-shot HTTP chat endpoint |
| `routes/vault.ts` | Vault structure, note reading, search endpoints |

### @octopal/connector

Runtime for remote connectors (devices that connect to the daemon over WebSocket).

### @octopal/connector-discord

In-process Discord bot connector. Uses `SessionStore` directly (not WebSocket).

### @octopal/voice

Platform-agnostic voice call pipeline. Provides pluggable STT/TTS provider interfaces, voice activity detection (VAD), and the `VoicePipeline` state machine that orchestrates audio-in → transcription → agent → speech synthesis → audio-out.

| Module | Class/Function | Purpose |
|--------|---------------|---------|
| `types.ts` | Interfaces | `STTProvider`, `TTSProvider`, `AudioFormat`, `VADOptions`, `VoicePipelineState` |
| `pipeline.ts` | `VoicePipeline` | State machine (idle → listening → processing → speaking) with concurrency guard |
| `vad.ts` | `VADDetector` | Energy-based voice activity detection for turn-taking |
| `transcript.ts` | `TranscriptAccumulator` | Timestamped conversation log, formats to markdown for vault |
| `provider-registry.ts` | `ProviderRegistry` | Config-driven STT/TTS provider lookup |
| `providers/openai-stt.ts` | `OpenAISTTProvider` | OpenAI Whisper STT (PCM → WAV → API) |
| `providers/openai-tts.ts` | `OpenAITTSProvider` | OpenAI TTS (text → PCM with resampling) |

## Data Flow

### Standalone Mode

```
User → CLI (chat/ingest) → OctopalAgent → Copilot SDK → LLM
                                  ↕
                            VaultManager → Git repo
```

### Daemon Mode

```
CLI ──────────────┐
Discord bot ──────┼── WebSocket ──→ Server ──→ OctopalAgent ──→ Copilot SDK
Remote connector ─┤                   ↕              ↕
VS Code extension ┘           SessionStore    VaultManager → Git repo
                                    ↕
                              ConnectorRegistry
```

### Docker Deployment

For production use, Octopal can be deployed with Docker Compose. This adds a web-based vault viewer (code-server) alongside the daemon.

```
docker compose up
├── octopal (daemon container)
│   ├── Fastify HTTP + WebSocket (port 3847)
│   └── Volume: vault (shared), config
├── code-server (vault viewer container)
│   ├── VS Code in browser (port 8443)
│   ├── Vault as workspace (shared volume)
│   ├── Octopal VS Code extension (Agent HQ chat)
│   └── --enable-proposed-api octopal.octopal-vscode
└── traefik (optional reverse proxy)
    ├── Auto-TLS via Let's Encrypt
    └── Routes: vault.domain → code-server, api.domain → daemon
```

See [Docker Deployment](Docker-Deployment) for setup instructions.

### Ingestion Pipeline

```
Raw input
    ↓
analyze_input (preprocessor)
    ├── Deterministic: cached alias lookup with normalization
    ├── Semantic: Haiku model with entry roster + project/area context
    ├── Stoplist filter on new entities
    └── QMD search: full content for knowledge matches, snippets for notes
    ↓
Agent processes results:
    ├── Create/update notes in PARA location
    ├── Extract tasks (Obsidian Tasks format)
    ├── Save new knowledge entries (with duplicate detection)
    ├── Queue uncertain associations for triage
    └── Commit and push
```

## Key Design Decisions

### Personalization System

Three files in `Meta/` form the agent's evolving understanding of its user, all injected into the system prompt at session start:

| File | Author | Purpose | Cap |
|------|--------|---------|-----|
| `Meta/identity.md` | User | Explicit profile: name, work context, cognitive style, communication preferences | — |
| `Meta/feedback.md` | Agent (via `save_feedback` tool) | Behavioral corrections: "don't do X", "next time please Y" | ~2KB |
| `Meta/observations.md` | Agent (via session-end reflection) | Meta-analysis of user patterns, communication style | ~2KB |

### Agent Diary

The agent writes a structured diary entry at the end of each session to `Meta/diary/YYYY-MM.md`. Entries summarize actions, outcomes, things learned, and open threads. Recent diary entries (~4KB cap, newest first) are injected at session start for cross-session continuity. Generated via Haiku at `onSessionEnd`.

### Single Agent Instance

The daemon owns one `OctopalAgent` with one `CopilotClient`. Multiple sessions (CLI, Discord, connectors) share this client through the `SessionStore`.

### Write Lock on Vault

`VaultManager.commitAndPush()` uses a Promise-based mutex to prevent concurrent git operations from different sessions. No external job queue is needed.

### Three-Tier Skill Resolution

[Skills](Skills-System) are loaded from three directories (in order):
1. `skills/` (bundled with Octopal)
2. `<vault>/Meta/skills/` (synced via git)
3. `~/.octopal/skills/` (local user installs)

### ESM Modules

The entire project uses ES Modules (`"type": "module"`). Import paths must end in `.js` even for TypeScript source files.

### Zod v4 for Tool Schemas

All tool parameter schemas use [Zod v4](https://zod.dev/) for runtime validation and type inference.

## Build System

```bash
npm run build       # tsc --build (builds core first, then cli/server)
npm run typecheck   # Type-check without emitting
npm run clean       # Remove dist/ and .tsbuildinfo files
```

The build uses TypeScript project references:
- `tsconfig.json` (root) references all packages
- Each package's `tsconfig.json` references its dependencies (e.g., cli references core)
- `tsc --build` resolves the dependency graph automatically

## Dependencies

| Dependency | Purpose |
|------------|---------|
| `@github/copilot-sdk` | AI agent framework (vendored tarball) |
| `zod` | Tool parameter validation (v4) |
| `smol-toml` | TOML config parsing |
| `fastify` | HTTP server (daemon) |
| `@fastify/websocket` | WebSocket support |
| `discord.js` | Discord bot client |
| `@discordjs/voice` | Discord voice channel connections |
| `openai` | STT (Whisper) and TTS providers |

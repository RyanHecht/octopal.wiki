# Getting Started

## Prerequisites

- **Node.js 24+** — Install via [fnm](https://github.com/Schniz/fnm): `fnm install 24`
- **GitHub CLI (`gh`)** — [Install](https://cli.github.com/), then `gh auth login`
- **GitHub Copilot** access — Authenticated via the `gh` CLI
- **QMD** _(optional)_ — Semantic vault search. Install [Bun](https://bun.sh), then: `bun install -g https://github.com/tobi/qmd`. See [Memory System](Memory-System) for details.

## Installation

```bash
# Clone the repository
git clone https://github.com/RyanHecht/octopal.git
cd octopal

# Install dependencies
npm install

# Build all packages
npm run build
```

## First-Time Setup

Run the interactive setup wizard:

```bash
node packages/cli/dist/index.js setup
```

The setup wizard will:
1. Ask for your vault's GitHub repo URL (e.g. `https://github.com/youruser/my-vault.git`)
2. Clone the vault to `~/.octopal/vault/`
3. Walk you through an interactive onboarding interview
4. Pre-populate your vault with projects, areas, and tasks based on your answers

Alternatively, initialize a minimal config manually:

```bash
node packages/cli/dist/index.js init
# Then edit ~/.octopal/config.toml with your vault URL
```

## Your First Interaction

### Chat

```bash
node packages/cli/dist/index.js chat "What projects am I working on?"
```

### Ingest a Note

```bash
node packages/cli/dist/index.js ingest "Met with Alice about the website redesign. New color palette by Friday."
```

The agent will:
1. Analyze your input against the existing [knowledge base](Knowledge-Base)
2. Create or update notes in the appropriate PARA category
3. Extract action items and create Obsidian Tasks
4. Save new people/organizations/terms as knowledge entries
5. Commit and push changes to git

### Pipe in Longer Content

```bash
cat meeting-notes.txt | node packages/cli/dist/index.js ingest -
```

## Next Steps

- [[CLI Reference]] — All available commands
- [[Configuration]] — Customize your setup
- [[PARA Method]] — Understand the vault organization
- [[Daemon and API]] — Run Octopal as a background server

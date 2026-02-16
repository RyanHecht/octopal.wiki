# Contributing

Guide for developing and extending Octopal.

## Development Setup

### Prerequisites

- **Node.js 24+** — Install via [fnm](https://github.com/Schniz/fnm): `fnm install 24`
- **GitHub CLI (`gh`)** — `gh auth login` for Copilot SDK access

### Clone and Build

```bash
git clone https://github.com/RyanHecht/octopal.git
cd octopal
npm install
npm run build
```

### Build Commands

| Command | Description |
|---------|-------------|
| `npm run build` | Build all packages (`tsc --build`) |
| `npm run typecheck` | Type-check without emitting output |
| `npm run clean` | Remove `dist/` and `.tsbuildinfo` files |

### Project Structure

See [[Architecture]] for the full package layout and module guide.

## Key Conventions

### ESM Modules

All packages use ES Modules (`"type": "module"`). Import paths **must** end in `.js`:

```typescript
// ✅ Correct
import { VaultManager } from "./vault.js";

// ❌ Wrong — will fail at runtime
import { VaultManager } from "./vault";
```

### Zod v4

Tool parameter schemas use Zod v4:

```typescript
import { z } from "zod";

z.object({
  name: z.string().describe("Entity name"),
  category: z.enum(["People", "Terms", "Organizations"]),
  aliases: z.array(z.string()).optional(),
});
```

### TypeScript Setup

New to TypeScript? Start with the [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/) and [Project References](https://www.typescriptlang.org/docs/handbook/project-references.html).

Octopal-specific details:

- **Project references** — `tsconfig.json` at the root references all packages. Each package extends `tsconfig.base.json` and declares dependencies (e.g., `cli` references `core`). `tsc --build` resolves the build order automatically.
- **ESM imports** — Import paths must end in `.js` even for `.ts` source files (see above).
- **Zod v4** — All tool parameter schemas use [Zod v4](https://zod.dev/) for runtime validation and type inference (see above).
- **Conventions** — Use `interface` for object shapes, `type` for unions. Prefer `async`/`await` over raw Promises. Use private constructor shorthand: `constructor(private config: Config) {}`.

## Adding a New Agent Tool

1. Open `packages/core/src/tools.ts`
2. Add a new `defineTool()` call inside the `buildVaultTools()` function:

```typescript
defineTool("my_tool", {
  description: "What this tool does and when to use it",
  parameters: z.object({
    param1: z.string().describe("Parameter description"),
    param2: z.number().optional().describe("Optional parameter"),
  }),
  handler: async ({ param1, param2 }: any) => {
    // Tool logic here
    // Access vault, para, tasks via closure
    return "Result string shown to the agent";
  },
}),
```

3. Rebuild: `npm run build`
4. Document the tool in the wiki's [Agent Tools](Agent-Tools) page

### Tool Guidelines

- Return strings (the agent sees the return value as text)
- Use descriptive `description` fields — the LLM uses these to decide when to call the tool
- Add `.describe()` to every Zod parameter
- Handle errors gracefully — return error messages instead of throwing

## Adding a New Skill

See [Skills System](Skills-System) for the full guide. Quick version:

```bash
# Create the skill directory
mkdir -p skills/my-skill

# Create SKILL.md with frontmatter + instructions
cat > skills/my-skill/SKILL.md << 'EOF'
---
name: my-skill
description: What this skill does
metadata:
  author: your-name
  version: "0.1"
---

# Instructions for the agent
EOF
```

## Building a New Connector

### In-Process

1. Create a new package: `packages/connector-myservice/`
2. Implement the connector using the `SessionStore` directly
3. Wire it in `packages/server/src/server.ts` (see the Discord connector as a template)

### Remote

1. Use `@octopal/connector` as a base
2. Create a connector process that connects via WebSocket
3. Register capabilities and handle requests

See [Connectors](Connectors) for details.

## Testing

Use the `@test-octopal` agent (`.github/agents/test-octopal.agent.md`) for isolated testing:

- Creates a temporary directory
- Sets `OCTOPAL_HOME` to the temp dir
- Exercises CLI features without touching `~/.octopal/`

```bash
# In Copilot CLI, invoke the test agent:
@test-octopal test the skills list command
```

## Architecture Decisions

Key design decisions and their rationale:

| Decision | Rationale |
|----------|-----------|
| Single agent instance | Simplifies session management; SDK handles concurrency |
| Write lock on vault | Prevents concurrent git conflicts without external queue |
| Three-tier skills | Bundled defaults + vault-synced + local flexibility |
| TOML config | Human-readable, supports comments (unlike JSON). See [Configuration](Configuration) |
| Vendored SDK | Ensures reproducible builds; SDK isn't on npm |
| scrypt + HS256 JWT | Zero external auth dependencies |
| Zod v4 | Runtime validation with TypeScript type inference |

## Wiki Maintenance

The wiki lives in the `wiki/` directory (cloned from the GitHub wiki repo). To update:

```bash
cd wiki
# Edit pages...
git add -A && git commit -m "Update wiki" && git push
```

There is also a `wiki-updater` skill that can analyze code changes and suggest wiki updates. See [[Skills System]] for how skills work.

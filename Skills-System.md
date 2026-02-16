# Skills System

Octopal is extensible via **skills** — directories containing a `SKILL.md` file that injects instructions into the agent's prompt at session creation.

## Three-Tier Resolution

Skills are loaded from three directories, in order:

| Tier | Location | Purpose |
|------|----------|---------|
| **Bundled** | `skills/` (in the Octopal repo) | Shipped with Octopal |
| **Vault** | `<vault>/Meta/skills/` | Synced via git, editable in Obsidian |
| **Local** | `~/.octopal/skills/` | User-installed, machine-specific |

All three directories are passed to the Copilot SDK's `skillDirectories` config, which handles loading and injection.

## Bundled Skills

Octopal ships with these skills:

### `para`
[PARA](PARA-Method) vault-organization skill. Defines:
- The PARA method categories and their purpose
- The ingestion workflow (analyze → create notes → extract tasks → save knowledge → commit)
- Knowledge link format (confirmed vs. uncertain)
- Obsidian Tasks emoji format
- Note formatting guidelines
- Knowledge entry format

### `github`
GitHub workflow conventions:
- How to link GitHub issues and PRs in notes
- Task linking with issue references

### `octopal`
Full agent instructions for plugin/external AI client contexts. Contains the complete persona and tool usage guide.

## SKILL.md Format

Each skill is a directory containing a `SKILL.md` file with YAML frontmatter:

```markdown
---
name: my-skill
description: >
  A brief description of what this skill does and when it should be used.
metadata:
  author: your-name
  version: "0.1"
---

# Skill Instructions

Write any markdown instructions here. These are injected into the agent's
system prompt at session creation.

## When to Use This Skill

Describe the situations where this skill applies.

## Rules and Guidelines

- Bullet points work well for clear instructions
- Be specific about behaviors you want
- Reference [tool](Agent-Tools) names when relevant (e.g., "use `write_note` to create...")
```

### Frontmatter Fields

| Field | Required | Description |
|-------|----------|-------------|
| `name` | ✅ | Skill identifier (kebab-case) |
| `description` | ✅ | Brief description shown in `skills list` |
| `metadata.author` | — | Skill author |
| `metadata.version` | — | Version string |

## Managing Skills

### List Skills

```bash
octopal skills list
```

Shows all skills from all three tiers with their names, descriptions, and source locations.

### Create a Skill

```bash
octopal skills create my-custom-skill
```

Creates `~/.octopal/skills/my-custom-skill/SKILL.md` with a template you can edit.

### Vault Skills

To create a skill that syncs with your vault (shared across machines):

```bash
mkdir -p <vault>/Meta/skills/my-skill
# Create SKILL.md with the format above
# Commit and push — it'll be available on all machines
```

### Disabling Skills

Skills can be disabled per-session by passing `disabledSkills` when creating a session programmatically:

```typescript
const session = await agent.createSession({
  disabledSkills: ["github"],
});
```

## Writing Effective Skills

### Tips

1. **Be specific** — Vague instructions lead to inconsistent behavior
2. **Reference tools** — Tell the agent which tools to use and when
3. **Provide examples** — Show the exact format you expect
4. **Keep it focused** — One skill per concern (don't mix unrelated instructions)
5. **Test iteratively** — Use [`octopal chat`](CLI-Reference) to verify the skill works as expected

### Example: Custom Note Format

```markdown
---
name: meeting-notes
description: >
  Custom format for meeting notes with structured sections.
metadata:
  author: your-name
  version: "0.1"
---

# Meeting Notes Format

When the user mentions a meeting or provides meeting notes:

1. Create a note at `Projects/<project>/meetings/YYYY-MM-DD-<topic>.md`
2. Use this template:

   ```markdown
   ---
   title: "Meeting: <topic>"
   date: YYYY-MM-DD
   attendees: [list]
   tags: [meeting]
   ---

   ## Attendees
   - Name 1
   - Name 2

   ## Agenda
   - Item 1
   - Item 2

   ## Notes
   ...

   ## Action Items
   - [ ] Task ➕ YYYY-MM-DD
   ```

3. Extract all action items as tasks with `create_task`
4. Save any new people mentioned using `save_knowledge`
```

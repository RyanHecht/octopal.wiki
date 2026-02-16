# Knowledge Base

Octopal maintains a structured knowledge base of people, organizations, and terms. This enables automatic recognition and linking across all interactions.

## Structure

Knowledge entries live in `Resources/Knowledge/` within the vault:

```
Resources/Knowledge/
├── People/           # People mentioned in notes
│   ├── alice-jones.md
│   └── dr-chen.md
├── Terms/            # Terminology and concepts
│   └── para-method.md
├── Organizations/    # Companies, teams, groups
│   └── acme-corp.md
└── Journal/          # Agent decision logs
    └── 2024-02-13.md
```

## Knowledge Entry Format

Each entry is a markdown file with YAML frontmatter:

```markdown
---
title: "Dr. Chen"
aliases: [psychiatrist, Dr. C, my psychiatrist]
category: people
created: 2024-01-15
---

Psychiatrist at Wellness Partners.
- Phone: 555-0123
- Appointments: Tuesday afternoons
```

### Frontmatter Fields

| Field | Type | Description |
|-------|------|-------------|
| `title` | string | Display name |
| `aliases` | string[] | Alternative names/terms for automatic recognition |
| `category` | string | `people`, `terms`, or `organizations` |
| `created` | date | Creation date |

### File Naming

Files use kebab-case slugs derived from the entity name:
- "Dr. Chen" → `dr-chen.md`
- "Acme Corp" → `acme-corp.md`

## Automatic Recognition

The `aliases` field is the key to automatic recognition. When you mention "my shrink" in a brain dump and `Dr. Chen` has `aliases: [psychiatrist, my psychiatrist, my shrink]`, the system will automatically match it and provide the knowledge entry as context.

Recognition happens in two places (see [Memory System](Memory-System) for pipeline details):
- **On user prompts** — the `onUserPromptSubmitted` hook runs the preprocessor automatically
- **On tool results** — the `onPostToolUse` hook detects entities in external data

See [[Memory System]] for the full ingestion/retrieval pipeline details.

## Preprocessor

The `analyze_input` tool runs a two-phase preprocessor before the agent processes raw input:

### Phase 1: Deterministic Matching

- Scans the knowledge index (built from all entries in `Resources/Knowledge/`)
- Matches input text against entity titles and aliases
- Returns exact matches with full entry content

### Phase 2: Semantic Analysis

- Uses a lightweight AI model (Claude Haiku) to analyze the input
- Identifies new entities not in the knowledge base
- Flags uncertain associations (e.g., "my shrink" might be Dr. Chen)
- Suggests category hints for new entities

### Preprocessor Output

The preprocessor returns three sections:

1. **Relevant Knowledge Context** — Matched entries with full content
2. **Uncertain Associations** — Possible matches needing verification
3. **New Entities to Save** — Newly discovered people/terms/organizations

### Auto-Applied Aliases

When the semantic phase identifies high-confidence aliases (e.g., "my shrink" for Dr. Chen), the preprocessor automatically adds them to the knowledge entry's `aliases` field. This improves future recognition without manual intervention.

## Triage System

When the agent isn't confident about a knowledge link, it:

1. Creates the link anyway (with ⚠️ prefix): `⚠️[[Knowledge/People/Dr. Chen|my shrink]]`
2. Adds a triage item to `Inbox/Triage.md`:

```markdown
## Pending

- [ ] "my shrink" → alias for Dr. Chen?
  _Context: "meeting with my shrink went well"_
  _Confidence: 70%_
  _Suggested: Resources/Knowledge/People/dr-chen.md_
```

Users can review triage items and mark them with:
- ✅ to approve (the agent will apply the alias)
- ❌ to reject

## Agent Tools for Knowledge

See [Agent Tools](Agent-Tools) for full parameter details.

| Tool | Purpose |
|------|---------|
| `search_vault` | Search the vault (supports scopes: all, knowledge, notes, sessions, deep) |
| `analyze_input` | Manually run the preprocessor on raw text (automatic for prompts) |
| `save_knowledge` | Create or update a knowledge entry |
| `add_triage_item` | Queue an uncertain association for review |

## Best Practices

1. **Let the agent build the knowledge base** — Don't manually create entries unless needed. The agent discovers entities naturally during ingestion.
2. **Review triage items regularly** — Approving/rejecting uncertain associations improves future accuracy.
3. **Add aliases manually when needed** — If the agent consistently misses a nickname, edit the entry's `aliases` array.
4. **Use the journal** — The agent logs its decisions to `Resources/Knowledge/Journal/`. Review these to understand why it made certain choices.

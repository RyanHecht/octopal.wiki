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

The preprocessor runs automatically on every user prompt (via the `onUserPromptSubmitted` hook) and can be invoked manually via the `analyze_input` tool.

### Phase 1: Deterministic Matching

- Uses a cached **alias lookup** built from all entries in `Resources/Knowledge/` (cached with 30s TTL, invalidated on writes)
- Applies **normalization** before matching — strips periods, collapses whitespace, lowercases — so "Dr. Chen" matches "Dr Chen" and "U.S.A." matches "USA"
- Returns exact matches with full entry content

### Phase 2: Semantic Analysis

- Uses Claude Haiku to analyze the input against the full **entry roster** (title + aliases + category for every knowledge entry)
- Identifies semantic matches (e.g., "my shrink" → Dr. Chen) with HIGH/LOW confidence
- Detects new entities worth tracking: people, organizations, systems/tools, domain-specific terms
- Includes **user context** — active project and area names are injected so Haiku can judge relevance
- Results are post-filtered through an **entity stoplist** to remove false positives (generic concepts like "email", "meeting"; well-known platforms used generically like "Google", "Slack")

### QMD Integration

After the preprocessor runs, [QMD](https://github.com/tobi/qmd) provides broader vault context:
- Knowledge entries found via QMD are loaded with **full content** (not just snippets) and merged into "Relevant Knowledge Context"
- Non-knowledge vault notes remain as snippet-based "Related Vault Notes"
- Results are deduplicated against preprocessor matches

### Entity Name List

At session creation, a compact list of all knowledge entry names and aliases is injected into the system prompt. This gives the model immediate awareness of what exists in the knowledge base, preventing duplicate creation at the source.

### Preprocessor Output

The preprocessor returns four sections:

1. **Relevant Knowledge Context** — Matched entries with full content (from deterministic + semantic + QMD)
2. **Knowledge Gaps Detected** — New entities mentioned but not in the KB
3. **Uncertain Associations** — Possible matches needing verification
4. **Auto-Applied Aliases** — High-confidence aliases added to entry frontmatter

### Auto-Applied Aliases

When the semantic phase identifies high-confidence aliases (e.g., "my shrink" for Dr. Chen), the preprocessor automatically adds them to the knowledge entry's `aliases` field using a shared helper that handles YAML quoting correctly. Duplicate aliases are detected and skipped.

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
| `save_knowledge` | Create or update a knowledge entry (with automatic duplicate detection) |
| `add_triage_item` | Queue an uncertain association for review |
| `save_feedback` | Save behavioral corrections and preferences to `Meta/feedback.md` |

## Best Practices

1. **Let the agent build the knowledge base** — Don't manually create entries unless needed. The agent discovers entities naturally during ingestion.
2. **Review triage items regularly** — Approving/rejecting uncertain associations improves future accuracy.
3. **Add aliases manually when needed** — If the agent consistently misses a nickname, edit the entry's `aliases` array.
4. **Use the journal** — The agent logs its decisions to `Resources/Knowledge/Journal/`. Review these to understand why it made certain choices.

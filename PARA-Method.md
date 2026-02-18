# PARA Method

Octopal uses the [PARA method](https://fortelabs.com/blog/para/) to organize your knowledge vault. PARA stands for **Projects**, **Areas**, **Resources**, and **Archives**.

## Vault Structure

```
vault/
├── Projects/       # Active efforts with clear outcomes and deadlines
├── Areas/          # Ongoing responsibilities with no end date
├── Resources/      # Topics of interest and reference material
├── Archives/       # Completed or inactive items
├── Inbox/          # Raw notes before filing
├── Templates/      # Note templates for Obsidian
└── Meta/           # Octopal [configuration](Configuration) and metadata
    ├── conventions.md
    ├── identity.md   # User profile (cognitive style, preferences)
    ├── feedback.md   # Behavioral corrections from user
    ├── observations.md # Agent's observations about user patterns
    ├── diary/        # Session diary entries (YYYY-MM.md)
    ├── schedules/
    └── skills/
```

### Projects

Active efforts with a clear outcome and deadline.

Examples: "Launch website", "Plan vacation", "Q1 roadmap"

Each project is typically a folder with an `index.md` and supporting notes:
```
Projects/
├── website-redesign/
│   ├── index.md          # Project overview, status, tasks
│   ├── design-notes.md
│   └── meeting-2024-02.md
└── api-migration/
    └── index.md
```

### Areas

Ongoing responsibilities with no end date.

Examples: "Health", "Finances", "Career", "Home"

### Resources

Topics of interest or reference material.

Examples: "TypeScript", "Recipes", "Book notes"

The `Resources/Knowledge/` subdirectory holds the knowledge base:
```
Resources/
├── Knowledge/
│   ├── People/         # People you've mentioned
│   ├── Terms/          # Terminology and concepts
│   ├── Organizations/  # Companies, teams, groups
│   └── Journal/        # Agent decision logs
├── typescript-notes.md
└── favorite-recipes.md
```

### Archives

Completed or inactive items from any of the above categories. Use the [`move_item`](Agent-Tools) tool to archive a completed project.

### Inbox

Raw notes that haven't been filed yet. The agent will file them during ingestion, but uncertain items may land here.

The Inbox also captures **casual ideas** — when you mention a vague idea or intention that isn't yet a concrete project, the agent creates an Inbox note so nothing is lost. When an idea gains clarity in future interactions, the agent may suggest promoting it to a Project.

## Proactive Organization

The agent proactively organizes content:

- **Project creation**: When you describe a concrete effort with a clear outcome and multiple steps, the agent creates a project directory with an `index.md` without asking for permission.
- **Knowledge capture**: When new people, organizations, systems, or terms are mentioned, the agent creates [knowledge entries](Knowledge-Base) immediately. Duplicate detection prevents creating entries for things already in the vault.
- **Idea capture**: Casual ideas and vague intentions go to the Inbox as notes, so nothing is lost.

## Ingestion Workflow

When you send text to [`octopal ingest`](CLI-Reference), the agent follows this pipeline:

1. **Analyze** — Calls [`analyze_input`](Agent-Tools) to run the preprocessor:
   - **Deterministic phase**: Scans the knowledge index for alias matches (people, terms, organizations)
   - **Semantic phase**: Uses a lightweight AI model (Haiku) to identify new entities and uncertain associations
2. **Read vault** — Checks current vault structure to find relevant projects/areas
3. **Create notes** — Writes new notes or updates existing ones in the appropriate PARA location
4. **Extract tasks** — Identifies action items and creates tasks in Obsidian Tasks format
5. **Save knowledge** — Creates entries for newly discovered people, organizations, or terms
6. **Triage** — Queues uncertain associations (prefixed with ⚠️) for user review
7. **Journal** — Writes a decision log entry to `Resources/Knowledge/Journal/`
8. **Commit** — Commits and pushes all changes to git

## Task Format

Tasks use the [Obsidian Tasks](https://github.com/obsidian-tasks-group/obsidian-tasks) emoji format:

```markdown
- [ ] Prepare project report ⏫ 🛫 2024-02-10 📅 2024-02-13 ➕ 2024-02-09
- [x] Review design mockups ✅ 2024-02-14
```

### Priority Emojis

| Emoji | Priority |
|-------|----------|
| 🔺 | Highest |
| ⏫ | High |
| 🔼 | Medium |
| 🔽 | Low |
| ⏬ | Lowest |

### Date Emojis

| Emoji | Meaning |
|-------|---------|
| 📅 | Due date |
| 🛫 | Start date |
| ⏳ | Scheduled date |
| ➕ | Created date |
| ✅ | Done date |

## Note Formatting

- Use Obsidian-compatible markdown (wikilinks like `[[Note Name]]` are supported)
- Add YAML frontmatter to new notes:
  ```yaml
  ---
  title: "Meeting with Alice"
  created: 2024-02-13
  tags: [meeting, website]
  ---
  ```
- Use kebab-case for filenames (e.g., `project-kickoff-notes.md`)
- Always include a created date (`➕`) on tasks
- When unsure where something belongs, it goes in the Inbox

## Knowledge Links

When referencing knowledge entries in notes:

- **Confirmed links**: `[[Knowledge/People/Sarah|Sarah]]`
- **Uncertain links**: `⚠️[[Knowledge/People/Dr. Chen|my shrink]]`
- The ⚠️ prefix means "pending user review" — the link is created anyway so it's immediately useful

See [[Knowledge Base]] for more on the knowledge system.

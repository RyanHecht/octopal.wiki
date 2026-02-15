# Agent Tools

Octopal's AI agent has 18 tools available, defined in `packages/core/src/tools.ts` using the Copilot SDK's `defineTool()`.

## Vault Operations

### `analyze_input`

Analyze raw input text against the knowledge base. Runs deterministic and semantic matching to find relevant knowledge entries, identify uncertain associations, and discover new entities.

**Call this BEFORE processing raw notes, brain dumps, or transcripts.**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `text` | string | ✅ | The raw input text to analyze |

The preprocessor runs in two phases:
1. **Deterministic**: Scans the knowledge index for alias matches
2. **Semantic**: Uses a lightweight model (Haiku) to identify entities

Returns matched knowledge context, uncertain associations (for triage), and new entities to save.

### `read_vault_structure`

List the PARA vault categories and their contents (projects, areas, resources, archives, inbox).

_No parameters._

### `read_note`

Read the contents of a note in the vault by its relative path.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `path` | string | ✅ | Relative path, e.g. `Projects/my-project/index.md` |

### `write_note`

Create or overwrite a markdown note in the vault. Use for new notes or full rewrites.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `path` | string | ✅ | Relative path for the note |
| `content` | string | ✅ | Full markdown content |

### `append_to_note`

Append content to the end of an existing note. Creates the note if it doesn't exist.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `path` | string | ✅ | Relative path to the note |
| `content` | string | ✅ | Content to append |

### `search_vault`

Search the vault using keyword or semantic search. Uses [QMD](https://github.com/tobi/qmd) when available (BM25/vector/hybrid), otherwise falls back to case-insensitive substring matching.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `query` | string | ✅ | Search query — keywords or natural language |
| `scope` | enum | | `all` (default), `knowledge`, `notes`, `sessions`, or `deep` (hybrid with LLM re-ranking) |

> **Note:** The `scope` parameter and semantic/deep search require QMD. Without it, all scopes use basic substring matching.

### `list_category`

List items in a PARA category.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `category` | enum | ✅ | One of: `Projects`, `Areas`, `Resources`, `Archives`, `Inbox` |

### `move_item`

Move a note or folder from one PARA category to another (e.g., archive a completed project).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `from` | enum | ✅ | Source category |
| `to` | enum | ✅ | Destination category |
| `itemName` | string | ✅ | Name of the item to move |

## Task Management

### `create_task`

Create a task in Obsidian Tasks emoji format and append it to a note.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `notePath` | string | ✅ | Path to the note to add the task to |
| `description` | string | ✅ | Task description |
| `dueDate` | string | — | Due date in `YYYY-MM-DD` format |
| `startDate` | string | — | Start date in `YYYY-MM-DD` format |
| `priority` | enum | — | `highest`, `high`, `medium`, `normal`, `low`, `lowest` |

## Knowledge Base

### `lookup_knowledge`

Search the knowledge base (`Resources/Knowledge/`) for people, terms, or organizations. Use as a fallback if the preprocessor context is missing something.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `query` | string | ✅ | Search query (case-insensitive) |

### `save_knowledge`

Create or update a knowledge entry in `Resources/Knowledge/`. Use when you discover a new person, organization, term, or other reusable fact.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `category` | enum | ✅ | `People`, `Terms`, or `Organizations` |
| `name` | string | ✅ | Entity name, e.g. "Dr. Chen" |
| `content` | string | ✅ | Markdown body (no frontmatter) |
| `aliases` | string[] | — | Alternative names/terms for this entity |

### `add_triage_item`

Add an uncertain association to the triage queue (`Inbox/Triage.md`) for user review.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `description` | string | ✅ | What needs review, e.g. `"my shrink" → alias for Dr. Chen?` |
| `context` | string | ✅ | Surrounding text that prompted this |
| `suggestedMatch` | string | — | Path to the suggested knowledge entry |
| `confidence` | string | — | Confidence level, e.g. "70%" |

## Version Control

### `commit_changes`

Commit all pending changes in the vault to git and push to the remote.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `message` | string | ✅ | Git commit message |

## Scheduler

### `schedule_task`

Create a scheduled task that runs a prompt on a recurring schedule or at a specific one-off time.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | string | ✅ | Human-readable task name |
| `prompt` | string | ✅ | Prompt to send to the agent |
| `schedule` | string | — | Cron expression or interval sugar (e.g. `daily`, `every 30m`) |
| `once` | string | — | ISO 8601 datetime for one-off tasks |
| `skill` | string | — | Optional skill name to target |

Exactly one of `schedule` or `once` must be provided.

### `cancel_scheduled_task`

Cancel and remove a scheduled task by its ID.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `taskId` | string | ✅ | Task ID (filename without `.toml`) |

Builtin tasks (like `vault-sync`) cannot be cancelled.

### `list_scheduled_tasks`

List all active scheduled tasks (recurring, one-off, and builtins).

_No parameters. Requires the daemon to be running._

## Remote Execution

### `list_connectors`

List all connected remote devices/connectors and their capabilities.

_No parameters. Requires the daemon to be running._

### `remote_execute`

Execute a shell command on a remote connected machine.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `connector` | string | ✅ | Name of the target connector |
| `command` | string | ✅ | Shell command to execute |
| `timeoutMs` | number | — | Timeout in milliseconds (default: 60000) |

The target connector must have the `shell` capability.

# Agent Tools

Octopal's AI agent has 20 tools available, defined in `packages/core/src/tools.ts` using the Copilot SDK's `defineTool()`.

## Vault Operations

<details>
<summary><code>analyze_input</code> — Analyze raw input text against the [knowledge base](Knowledge-Base)</summary>

Runs deterministic and semantic matching to find relevant knowledge entries, identify uncertain associations, and discover new entities. See [Memory System](Memory-System) for how this fits into the retrieval pipeline.

**Call this BEFORE processing raw notes, brain dumps, or transcripts.**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `text` | string | ✅ | The raw input text to analyze |

The preprocessor runs in two phases:
1. **Deterministic**: Scans the knowledge index for alias matches
2. **Semantic**: Uses a lightweight model (Haiku) to identify entities

Returns matched knowledge context, uncertain associations (for triage), and new entities to save.

</details>

<details>
<summary><code>read_vault_structure</code> — List the [PARA](PARA-Method) vault categories and their contents</summary>

Lists projects, areas, resources, archives, and inbox.

_No parameters._

</details>

<details>
<summary><code>read_note</code> — Read the contents of a note by its relative path</summary>

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `path` | string | ✅ | Relative path, e.g. `Projects/my-project/index.md` |

</details>

<details>
<summary><code>write_note</code> — Create or overwrite a markdown note in the vault</summary>

Use for new notes or full rewrites.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `path` | string | ✅ | Relative path for the note |
| `content` | string | ✅ | Full markdown content |

</details>

<details>
<summary><code>append_to_note</code> — Append content to the end of an existing note</summary>

Creates the note if it doesn't exist.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `path` | string | ✅ | Relative path to the note |
| `content` | string | ✅ | Content to append |

</details>

<details>
<summary><code>search_vault</code> — Search the vault using keyword or semantic search</summary>

Uses [QMD](https://github.com/tobi/qmd) when available (BM25/vector/hybrid), otherwise falls back to case-insensitive substring matching. See [Memory System](Memory-System) for details on search scopes and indexing.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `query` | string | ✅ | Search query — keywords or natural language |
| `scope` | enum | | `all` (default), `knowledge`, `notes`, `sessions`, or `deep` (hybrid with LLM re-ranking) |

> **Note:** The `scope` parameter and semantic/deep search require QMD. Without it, all scopes use basic substring matching.

</details>

<details>
<summary><code>list_category</code> — List items in a [PARA](PARA-Method) category</summary>

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `category` | enum | ✅ | One of: `Projects`, `Areas`, `Resources`, `Archives`, `Inbox` |

</details>

<details>
<summary><code>move_item</code> — Move a note or folder between [PARA](PARA-Method) categories</summary>

For example, archive a completed project.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `from` | enum | ✅ | Source category |
| `to` | enum | ✅ | Destination category |
| `itemName` | string | ✅ | Name of the item to move |

</details>

## Task Management

<details>
<summary><code>create_task</code> — Create a task in [Obsidian Tasks](PARA-Method#task-format) emoji format</summary>

Appends the task to the specified note.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `notePath` | string | ✅ | Path to the note to add the task to |
| `description` | string | ✅ | Task description |
| `dueDate` | string | — | Due date in `YYYY-MM-DD` format |
| `startDate` | string | — | Start date in `YYYY-MM-DD` format |
| `priority` | enum | — | `highest`, `high`, `medium`, `normal`, `low`, `lowest` |

</details>

## Knowledge Base

<details>
<summary><code>lookup_knowledge</code> — Search the knowledge base for people, terms, or organizations</summary>

Searches `Resources/Knowledge/`. Use as a fallback if the preprocessor context is missing something.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `query` | string | ✅ | Search query (case-insensitive) |

</details>

<details>
<summary><code>save_knowledge</code> — Create or update a [knowledge entry](Knowledge-Base)</summary>

Saves to `Resources/Knowledge/`. Use when you discover a new person, organization, term, or other reusable fact.

**Automatic duplicate detection:** Before writing, the tool checks the alias lookup for an existing entry matching the name. If a match exists, it returns the existing content so the model can update it instead.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `category` | enum | ✅ | `People`, `Terms`, or `Organizations` |
| `name` | string | ✅ | Entity name, e.g. "Dr. Chen" |
| `content` | string | ✅ | Markdown body (no frontmatter) |
| `aliases` | string[] | — | Alternative names/terms for this entity |

</details>

<details>
<summary><code>add_triage_item</code> — Add an uncertain association to the [triage queue](Knowledge-Base#triage-system)</summary>

Adds to `Inbox/Triage.md` for user review.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `description` | string | ✅ | What needs review, e.g. `"my shrink" → alias for Dr. Chen?` |
| `context` | string | ✅ | Surrounding text that prompted this |
| `suggestedMatch` | string | — | Path to the suggested knowledge entry |
| `confidence` | string | — | Confidence level, e.g. "70%" |

</details>

## Personalization

<details>
<summary><code>save_feedback</code> — Save behavioral feedback to <code>Meta/feedback.md</code></summary>

Records user corrections and preferences so the agent remembers them across sessions. The agent detects correction language ("I wish you would...", "next time please...", "don't do X") and saves it automatically.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `feedback` | string | ✅ | The user's feedback, quoted or paraphrased concisely |

Feedback is organized by date and injected into the system prompt at session start.

</details>

## Version Control

<details>
<summary><code>commit_changes</code> — Commit all pending vault changes to git and push</summary>

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `message` | string | ✅ | Git commit message |

</details>

## Scheduler

<details>
<summary><code>schedule_task</code> — Create a recurring or one-off [scheduled task](Scheduler)</summary>

Runs a prompt on a recurring schedule or at a specific one-off time.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | string | ✅ | Human-readable task name |
| `prompt` | string | ✅ | Prompt to send to the agent |
| `schedule` | string | — | Cron expression or interval sugar (e.g. `daily`, `every 30m`) |
| `once` | string | — | ISO 8601 datetime for one-off tasks |
| `skill` | string | — | Optional skill name to target |

Exactly one of `schedule` or `once` must be provided.

</details>

<details>
<summary><code>cancel_scheduled_task</code> — Cancel and remove a scheduled task by its ID</summary>

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `taskId` | string | ✅ | Task ID (filename without `.toml`) |

Builtin tasks (like `vault-sync`) cannot be cancelled.

</details>

<details>
<summary><code>list_scheduled_tasks</code> — List all active scheduled tasks</summary>

Lists recurring, one-off, and builtin tasks.

_No parameters. Requires the daemon to be running._

</details>

## Remote Execution

<details>
<summary><code>list_connectors</code> — List all connected remote devices/[connectors](Connectors)</summary>

Shows connected devices and their capabilities.

_No parameters. Requires the daemon to be running._

</details>

<details>
<summary><code>remote_execute</code> — Execute a shell command on a remote [connected machine](Connectors)</summary>

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `connector` | string | ✅ | Name of the target connector |
| `command` | string | ✅ | Shell command to execute |
| `timeoutMs` | number | — | Timeout in milliseconds (default: 60000) |

The target connector must have the `shell` capability.

</details>

## Background Tasks

<details>
<summary><code>spawn_background_task</code> — Run a prompt as a background agent task</summary>

Spawns a new agent session that runs independently. Results are delivered asynchronously to the requesting session. Used heavily in [voice mode](Connectors#voice-mode-agent) to offload heavy operations.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `task` | string | ✅ | Prompt for the background agent |
| `label` | string | — | Short label for status display |

</details>

<details>
<summary><code>list_background_tasks</code> — List active and recent background tasks</summary>

Shows running, completed, and failed background tasks.

_No parameters._

</details>

<details>
<summary><code>kill_background_task</code> — Cancel a running background task</summary>

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `taskId` | string | ✅ | ID of the task to cancel |

</details>

## Voice Mode

When the agent is in a [voice call](Connectors#discord-voice), only a subset of tools are available inline:

| Tool | Available in voice mode |
|------|:---------------------:|
| `search_vault` | ✅ |
| `read_note` | ✅ |
| `read_vault_structure` | ✅ |
| `list_category` | ✅ |
| `spawn_background_task` | ✅ |
| `list_background_tasks` | ✅ |
| `kill_background_task` | ✅ |
| All other tools | ❌ (use `spawn_background_task`) |

The agent is instructed to keep responses short and conversational, and to dispatch write operations and heavy tools via background tasks.

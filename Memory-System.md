# Memory System

Octopal has a built-in memory system that automatically ingests and retrieves knowledge as you interact with it. This page documents how the full loop works — from knowledge entering the system, to storage, to retrieval — and how to tune it.

For the static knowledge base structure (entry format, aliases, categories), see [[Knowledge Base]].

## Overview

The memory system has three parts:

1. **Automatic retrieval** — when you send a message, relevant knowledge is automatically retrieved and provided to the agent before it responds
2. **Ingestion assistance** — when external data comes in (web searches, messages, etc.), the system detects entities and suggests what to save
3. **Audit trail** — knowledge operations are tracked in session logs for review

All of this happens via [Copilot SDK hooks](https://github.com/github/copilot-sdk) — lifecycle callbacks that run automatically without the agent needing to call tools.

## Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        User sends message                          │
└──────────────────────────┬──────────────────────────────────────────┘
                           │
                           ▼
               ┌───────────────────────┐
               │ onUserPromptSubmitted │
               │       (hook)          │
               └───────────┬───────────┘
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
      ┌──────────┐  ┌───────────┐  ┌──────────────┐
      │Preproc.  │  │QMD Search │  │ Knowledge    │
      │Phase 1+2 │  │(BM25)     │  │ Gap Detection│
      └────┬─────┘  └─────┬─────┘  └──────┬───────┘
           │              │               │
           └──────────────┼───────────────┘
                          │
                          ▼
              ┌───────────────────────┐
              │  additionalContext    │
              │  (injected into LLM) │
              │  • Matched KB entries│
              │  • Related notes     │
              │  • Knowledge gaps    │
              │  • Entity suggestions│
              └───────────┬───────────┘
                          │
                          ▼
               ┌─────────────────────┐
               │    Agent responds   │──────────────┐
               │  (may call tools)   │              │
               └──────────┬──────────┘              │
                          │                         │
                          ▼                         ▼
               ┌─────────────────────┐   ┌──────────────────┐
               │  onPostToolUse     │   │ Agent decides to  │
               │     (hook)          │   │ save_knowledge    │
               │  Entity detection   │   │ add_triage_item   │
               │  on tool results    │   │ commit_changes    │
               └──────────┬──────────┘   └────────┬─────────┘
                          │                       │
                          ▼                       ▼
              ┌───────────────────────┐  ┌──────────────────┐
              │  additionalContext    │  │   Vault updated  │
              │  "Detected: Dr. Chen │  │   QMD reindex    │
              │   (new person)"      │  │   (background)   │
              └───────────────────────┘  └──────────────────┘
```

## Retrieval Pipeline

### Automatic Context Injection (`onUserPromptSubmitted`)

Every time you send a message, the hook automatically:

1. **Runs the preprocessor** on your message text:
   - **Phase 1 (deterministic)**: Instant string matching against all KB entry titles and aliases. Free — no LLM call.
   - **Phase 2 (semantic)**: One Claude Haiku call to find fuzzy matches and identify new entities not yet in the KB.

2. **Runs QMD search** (if available): BM25 keyword search across `knowledge` and `notes` collections for broader vault context.

3. **Injects results** as `additionalContext` before the agent sees your message:
   - Matched knowledge entries (full content)
   - Related vault notes (with relevance scores)
   - Knowledge gaps ("User mentioned 'Dr. Chen' but no KB entry exists")
   - Uncertain associations for triage

4. **Auto-applies aliases**: High-confidence new aliases detected by the semantic phase are automatically added to the KB entry's frontmatter.

### Manual Search (`search_vault` tool)

The agent can also explicitly search with [`search_vault`](Agent-Tools)(query, scope?):

| Scope | Searches | Use case |
|-------|----------|----------|
| `all` (default) | Knowledge + notes | General lookup |
| `knowledge` | People/Terms/Organizations | Entity-specific queries |
| `notes` | Projects/Areas/Resources | Finding working documents |
| `sessions` | Session logs | Past conversation history |
| `deep` | Knowledge + notes (hybrid) | Complex queries needing reranking |

When QMD is available, `all`/`knowledge`/`notes`/`sessions` use fast BM25 search. `deep` uses QMD's full hybrid pipeline (BM25 + vector search + LLM re-ranking).

If QMD is not available, search falls back to basic case-insensitive substring matching.

## Ingestion Pipeline

### Entity Detection on Tool Results (`onPostToolUse`)

When the agent calls data-rich tools, the hook runs entity detection on the results:

**Phase 2 tools** (full preprocessor — deterministic + semantic):
- `web_fetch` — web page content
- `discord_read_channel` — Discord messages
- `remote_execute` — remote command output

**Phase 1 tools** (deterministic matching only — free):
- `web_search` — search result snippets
- `shell` — command output

The hook injects structured findings:
- "**Known entities found:** [[Knowledge/People/sarah-chen]], [[Knowledge/Organizations/acme]]"
- "**Potential new entities:** Dr. Alice Park (person, context: 'presented at the conference')"
- "Consider saving relevant entities with `save_knowledge`."

The agent decides what to save — the hook provides suggestions, not automatic ingestion.

### Knowledge Gap Detection

When the `onUserPromptSubmitted` hook runs the preprocessor and finds entity mentions that **don't match** anything in the KB, it flags them:

> "User mentioned 'Dr. Chen' but no matching knowledge entry exists. Consider creating one with `save_knowledge`."

This turns retrieval misses into ingestion prompts — the system notices what it doesn't know.

### Auto-Aliasing

When the semantic preprocessor (Phase 2) detects a high-confidence alias — e.g., "my shrink" clearly refers to the existing `Dr. Chen` entry — the alias is automatically added to the entry's `aliases` frontmatter field. No agent action needed.

Low-confidence matches go to `Inbox/Triage.md` for user review.

## QMD Search Engine

Octopal uses [QMD](https://github.com/tobi/qmd) as its vault search engine. QMD provides:

- **BM25 full-text search** — fast keyword matching
- **Vector semantic search** — embedding-based similarity (requires `qmd embed`)
- **LLM re-ranking** — quality scoring of results
- **Hybrid search** — combines all three for best quality

### Collections

The vault is indexed as three QMD collections:

| Collection | Path | Purpose |
|-----------|------|---------|
| `knowledge` | `Resources/Knowledge/` | People, Terms, Organizations |
| `notes` | Vault root | Projects, Areas, Resources |
| `sessions` | `Resources/Session Logs/` | Past conversations |

### Reindexing

After every `commit_changes` call, QMD's `embed` command runs in the background to update the vector index. BM25 search is always up-to-date (it indexes on query).

### Setup

QMD is installed automatically during `octopal setup` if available. To install manually:

```bash
# Requires Bun (https://bun.sh)
bun install -g https://github.com/tobi/qmd
```

Without QMD, vault search falls back to basic case-insensitive substring matching and the automatic context retrieval hook is disabled. The agent still works — it just won't proactively surface related notes or support semantic/fuzzy queries.

## Audit Trail

### Session Log Tagging

Knowledge-related tool calls are tagged with 🧠 in session logs (instead of the usual ✅):

```markdown
### Tool Calls

- 🧠 `save_knowledge(category: "People", name: "Dr. Chen")`
  > Saved knowledge entry: Resources/Knowledge/People/dr-chen.md
- 🧠 `search_vault(query: "project timeline", scope: "notes")`
  > **Projects/website-launch/index.md** (score: 0.85)
- ✅ `write_note(path: "Projects/website-launch/notes.md")`
  > Wrote note to Projects/website-launch/notes.md
```

### Knowledge Changes Summary

At the end of each session, a "🧠 Knowledge Changes" section is appended to the session log:

```markdown
## 🧠 Knowledge Changes

- Saved People: Dr. Chen
- Searched vault: "project timeline" (scope: notes)
- Triaged: "my shrink" → alias for Dr. Chen?
```

This makes it easy to audit what the agent saved, searched, and flagged during a session.

## Tuning Guide

### What to Look For

1. **Session logs** — scan for 🧠 tagged operations and the Knowledge Changes summary
2. **Triage queue** (`Inbox/Triage.md`) — check if uncertain associations are accurate
3. **Knowledge entries** — verify aliases are correct and entries are useful

### Common Failure Modes

| Problem | Symptom | Fix |
|---------|---------|-----|
| **Missed entities** | People/orgs mentioned but not saved | Check if `onPostToolUse` is running for the relevant tool type. Ensure the tool is in the PHASE1 or PHASE2 set in `hooks.ts`. |
| **Noisy suggestions** | Too many irrelevant entity suggestions | The semantic preprocessor may be too aggressive. Consider raising the confidence threshold in `preprocessor.ts`. |
| **Stale search results** | QMD returns outdated content | Check that `qmd embed` is running after commits. Run `qmd embed` manually to rebuild the index. |
| **Missing context** | Agent doesn't seem to know about existing KB entries | Run `search_vault` with different scopes. Check that QMD collections are set up correctly (`qmd status`). |
| **Over-ingestion** | Agent saves too many trivial entries | Adjust the system prompt or PARA skill to be more selective about what constitutes saveable knowledge. |
| **Under-ingestion** | Agent ignores entity suggestions | Check that the `onPostToolUse` hook is producing `additionalContext`. The agent may need stronger prompting in the system prompt. |

### Key Configuration Points

- **`hooks.ts`** — `PHASE1_TOOLS` and `PHASE2_TOOLS` sets control which tools trigger entity detection
- **`preprocessor.ts`** — Semantic matching prompt and confidence thresholds
- **`prompts.ts`** — System prompt guidance on when to save knowledge
- **[`skills/para/SKILL.md`](Skills-System)** — Ingestion workflow instructions
- **QMD collections** — Set up via `QmdSearch.setup()`, configured in `qmd.ts`

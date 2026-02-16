# Scheduler

The scheduler runs recurring and one-off tasks automatically when the daemon is active.

## Overview

The scheduler is part of the [daemon](Daemon-and-API) (`octopal serve`). It:
- Loads task definitions from `<vault>/Meta/schedules/*.toml`
- Ticks every 60 seconds (configurable) to check for due tasks
- Sends the task's prompt to the agent and logs execution to `<vault>/Meta/schedules/history.md`
- Supports cron expressions and interval sugar syntax

## Configuration

Enable/disable in [`config.toml`](Configuration):

```toml
[scheduler]
enabled = true
tickIntervalSeconds = 60
```

## Schedule File Format

Each scheduled task is a TOML file in `<vault>/Meta/schedules/`:

### Recurring Task

```toml
# Meta/schedules/daily-digest.toml
name = "Daily Digest"
prompt = "Review my tasks and create a daily digest note with what's due today and this week."
schedule = "0 9 * * MON-FRI"
```

### One-Off Task

```toml
# Meta/schedules/quarterly-review.toml
name = "Q1 Review"
prompt = "Create a quarterly review note summarizing all completed projects from Q1."
once = "2026-04-01T09:00:00"
```

### Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | ✅ | Human-readable task name |
| `prompt` | string | ✅ | Prompt sent to the agent when the task runs |
| `schedule` | string | One of schedule/once | Cron expression or interval sugar |
| `once` | string | One of schedule/once | ISO 8601 datetime for one-off execution |
| `skill` | string | — | Optional skill to target |

## Cron Syntax

Standard 5-field cron expressions (no external dependencies):

```
┌───────── minute (0-59)
│ ┌─────── hour (0-23)
│ │ ┌───── day of month (1-31)
│ │ │ ┌─── month (1-12)
│ │ │ │ ┌─ day of week (0-6, SUN-SAT)
│ │ │ │ │
* * * * *
```

### Examples

| Expression | Meaning |
|------------|---------|
| `0 9 * * *` | Every day at 9:00 AM |
| `0 9 * * MON-FRI` | Weekdays at 9:00 AM |
| `*/30 * * * *` | Every 30 minutes |
| `0 0 1 * *` | First day of each month at midnight |
| `0 18 * * FRI` | Every Friday at 6:00 PM |

### Interval Sugar

For common intervals, you can use shorthand:

| Sugar | Equivalent Cron |
|-------|----------------|
| `daily` | `0 0 * * *` |
| `hourly` | `0 * * * *` |
| `every 30m` | `*/30 * * * *` |
| `every 2h` | `0 */2 * * *` |

## Builtin Tasks

The daemon registers builtin tasks that cannot be cancelled:

| Task | Schedule | Purpose |
|------|----------|---------|
| `vault-sync` | Every 30 minutes | Git pull to keep the vault in sync |

## Agent Tools

See [Agent Tools](Agent-Tools) for full parameter details. Manage schedules through the agent:

```
> Schedule a daily standup summary every weekday at 9 AM
→ Calls schedule_task with name="Daily Standup Summary", schedule="0 9 * * MON-FRI"

> What tasks are scheduled?
→ Calls list_scheduled_tasks

> Cancel the daily standup summary
→ Calls cancel_scheduled_task with taskId="daily-standup-summary"
```

### Creating via Agent

```
octopal chat "Schedule a weekly review every Friday at 5 PM that summarizes completed tasks"
```

The agent will call `schedule_task` and create the TOML file in the vault.

### Creating Manually

Create a `.toml` file directly in `<vault>/Meta/schedules/`:

```toml
name = "Weekly Review"
prompt = "Review all tasks completed this week and create a summary note."
schedule = "0 17 * * FRI"
```

The scheduler reloads when new files are added.

## Execution History

Task execution is logged to `<vault>/Meta/schedules/history.md`:

```markdown
## 2024-02-13

- **09:00** — Daily Digest — ✅ Completed
- **09:30** — Vault Sync — ✅ Completed
```

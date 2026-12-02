# notion-project-tracker

A Claude Code plugin that keeps Claude work in a **Notion** "Sessions & Tasks" tracker: every task is recorded before work starts, statuses follow what Claude sessions are actually doing, and every status change is logged. (The GitHub Projects version is [gh-project-tracker-skill](https://github.com/Kenthjosh/gh-project-tracker-skill).)

| Skill | Type | What it does |
|---|---|---|
| `create-notion-project` | `/notion-project-tracker:create-notion-project` | Creates a tracker page + database with the standard properties and six views, or registers an existing one, and saves it to `~/.claude/notion-project-tracker.json`. |
| `notion-task-handoff` | `/notion-project-tracker:notion-task-handoff` | The rule: a new task goes into Notion **first** (or reuses a related row), then a sub-session does the work and keeps the row current. |
| `notion-session-status-sync` | `/notion-project-tracker:notion-session-status-sync` | Syncs rows with live Claude sessions (idle → Blocked, running → In Progress), logs each change, and gives a summary. |

## Install

Needs Claude Code with the Notion connector, and git access to this private repo.

```bash
gh auth setup-git
claude plugin marketplace add Kenthjosh/notion-project-tracker-skill
claude plugin install notion-project-tracker@notion-project-tracker-skill
```

Then run `/notion-project-tracker:create-notion-project` once per tracker (new or existing) to write your `~/.claude/notion-project-tracker.json`.

## Update after a push

```bash
claude plugin marketplace update notion-project-tracker-skill
```

## Does Notion update statuses by itself?

No. A row's Status changes when a Claude session updates it, when someone edits it, or when `notion-session-status-sync` runs. Schedule the sync (every 10–30 minutes) on each machine that runs Claude sessions.

## Status log

If the database has a `Status log` text property, every change adds a line (`2026-12-02 16:40 Asia/Manila · Open → In Progress · <who>: <reason>`), and the `Status changed` / `Finished` dates are kept. It's a property rather than page blocks, so it doesn't use the workspace's block allowance.

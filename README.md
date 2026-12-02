# notion-project-tracker

A Claude Code plugin that keeps Claude work in a **Notion** "Sessions & Tasks" tracker: every task is recorded before work starts, statuses follow what Claude sessions are actually doing, and every status change is logged. (The GitHub Projects version is [gh-project-tracker-skill](https://github.com/Kenthjosh/gh-project-tracker-skill).)

| Skill | Type | What it does |
|---|---|---|
| `create-notion-project` | `/notion-project-tracker:create-notion-project` | Creates a tracker page + database with the standard properties and six views, or registers an existing one, and saves it to `~/.claude/notion-project-tracker.json`. |
| `notion-task-handoff` | `/notion-project-tracker:notion-task-handoff` | The rule: a new task goes into Notion **first** (or reuses a related row), then a sub-session does the work and keeps the row current. |
| `notion-session-status-sync` | `/notion-project-tracker:notion-session-status-sync` | Syncs rows with live Claude sessions (idle → Blocked, running → In Progress), logs each change, and gives a summary. |

## Install

### 1. What you need

- **Claude Code** (desktop app or CLI)
- **The Notion connector in Claude.** The skills read and write your tracker through it. Without it they can't do anything.
- **Edit access to the tracker** in your Notion workspace (ask its owner to share the tracker page with you).

### 2. Connect Notion to Claude

Pick one:

- **Claude desktop app or claude.ai (easiest):** Settings → **Connectors** → **Notion** → **Connect**. Sign in to Notion, pick your workspace, and allow access to the tracker page (or the whole workspace). Claude Code signed in with the same Claude account uses this connector too.
- **Claude Code CLI only:** add Notion's hosted MCP server, then sign in:

  ```bash
  claude mcp add --transport http notion https://mcp.notion.com/mcp
  ```

  Then inside Claude Code run `/mcp`, pick **notion**, and finish the Notion sign-in in your browser.

Check it worked: ask Claude *"search Notion for Sessions & Tasks"*. It should find your tracker database. If it says it has no Notion tools, the connector isn't connected in this session.

### 3. Install the plugin

```bash
claude plugin marketplace add Kenthjosh/notion-project-tracker-skill
claude plugin install notion-project-tracker@notion-project-tracker-skill
```

(Inside Claude Code: `/plugin marketplace add Kenthjosh/notion-project-tracker-skill`, then `/plugin install notion-project-tracker@notion-project-tracker-skill`.) Start a new Claude session afterwards so the skills load.

### 4. Register your tracker

Run `/notion-project-tracker:create-notion-project` once per tracker (new or existing). It writes `~/.claude/notion-project-tracker.json`, which tells the other skills which tracker belongs to which folder.

## How to use

### 1. Set up a tracker (once per project)

Open Claude Code in your project folder and run:

```
/notion-project-tracker:create-notion-project
```

Claude asks a few questions (product name, where the page goes, folders/repos, workstreams, timezone, house rules), then creates a **"<Product> Work Tracker"** page with a **Sessions & Tasks** database and six views (Default, By workstream, Status board, Still open, Finished, Timeline). It saves the tracker to `~/.claude/notion-project-tracker.json`, so the other two skills know which tracker belongs to which folder.

Already have a tracker database? Run the same command, choose "existing", and paste its link. Claude registers it, and asks before adding any missing columns (Status log, Status changed, Finished).

Each teammate runs this once on their own machine for the same database, since the config file is per machine.

### 2. Hand Claude a task

Just describe the work, for example *"fix the broken checkout button"*, or paste a screenshot or error. Claude picks up `notion-task-handoff` by itself; you can also call it directly:

```
/notion-project-tracker:notion-task-handoff fix the broken checkout button
```

Claude then:

1. checks the tracker for a related row, and reuses it (and its session) if there is one;
2. otherwise adds a new row **before doing anything**: Status In Progress, with a summary and a checklist;
3. starts a sub-session to do the work, which keeps the row current and sets it to Done, Blocked or Open when it stops.

To make every teammate's Claude follow this rule, add the short "Work tracker" section that `create-notion-project` offers to your `CLAUDE.md`.

### 3. Keep statuses honest

```
/notion-project-tracker:notion-session-status-sync
```

It checks the Claude sessions on this machine and updates the tracker: a row whose session went idle becomes Blocked (with an AUTO-CHECK note), a row whose session is running becomes In Progress. Every change is logged, and it ends with a summary. Say "all" to check every tracker in your config.

Run it on a schedule so the tracker stays current, every 10–30 minutes on each machine that runs Claude sessions:

- **Claude desktop app:** create a scheduled task whose prompt is `/notion-project-tracker:notion-session-status-sync all`.
- **Inside a session:** `/loop 15m /notion-project-tracker:notion-session-status-sync`.

### 4. Read the tracker

| View | Use it for |
|---|---|
| Status board | Rows by Status, at a glance |
| Still open | Everything not Done, grouped by Status |
| By workstream | Open work per area |
| Finished (latest first) | What got done |
| Timeline | Created → last activity per task |
| Default view | Every column |

The **Status log** column shows every change, who made it, when, and why.

### Everyday tips

- Ask Claude *"what's on the tracker?"* or *"what's blocked?"*: it reads it for you.
- Retiring a tracker (for example after moving to GitHub Projects): set `"moved_to"` on its entry in `~/.claude/notion-project-tracker.json`, and the skills leave it alone.
- Free Notion workspaces have a block limit. The status log is a column, not page blocks, so it doesn't use it up; each task still costs one page.

## Update after a push

```bash
claude plugin marketplace update notion-project-tracker-skill
```

## Does Notion update statuses by itself?

No. A row's Status changes when a Claude session updates it, when someone edits it, or when `notion-session-status-sync` runs. Schedule the sync (every 10–30 minutes) on each machine that runs Claude sessions.

## Status log

If the database has a `Status log` text property, every change adds a line (`2026-12-02 16:40 Asia/Manila · Open → In Progress · <who>: <reason>`), and the `Status changed` / `Finished` dates are kept. It's a property rather than page blocks, so it doesn't use the workspace's block allowance.

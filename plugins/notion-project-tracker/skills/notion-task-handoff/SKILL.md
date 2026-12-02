---
name: notion-task-handoff
description: RULE: before starting ANY new piece of work in a project that has a Notion work tracker, record it there first. Use when the user hands you a task (a bug, a fix, a feature, a failing test, an error alert, a screenshot, "fix this", "look into this", "create a session for X"), especially as an orchestrator session. Picks the tracker from ~/.claude/notion-project-tracker.json by the folder/repo you're in, reuses a related row and session if one exists, otherwise creates the row FIRST (status logged), then starts a sub-session whose brief keeps that row current.
---

# Notion first, then a sub-session

**The rule:** a task goes into the project's Notion **Work Tracker** ("Sessions & Tasks" database) **before** any work on it starts, and real work runs in its own sub-session, not in the orchestrator. Every status change is logged.

## Trackers come from the config file

`~/.claude/notion-project-tracker.json` (created by the `create-notion-project` skill; edit it by hand to add an existing tracker):

```json
{
  "trackers": [
    {
      "name": "SocialGenie",
      "data_source": "collection://…",
      "match": ["/abs/path/to/repo", "owner/repo"],
      "parent_row": "https://app.notion.com/p/… (usual parent row, optional)",
      "skip_rows": ["page ids sync must never touch"],
      "scheduled_run_titles": ["titles of scheduled sync runs"],
      "workstreams": ["…"],
      "timezone": "Asia/Manila",
      "house_rules": ["one rule per line"],
      "never_write": ["collection://… databases that must never be written"],
      "moved_to": null
    }
  ]
}
```

A tracker with `moved_to` set (e.g. "GitHub Projects my-org#3") is archived: don't write to it; use the tool it names (for GitHub Projects, the `gh-project-tracker:add-gh-task` skill).

If the file is missing, ask the user which Notion database is the tracker (or offer `create-notion-project`), then save the entry.

## Steps (in this order, every time)

### 0a. Pick the tracker
1. If the user names the tracker, use it.
2. Else match the session's folder (`mcp__ccd_session_mgmt__get_session` with `"self"` → `cwd`/`originCwd`, or the shell's cwd) and its `git remote get-url origin` against each tracker's `match` (a path matches itself and any `.claude/worktrees/*` inside it; `owner/repo` matches the remote).
3. No match, or the task clearly belongs to another project: ask before creating anything. Matched tracker has `moved_to`: switch to that tool.

### 0b. Look for related work first: reuse it, don't duplicate it
- **Notion:** query the tracker for rows on the same feature, area, bug or flow (search Task, Summary, Open items for key words). Include Open, In Progress, Blocked, and recent Done rows for follow-ups.
- **Sessions:** `mcp__ccd_session_mgmt__list_sessions` (`linked: true`, and without it).

If a related row and session exist, **reuse them**: add the new ask to the row's Summary and Open items, set Status `In Progress` (log it, see "Logging"), bump Last activity, and send the task to that session with `SendMessage`, opening with the FIRST-update instruction from step 2 and quoting the user's words. Start a new session only if the old one can't take it, and say why; then link the new row to the old one (Parent task). If the tracker has an `Owner` person property and the row belongs to someone else, don't take it over: tell the user who owns it.

Only when nothing related exists, continue.

### 1. Record the task in Notion, before anything else
Notion connector (`notion-create-pages` / `notion-update-page`; load with ToolSearch if deferred). Create the row:

| Property | Value |
|---|---|
| `Task` | Short, specific title |
| `Status` | `In Progress` if a sub-session starts now · `Open` if queued · `Blocked` if waiting on the user |
| `Level` | `Sub-session` with a parent row, else `Standalone` |
| `Workstream` | one of the tracker's options |
| `Parent task` | `["<parent_row URL>"]` or the relevant parent row; empty if none |
| `date:Created:start`, `date:Last activity:start` (+ `Status changed` if present) | today, `YYYY-MM-DD`, `:is_datetime` 0 |
| `Summary` | 1–2 sentences: what was seen and what "done" means |
| `Open items` | the steps, separated by ` • ` |
| `Branch / PR` | `Not started` |
| `Owner` (if present) | you (`notion-get-self`) |
| `Status log` (if present) | first line, see "Logging" |

Page content: a `- [ ]` checklist of the steps (adjusted to the house rules). If the Notion connector isn't available, tell the user; don't skip this step.

### 2. Start a sub-session for the work
`mcp__ccd_session__start_session` with `initiation: "user_asked"` when the user asked, `context: "fresh"`, usually `use_worktree: true`. Bold title line and one sentence just before the call. The brief (`prompt`) must open with:

> **FIRST, before any other work:** update this task's Notion row: page `<id>` in "Sessions & Tasks" (data source `<data source>`). Set Session ID to your session id, Status to `In Progress` and Last activity to today. Standing rule: update the row BEFORE each step and keep it current (Status, Last activity, Summary, Open items, Branch / PR, the page checklist). **Every time you change Status**, also set `Status changed` to today (and `Finished` to today when it becomes Done/Abandoned) if those properties exist, and add a line to the `Status log` property if it exists: `<YYYY-MM-DD HH:MM tz> · <old> → <new> · <your session id>: <reason>` (newest at the bottom; drop the oldest lines if it passes ~1,900 characters). Whenever you stop and hand back, set Status to `Done`, `Blocked` (waiting on approval or someone outside) or `Open` (paused).

Then: what the user saw (evidence, no personal data), what to find and fix (likely files), overlaps with other sessions/branches, and **Done when** (house rules met, row Done). Put the tracker's `house_rules` in the session's `background`.

### 3. Report and keep the row in sync
Tell the user which tracker, the row, and the session (`[title](#<session id>)`). When the sub-session reports back, check the result, then make the row's Status match (logged). Update the row yourself if the sub-session couldn't.

## Logging

Whenever you change a row's Status:
- Set `Status changed` to today, and `Finished` to today when the new status is Done or Abandoned (clear it when reopened), if those properties exist.
- Append to the `Status log` text property, if it exists: `<YYYY-MM-DD HH:MM tz> · <old> → <new> · <who>: <reason>`. Newest line at the bottom; if it passes ~1,900 characters, drop the oldest lines. (A property, not page blocks, so it doesn't use up the workspace's block allowance.)
- If the tracker has no `Status log` property, don't add one on your own; mention once that `create-notion-project` can add it.

## Don'ts
- Don't start diagnosing or coding before steps 1 and 2 (a quick look for a good brief is fine).
- Don't create a second row for a task that has one, or a second session for work a session already owns.
- Don't write to a tracker with `moved_to`, to any `never_write` database, or to another project's tracker because of the folder you're in.
- Don't paste personal data from screenshots into Notion or briefs.

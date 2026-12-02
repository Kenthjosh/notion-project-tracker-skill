---
name: notion-session-status-sync
description: Bring Notion work trackers up to date with what Claude sessions on this machine are actually doing, log every status change, and give a summary. Rows marked In Progress whose session is idle become Blocked (with an AUTO-CHECK note); Open/Blocked rows whose session is running become In Progress. Trackers come from ~/.claude/notion-project-tracker.json, picked by folder, by name, or "all". Statuses don't update by themselves: run it by hand or on a schedule. Triggers: "what's actually running", "which jobs are being worked on", "sync Notion statuses", "/notion-session-status-sync".
---

# Sync Notion statuses with live sessions, log, summarize

A row should say **In Progress** only while a Claude session is actually working on it. This skill makes that true, logs each change, and reports what is running. Notion doesn't know about Claude sessions, so nothing changes by itself between runs.

Only change Status, Open items, Last activity and the logging properties below. Never start, stop or message a session.

## Trackers

From `~/.claude/notion-project-tracker.json` (format in the `notion-task-handoff` skill). Skip trackers with `moved_to` set (archived; the new tool syncs them). Each tracker gives its `data_source`, `match`, `skip_rows`, `scheduled_run_titles`, `timezone` and `never_write`. If the file is missing, say so and stop (scheduled run) or ask which database to check.

## Tools
- Notion connector: `notion-query-data-sources`, `notion-update-page` (+ `notion-fetch` for the schema, `notion-get-self` if the tracker has an `Owner` property).
- Session tools: `mcp__ccd_session_mgmt__get_session`, `mcp__ccd_session_mgmt__list_sessions`.
Load deferred ones with one ToolSearch call.

## Steps

### 0. Pick the tracker(s)
Named tracker(s) or **all** if the request/schedule says so; else match the session's folder and git remote against each tracker's `match`. No match: scheduled run → report `No tracker for <cwd>; nothing checked` and stop; otherwise ask.

Fetch each tracker's schema once: note whether it has `Status log` (text), `Status changed` and `Finished` (dates), and `Owner` (person).

### 1. Read the tracker
```sql
SELECT url, "Task", "Status", "Session ID", "Open items", "Level" FROM "<data source>"
WHERE "Status" IN ('In Progress','Open','Blocked')
```
(Add `"Status log"`, `"Owner"` when they exist; drop `"Level"` if it doesn't.)

### 2. Skip these rows
- `skip_rows`, and rows with Level `Parent`.
- If the tracker has `Owner`: rows not owned by you (count them as "others' rows, not checked").
- Rows with an empty Session ID. **Exception:** list In Progress ones under "In Progress with no session"; don't change them.

### 3. Look up each row's session
First `local_…` id in Session ID (bare UUID → prefix `local_`), `mcp__ccd_session_mgmt__get_session`. Not found → leave unchanged, list under "Unknown session". Running = `isRunning: true`.

### 4. Apply exactly these rules (`notion-update-page`, `update_properties`)

**a) In Progress, session NOT running → Blocked**
- Status `Blocked`.
- Prepend to Open items: `AUTO-CHECK <now, tracker tz, e.g. 2026-12-02 16:40>: marked Blocked because no session is working on it (session last active <lastActivityAt, tracker tz>). Ask the orchestrator what it is waiting on. • ` — replace an existing leading `AUTO-CHECK … • ` segment instead of adding a second; keep the rest exactly.
- Log it (below), reason "session idle since <time>".

**b) Open or Blocked, session running → In Progress**
- Status `In Progress`; remove a leading `AUTO-CHECK … • ` segment; `date:Last activity:start` today (`:is_datetime` 0).
- Log it, reason "session is running".

**c) Anything else:** no change.

**Logging** (each change in a or b): set `Status changed` to today if it exists; append to `Status log` if it exists: `<YYYY-MM-DD HH:MM tz> · <old> → <new> · notion-session-status-sync: <reason>` (newest at the bottom; drop the oldest lines past ~1,900 characters). If the tracker has no `Status log`, don't add the property yourself; list "no Status log property" in the summary once.

### 5. Running work Notion doesn't track
`mcp__ccd_session_mgmt__list_sessions` (limit 40): running sessions whose folder matches this tracker, excluding this session and `scheduled_run_titles`. Any whose id is in no row's Session ID → "running but not in Notion". Report; don't create rows.

### 6. Summary (every run)

```
**Notion tracker update <YYYY-MM-DD HH:MM tz>** — <tracker>
Changed: <n> (<k> → Blocked, <m> → In Progress)
- <row>: <from> → <to> (<reason>)
In Progress now: <n> · Blocked: <n> · Open: <n>
Running but not in Notion: <titles or "none">
Needs attention: <In Progress with no session / unknown sessions / AUTO-CHECK Blocked rows>
```

- **Scheduled run** (nobody reading): one line per tracker, e.g. `SocialGenie: checked 12; 1 -> Blocked; 1 -> In Progress; 1 running session not in Notion` or `All-in-One CRM: checked 5; no changes`.
- **Invoked by the user:** the summary, then per tracker:

| Row (Task) | Status now | Session | Running? | Change made |
|---|---|---|---|---|

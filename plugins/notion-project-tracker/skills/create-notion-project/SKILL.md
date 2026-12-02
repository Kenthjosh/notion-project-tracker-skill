---
name: create-notion-project
description: Create (or register/repair) a Notion work tracker for Claude sessions: a "<Product> Work Tracker" page with a "Sessions & Tasks" database (Status, Level, Workstream, Summary, Open items, Branch / PR, Session ID, Parent task/Sub-tasks, Created, Last activity, Status changed, Finished, Status log) and six views (Default, By workstream, Status board, Still open, Finished, Timeline), then saves it to ~/.claude/notion-project-tracker.json so notion-task-handoff and notion-session-status-sync use it. Also registers an existing tracker database. Triggers: "/create-notion-project", "set up a Notion tracker", "register this Notion tracker".
---

# Create or register a Notion work tracker

Uses the Notion connector (`notion-create-pages`, `notion-create-database`, `notion-update-data-source`, `notion-create-view`, `notion-fetch`; load with one ToolSearch call). Read `notion://docs/notion-flavored-markdown-spec` via `notion-fetch` if you need the page format.

## 1. Ask (one AskUserQuestion round, skip what you know)
- **New or existing?** Create a new tracker, or register an existing "Sessions & Tasks" database (ask for its URL).
- **Product name** and **where** the tracker page goes (a parent page URL, or the workspace's top level).
- **Folders / repos** that belong to it (default: the current folder and its `git remote get-url origin`).
- **Workstreams** (3–8; "Standalone" is always added).
- **Timezone** (IANA, e.g. Asia/Manila) and **house rules** (offer to draft from the repo's `CLAUDE.md`).

Free Notion workspaces have a block allowance; a tracker costs a few blocks plus one page per task. The status log lives in a text property so it doesn't add blocks.

## 2. New tracker
1. Page "<Product> Work Tracker" under the chosen parent, with a short intro (what the statuses mean, the rule "task goes in before work starts") and a "House rules" list.
2. Inline database "Sessions & Tasks" on that page with:

| Property | Type |
|---|---|
| Task | title |
| Status | status: Open (to-do group), In Progress + Blocked (in-progress group), Done + Abandoned (complete group); default Open |
| Level | select: Parent, Sub-session, Sub-sub-session, Standalone |
| Workstream | select: the workstreams + Standalone |
| Summary, Open items, Branch / PR, Session ID, Status log | text |
| Parent task / Sub-tasks | two-way self relation |
| Created, Last activity, Status changed, Finished | date |
| Owner | person (only if more than one person will use it) |

3. Views (`notion-create-view`):
   - **Default view** — table, all properties.
   - **By workstream** — table grouped by Workstream (hide empty groups), filter Status not in the complete group, sorted by Created descending.
   - **Status board** — board grouped by Status, cards show Task, Workstream, Last activity; sorted by Last activity descending.
   - **Still open** — table, Status is Open / In Progress / Blocked, grouped by Status, sorted by Last activity descending.
   - **Finished (latest first)** — table, Status is Done, sorted by Finished descending.
   - **Timeline** — timeline from Created to Last activity.

## 3. Existing tracker
Fetch the database. If any of `Status log` (text), `Status changed`, `Finished` (dates) are missing, list them and **ask** before adding them (`notion-update-data-source`); it changes a live database. Never rename or remove existing properties or views.

## 4. Save the config
Add or update the entry in `~/.claude/notion-project-tracker.json` (create the file if needed; keep other trackers untouched):

```json
{"name": "<Product>", "data_source": "collection://…", "match": ["<abs folder>", "<owner/repo>"],
 "parent_row": null, "skip_rows": [], "scheduled_run_titles": [], "workstreams": ["…"],
 "timezone": "<tz>", "house_rules": ["…"], "never_write": [], "moved_to": null}
```

To retire a tracker (e.g. after moving to GitHub Projects), set `"moved_to": "<where it lives now>"`; the other skills then leave it alone.

## 5. Make the rule stick
Offer (ask first, show the text) to add to the project's `CLAUDE.md` or the user's `~/.claude/CLAUDE.md`:

```markdown
## Work tracker
Every new task goes into the Notion work tracker BEFORE any work on it starts: use the
`notion-project-tracker:notion-task-handoff` skill. Keep the row's Status current and log every change.
```

## 6. Report
Tracker link, properties and views created (or what was already there), the config entry, and the suggestion to schedule `notion-session-status-sync` (every 10–30 min) on each machine that runs Claude sessions.

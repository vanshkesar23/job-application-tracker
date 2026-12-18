# ApplyTrack — Job Application Tracker

A job application tracker in a **single `index.html` file** — no build step, no backend, no dependencies. Track every application through a clear status pipeline so nothing falls through the cracks during placement / internship season.

**Live:** https://vanshkesar23.github.io/job-application-tracker/

![Status pipeline](https://img.shields.io/badge/pipeline-Applied%20%E2%86%92%20Test%20%E2%86%92%20Interview%20%E2%86%92%20Offer-7c6cff)

> Screenshots: to be added.

## How data works (honest version)

This is a **frontend-only** app. The "workspace name" on the welcome screen is **not a login** — there is no password and no account. It only namespaces your data in the browser: applications are stored in `localStorage` under `applytrack_apps_<workspace_name>`, so different names on the same browser keep separate lists, and return visits skip the welcome screen.

Because data lives in one browser, clearing site data would erase it — so the app has **CSV/JSON export and JSON import** for backups. Nothing is sent to any server.

## Features

- **Workspace name** — name-only entry (not authentication), remembered on return visits, switchable anytime.
- **Add / edit applications in a slide-over form** — company, role, job link, date applied, source, status, next follow-up, notes, and optional recruiter name/email.
- **Status pipeline** — `Applied → Test → Interview → Offer`, with `Rejected` as a terminal state. One-click "Move to next stage" and "Mark rejected" on every card.
- **List + Kanban board views** — drag cards between pipeline columns to change status (columns scroll horizontally on mobile); view choice is remembered.
- **Stats row** — total applications, response rate (% that moved past `Applied`), interviews, offers, and follow-ups due (overdue or within 7 days).
- **Search, filters & sorting** — search company/role, filter by status and source, sort by date, follow-up, or company. Sidebar pipeline counts double as filters.
- **Follow-up tracking** — overdue follow-ups flagged red, due today amber, a "Due today / overdue" section at the top, and "Mark follow-up done" that asks for the next date.
- **Detail drawer** — click any application for full details, notes, recruiter info, and a **status-change timeline** (every status change is recorded with a timestamp).
- **Delete with Undo** — confirm first, then an Undo toast restores the exact application.
- **Dark / light mode** — toggle persisted in `localStorage`, first visit follows the OS preference.
- **Export / import** — export CSV (for spreadsheets) or JSON (full backup); import JSON with validation, replace or merge.
- **Relative dates** — "applied 5 days ago" instead of raw dates; colour-coded status badges with text labels.
- **Mobile-friendly** — sticky "+ Add" button, ≥44px tap targets, labelled inputs, visible focus states.
- **Demo data** — one click loads 5 sample applications to explore the UI.
- **Safe rendering** — all user input is HTML-escaped before rendering (XSS-safe), external links use `rel="noopener"`.

## Tech Stack

| Layer | Choice | Why |
|---|---|---|
| Markup / styling | HTML5 + modern CSS (custom properties, grid, dark/light themes) | Zero dependencies, instant load |
| Logic | Vanilla JavaScript (ES6+) | Small enough that a framework would be overhead |
| Storage | `localStorage` (JSON), namespaced per workspace | Works offline, no server or auth needed for an MVP |
| Hosting | GitHub Pages | Single file deploys anywhere static |

## Design Notes

### Status as an enum, not free text

Status is modelled as a fixed enum with a defined order, instead of a free-text field:

```js
const STATUSES = ["Applied", "Test", "Interview", "Offer", "Rejected"];
const NEXT = { Applied: "Test", Test: "Interview", Interview: "Offer" };
```

- The array order **is** the pipeline order, so the board, badges, and filters all derive from one source of truth — adding a stage (e.g. `HR Round`) is a one-line change.
- `Offer` and `Rejected` are **terminal states**: they have no entry in `NEXT`, so the UI automatically hides advance/reject actions and follow-up reminders for them.
- Because status can only be one of five known values, stats and counts are exact — no `"applied"` vs `"Applied "` data-quality bugs that free text creates.

### Status history

Every status change (button, drag-and-drop, or edit form) appends `{status, at}` to the application's `statusHistory`, shown as a timeline in the detail drawer. Older saved applications without history honestly show "No history recorded yet" instead of fabricated entries.

### Derived stats, never stored

Counts, response rate, and follow-up urgency are computed from the applications array on every render instead of being stored separately — derived state can never drift out of sync with the source data.

## Run Locally

No install needed:

```bash
git clone https://github.com/vanshkesar23/job-application-tracker.git
cd job-application-tracker
open index.html        # macOS
# or: xdg-open index.html   (Linux)  |  start index.html  (Windows)
```

Or serve it (recommended, matches production behaviour):

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Interview Talking Points

1. **Why a status enum?** — Invalid states become unrepresentable; the pipeline order, UI, and stats all derive from one constant. Terminal states (`Offer`, `Rejected`) are handled by *absence* from the transition map rather than scattered `if` checks.
2. **State management without a framework** — One `apps` array is the single source of truth; every mutation calls `save()` + `render()`. This is the same unidirectional data-flow idea React formalises, kept deliberately simple at this scale.
3. **Honest UX** — The name entry is labelled "Workspace name", not "Login", because there is no authentication. Naming things what they actually are matters.
4. **XSS safety** — User input is escaped before being injected into the DOM; raw strings are never interpolated into `innerHTML`.
5. **localStorage trade-offs** — Great for an offline MVP (no auth, no server cost), but it's per-browser, ~5 MB, and not shareable across devices. CSV/JSON export-import is the data-safety answer at this stage.

## Future plan (not built yet)

A backend version would add real accounts (auth + JWT), a REST API (Express) with a database (MongoDB/Postgres), cross-device sync, and follow-up email reminders. The current data model (status enum, `statusHistory`, per-workspace scoping) is shaped so it maps cleanly onto that design. **None of that exists yet** — today this is frontend-only with localStorage.

## Author

**Vansh Kesar** — B.Tech AI, SRMIST · [GitHub](https://github.com/vanshkesar23)

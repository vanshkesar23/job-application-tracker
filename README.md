# ApplyTrack — Job Application Tracker

A premium dark-mode job application tracker in a **single `index.html` file** — no build step, no backend, no dependencies. Track every application through a clear status pipeline so nothing falls through the cracks during placement / internship season.

![Status pipeline](https://img.shields.io/badge/pipeline-Applied%20%E2%86%92%20Test%20%E2%86%92%20Interview%20%E2%86%92%20Offer-7c6cff)

## Features

- **Demo login** — enter your name to start; each user's data is stored separately. No password, nothing leaves the browser.
- **Add / edit / delete applications** — company, role, job link, date applied, source, status, notes, and next follow-up date.
- **Status pipeline** — `Applied → Test → Interview → Offer`, with `Rejected` as a terminal state. One-click "Move to next stage" and "Mark rejected" actions on every card.
- **Pipeline board** — live count per stage; click a stage to filter by it.
- **Filters & search** — filter by status and source (LinkedIn, Referral, Company Website, Internshala, Naukri, Wellfound, Campus, Other), plus free-text search over company/role.
- **Sorting** — by date applied (newest/oldest), soonest follow-up, or company A–Z.
- **Stats dashboard** — total applications, in-pipeline count, interviews, offers, and response rate (% of applications that moved past `Applied`).
- **Follow-up reminders** — overdue follow-ups are flagged red, due-today / due-soon in amber (hidden for terminal states).
- **localStorage persistence** — data survives refresh and browser restarts, namespaced per user.
- **Demo data** — one click loads 5 sample applications to explore the UI.
- **Safe rendering** — all user input is HTML-escaped before rendering (XSS-safe), and external links open with `rel="noopener"`.

## Tech Stack

| Layer | Choice | Why |
|---|---|---|
| Markup / styling | HTML5 + modern CSS (custom properties, grid, gradients) | Zero dependencies, instant load |
| Logic | Vanilla JavaScript (ES6+) | Small enough that a framework would be overhead |
| Storage | `localStorage` (JSON) | Works offline, no server or auth needed for an MVP |
| Hosting | Any static host (GitHub Pages, Vercel, Netlify) | Single file deploys anywhere |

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
- In a backend version this maps directly to a DB `ENUM` / check constraint and a state-machine transition table, which prevents invalid jumps (e.g. `Rejected → Interview`) at the API layer.

### Per-user localStorage namespacing

Applications are stored under `applytrack_apps_<username>`, so multiple people can demo the app on the same browser without mixing data. This mirrors how a real multi-tenant app scopes rows by `user_id`.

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
3. **XSS safety** — User input is escaped before being injected into the DOM; I never interpolate raw strings into `innerHTML`.
4. **localStorage trade-offs** — Great for an offline MVP (no auth, no server cost), but it's per-browser, ~5 MB, and not shareable across devices. The upgrade path is a REST API + Postgres with a `user_id` foreign key and a status enum column — the data model here already matches that shape.
5. **What I'd build next** — Real auth (JWT/OAuth), backend sync, email/WhatsApp follow-up reminders, resume-version tracking per application, analytics (source-wise conversion funnel), and CSV export.

## Roadmap

- [ ] Backend API + database with real accounts
- [ ] Follow-up notifications
- [ ] Source-wise conversion analytics
- [ ] CSV / JSON export-import
- [ ] Drag-and-drop Kanban board view

## Author

**Vansh Kesar** — B.Tech AI, SRMIST · [GitHub](https://github.com/vanshkesar23)

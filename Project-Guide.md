# Boardwise Wiki

Welcome. This wiki is for **operational knowledge** — API contracts, runbooks, decisions, meeting notes, troubleshooting. Things you'd want a teammate to find at 11pm without messaging anyone.

For graded documents (SRS, SAS, Coding Standards, Testing Policy, User Manual, Brand Style Guide) see the [`/docs`](../tree/main/docs) folder in the repo. **Don't put graded artefacts on the wiki.**

---



---

## Quick links

### Live system
- **Frontend:** `<paste-frontend-url-once-deployed>`
- **Backend:** `<paste-backend-url-once-deployed>`
- **AI gateway:** `<paste-ai-url-once-deployed>`
- **Database:** MongoDB Atlas — `boardwise` cluster

### Working artefacts
- [Project board](<paste-project-board-url>)
- [`/docs/SRS.md`](../blob/main/docs/SRS.md) — Software Requirements Specification
- [`/docs/SAS.md`](../blob/main/docs/SAS.md) — Software Architecture Specification

### Wiki navigation
Add page links 

---

## The five rules (don't forget these)

1. **Vertical slices only.** Nothing is done until FE + BE are integrated and demoable.
2. **GitHub Projects is the single board.** No Trello, no parallel tracking.
3. **Daily written standup**, fixed format. Watch for the hidden-blocker words (*guess, waiting, wish, hopefully, try, still, busy*).
4. **Keep the date, cut scope.** Communicate before the deadline, never after.
5. **Small finishable daily tasks** so exams and the Palesa-out week don't break us.

---

## Conventions cheat sheet

Full details in [`CONVENTIONS.md`](will be uploaded to github soon). The 30-second version:

- **Branches:** `<stream>/<type>/<issue>-<short-desc>` → e.g. `fe/feature/42-listing-card`. Streams: `fe` `be` `int`. Types: `feature` `bug` `task` `chore` `docs`.
- **Commits:** Conventional Commits → `feat(marketplace): add create-listing endpoint`. Imperative mood, lowercase, no full stop.
- **Promotion flow:** `fe|be|int/...` → its stream branch (`frontend-dev` / `backend-dev` / `integration`) → `dev` → `main`. Never PR straight to `main`.
- **camelCase on the wire.** Always. Even from Python (Pydantic `alias_generator=to_camel`).
- **No verbs in API paths.** The HTTP method is the verb. `PATCH /api/marketplace/listings/{id}`, never `/update/`.

---

## Definition of Done

A slice is **Done** only when **all six** are true:

1. Code is merged via a reviewed PR (passed through "To Review").
2. Backend + frontend are integrated and working together — not in isolation.
3. It runs on the deployed environment, not just localhost.
4. Unit tests pass + build is green.
5. All acceptance criteria (Given/When/Then) on the issue are met.
6. Wiki updated if an API contract or setup step changed.

---

## Need help?

- **Stuck on a ticket:** raise it in the daily Discord standup as `🚧 Blocker`. Don't wait for Friday.
- **Don't know who owns something:** check the [Decision Log](./Decision-Log) or ask in `#general`.
- **Found a bug:** file an issue with the `type:bug` label.
- **Found a doc gap:** fix it. The wiki is yours to edit — that's the point.

---

*Page owner: Hayley · Last updated: 7 June 2026*

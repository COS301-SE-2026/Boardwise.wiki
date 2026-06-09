# Frontend

The Vue 3 + Nuxt frontend. Overview at the top, practical reference below. **Update this page whenever you discover a pattern, a gotcha, or a decision that a teammate would benefit from knowing.**

> Page owner: Hayley · Anyone can edit · Last updated: [7 June 2026]

---

## Overview

### What we're building
A Progressive Web App (PWA) for the South African board game community. The frontend talks to three backends via a Nuxt server route layer (BFF pattern), so the browser never calls Spring Boot or FastAPI directly.

### Stack
- **Framework:** Nuxt 3 (Vue 3, TypeScript, Composition API)
- **UI library:** Vuetify 3 — base components live in `components/Base*.vue`
- **State:** Pinia stores in `stores/`
- **API calls:** `services/*.ts` → Nuxt server route → backend
- **Build:** Vite (handled by Nuxt)

### Folder layout
```
frontend/
├── assets/
├── components/        Reusable UI components (PascalCase.vue)
│   └── ui/       Shared base components — USE THESE
|       └── Base*.vue   
│   └── features/       Shared base components — USE THESE
|       └── Specific page/
|           └── SpecialisedComponents.vue     Components specialised components
├── composables/        useXxx.ts shared logic
├── pages/              Nuxt routes (kebab-case.vue)
├── public/             Static assets
├── services/           API client functions (camelCase.ts)
├── tests/
├── app.vue
└── nuxt.config.ts
```

### How a request flows
```
Browser (page.vue)
  → composable (useListings.ts)
    → service (listingService.ts)
      → Nuxt server route (/server/api/listings.ts)
        → Spring Boot backend
```

The browser never calls the backend directly. This is deliberate — it gives us one place to attach the JWT, handle auth errors, and switch backends if we need to.

---

## Quick reference

### Setup
1. From repo root: `cd frontend`
2. `npm install`
3. Copy `.env.example` to `.env` (get values from Discord pinned message)
4. `npm run dev` — opens at `http://localhost:3000`

### Useful scripts
| Script | What it does |
|---|---|
| `npm run dev` | Local dev with hot reload |
| `npm run build` | Production build |
| `npm run lint` | ESLint check (run before pushing) |
| `npm run format` | Prettier auto-format |
| `npm run test` | Unit tests |

### Live URLs
- **Local:** http://localhost:3000
- **Deployed:** `<paste-frontend-url>`

---

## Naming conventions (the short version)

Full rules in [`CONVENTIONS.md`](Will add to github soon). The 30-second cheat:

| Thing | Convention | Example |
|---|---|---|
| Component file | `PascalCase.vue` | `ListingCard.vue` |
| Base/shared component | `Base` prefix | `BaseButton.vue` |
| Page (Nuxt route) | `kebab-case.vue` | `pages/marketplace/create.vue` |
| Composable | `useXxx.ts` | `useAuth.ts` |
| Service | `camelCase.ts` | `listingService.ts` |
| Store | `camelCase.ts` | `userStore.ts` |
| Variable / function | `camelCase` | `activeListings` |
| Class | `PascalCase` | `ListingClient` |
| Constant | `UPPER_SNAKE_CASE` | `MAX_UPLOAD_MB` |
| Boolean | `is`/`has`/`can` prefix | `isLoading`, `hasLock` |

---

## Component patterns (use these)

### Always use Base components when one exists
Pages that bypass `BaseButton`, `BaseModal`, `BaseCard` etc. are what made our UI inconsistent in Demo 1. **Before adding raw Vuetify directly, check if there's a Base wrapper.** If you need a new variant, extend the Base component — don't fork it inline.

### Page → Composable → Service
- **Pages** call composables, never services directly.
- **Composables** hold UI state, call services.
- **Services** do the API call and return data.

This three-layer pattern keeps pages focused on rendering and makes services swappable when we change endpoints.

### Loading + error states are non-negotiable
Every page that fetches data shows:
- A **loading state** (skeleton or spinner) while fetching.
- An **error state** with a retry option if the call fails.
- An **empty state** if the response is valid but has no data.

Blank screens on slow networks are a Demo 1 problem we're not repeating.

---

## Vuetify gotchas

_Add entries as you hit them. Each entry saves the next person an hour._

- _(Empty — first entry will be added by whoever hits the first Vuetify quirk during Sprint 1 cleanup.)_

---

## Page-level decisions

Anything page-specific that's not obvious from the code — why a page does X instead of Y.

- _(Empty — add as decisions are made.)_

---

## Talking to the backend

All API contracts live on the per-service pages — go to:
- [API — User Service](./API-User-Service) — auth, profile, friends, groups
- [API — Marketplace](./API-Marketplace) — listings (CRUD), browse, filters
- [API — Vault](./API-Vault) — rulebook upload, edit (MRSW lock), RAG

**Convention reminders that bite you in JS:**
- All JSON is `camelCase` over the wire — both directions.
- The HTTP method is the verb. There's no `/update/` or `/delete/` in any path.
- Auth: include `Authorization: Bearer <jwt>` from the user store on every non-public call.

---

## Style guide

The deployed brand style guide will live at `<frontend-url>/style-guide` once built (Sprint 3 deliverable per the [Sprint Plan](../blob/main/docs/SPRINT_PLAN.md)). All component visuals must match it. If they don't, that's a bug.

Until it's deployed, the [Brand Style Guide PDF in `/docs/`](../blob/main/docs/BRAND_STYLE_GUIDE.pdf) is the reference.

---

## Common frontend errors

See [Troubleshooting](./Troubleshooting) for fixes. Add a new entry every time you solve something non-obvious.

---

*Edit me. This page lives or dies on how often the FE team add real notes here.*

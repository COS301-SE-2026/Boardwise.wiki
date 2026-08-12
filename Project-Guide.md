# Boardwise Project Guide

This guide contains the operational knowledge required to understand, develop, test, deploy and maintain Boardwise.

The purpose of this guide is to make it possible for a team member to understand the project without needing to ask another team member for information that should already be documented.

---

# 1. Project Overview

## What is Boardwise?

Boardwise is a board-game platform combining:

- Rulebook/game information
- AI-assisted rule clarification
- Community functionality
- Events and social interaction
- Marketplace functionality

---

## Product Vision

Boardwise should help board-game players access information about their games, interact with their communities and resolve confusing rules.

The key AI use case is:

> A group of friends is playing a board game and encounters a confusing, ambiguous or disputed rule. Boardwise retrieves relevant rulebook information and helps explain the rule.

The AI should be grounded in the available rulebook information rather than functioning as an unrelated generic chatbot.

---

# 2. Team & Ownership

The team works using ownership of larger areas rather than assigning every technical task centrally.

The sprint plan defines the outcomes that must be achieved.

Each owner is responsible for identifying the GitHub Issues and implementation tasks required for their area.

### Current ownership

- **Karabo:** RAG / AI and Vault-related work
- **Bandile:** Marketplace-related work
- **Njabulo:** Remaining platform/backend work
- **Hayley:** Team leadership, majority of design and frontend work
- **Palesa:** Frontend support, accessibility and UI support

Ownership does not remove the need for collaboration.

A feature is only considered complete when it is integrated with the rest of the system.

---

# 3. Development Workflow

## Standard workflow

```text
GitHub Issue
     ↓
Branch
     ↓
Development
     ↓
Pull Request
     ↓
Code Review
     ↓
CI
     ↓
Merge
     ↓
Deploy
     ↓
Verify

````md
# 4. GitHub Issues

Individual implementation work should be represented by GitHub Issues.

A good issue should explain:

- What needs to be done
- Why it is needed
- Acceptance criteria
- Dependencies
- Relevant technical information

Use acceptance criteria that can be verified.

Where useful:

```text
Given ...
When ...
Then ...
````

---

# 5. Branching

Use the project's established branch naming convention:

```text
<stream>/<type>/<issue>-<short-description>
```

Examples:

```text
fe/feature/42-listing-card
be/bug/57-fix-login
int/task/63-integrate-events
```

Streams:

* `fe` — Frontend
* `be` — Backend
* `int` — Integration

Types:

* `feature`
* `bug`
* `task`
* `chore`
* `docs`

---

# 6. Commits

Use Conventional Commits.

Example:

```text
feat(marketplace): add create-listing endpoint
```

Commit guidelines:

* Use imperative mood
* Use lowercase
* Do not add a full stop

---

# 7. Pull Requests

Pull Requests should:

* Reference the relevant Issue
* Clearly explain the change
* Be reviewed before merging
* Pass CI
* Avoid unrelated changes
* Include relevant testing information

Do not merge unfinished work simply because the code compiles.

---

# 8. Frontend

## Frontend Overview

The frontend is built using the project's current Vue/Nuxt/Vuetify-based structure.

Frontend documentation should cover:

* Page structure
* Components
* Base components
* Feature components
* Composables
* Services
* State management
* Routing
* Styling
* Responsive behaviour

---

## Frontend Principles

### Reuse components

Use existing base components where appropriate instead of creating duplicate UI implementations.

### Responsive design

Boardwise is being developed with a strong mobile-first requirement.

Every new feature should be checked at:

* Mobile
* Tablet
* Desktop

### Accessibility

Accessibility should be considered during implementation rather than added at the end.

Check:

* Keyboard interaction
* Focus states
* Labels
* Semantic structure
* Contrast
* Error states
* Screen-reader usability

---

# 9. Backend & APIs

Boardwise uses separate service/API areas.

Current documented API areas include:

* Marketplace
* User Service
* Vault

The detailed API contracts should be maintained here and kept synchronized with the actual implementation.

---

# 10. API Conventions

## HTTP Methods

Use HTTP methods to communicate the operation.

Examples:

```text
GET     → retrieve
POST    → create
PATCH   → modify
DELETE  → remove
```

---

## API Paths

Do not put verbs in API paths.

Correct:

```text
PATCH /api/marketplace/listings/{id}
```

Incorrect:

```text
PATCH /api/marketplace/update/{id}
```

The HTTP method already communicates the operation.

---

## JSON Naming

Use:

```text
camelCase
```

on the wire.

This applies consistently between services and clients.

---

# 11. Marketplace API

The Marketplace API documentation should contain the current implementation details for:

* Listing creation
* Listing retrieval
* Listing updates
* Listing deletion
* Listing browsing
* Search/filter functionality
* Authentication
* Validation
* Error responses

Use the existing Marketplace API documentation as the source of truth for exact endpoint paths, request bodies and responses.

---

# 12. User Service API

The User Service documentation should contain the current implementation details for:

* User-related operations
* Authentication
* User information
* Relevant permissions
* Error handling

Use the existing User Service API documentation as the source of truth for exact endpoints and schemas.

---

# 13. Vault API

The Vault documentation should contain the current implementation details for:

* Rulebook operations
* Rulebook storage/retrieval
* Rulebook management
* Versioning where applicable
* Permissions
* Integration with RAG

Use the existing Vault API documentation as the source of truth for exact endpoints and schemas.

---

# 14. RAG / AI

## Purpose

RAG is part of the main Boardwise system.

Its purpose is to help users resolve confusing or disputed board-game rules.

---

## Intended Flow

```text
User asks about a rule
        ↓
Relevant rulebook is identified
        ↓
Relevant rulebook information is retrieved
        ↓
Retrieved information is supplied to the AI
        ↓
AI explains the rule
        ↓
User uses explanation to resolve the dispute
```

---

## Important Principle

The AI should answer using the relevant rulebook information.

The goal is not simply:

> "Ask an AI chatbot."

The goal is:

> "Use Boardwise to understand what the actual game rules say."

---

## RAG Documentation

Document here:

* RAG architecture
* Retrieval process
* Rulebook ingestion
* Chunking/indexing where applicable
* Retrieval
* AI response generation
* Error/no-result handling
* API integration
* Testing
* Deployment

---

# 15. Architecture

The architecture documentation should explain:

* Major services
* Frontend
* Backend
* Database
* RAG/AI
* External services
* Communication between services
* Authentication
* Deployment

Formal architecture diagrams remain in the SAS where required.

The Wiki should explain the architecture operationally.

---

# 16. Deployment

## Deployment Runbook

Document the current process for:

1. Preparing a release
2. Running tests
3. Building the application
4. Deploying
5. Verifying production
6. Rolling back/recovering if necessary

---

## Production Verification

After deployment verify:

* Frontend loads
* Authentication works
* Backend responds
* Database connectivity works
* RAG works
* Vault works
* Marketplace works
* Community functionality works
* PWA works
* No major console/runtime errors exist

---

# 17. PWA

PWA is a client requirement for Demo 3.

The project should document:

* Manifest
* Icons
* Service worker
* Caching
* Offline behaviour
* Installation
* Production requirements
* Device testing

The PWA must be tested on an actual device rather than only in a desktop browser.

---

# 18. Testing

Testing should occur throughout development.

## Unit Testing

Test individual functions/components/services where appropriate.

## Integration Testing

Test communication between components/services.

## E2E Testing

Test critical user journeys from the user's perspective.

Examples include:

* Authentication
* Core rulebook journey
* RAG rule clarification
* Marketplace journey
* Community/event journey

---

# 19. CI

CI should verify the project automatically.

Where configured, CI should perform:

* Linting
* Build
* Tests
* Other required checks

A Pull Request should not be considered ready when CI is failing.

---

# 20. NFR Testing

Non-functional requirements need measurable evidence.

For each relevant NFR document:

* Requirement
* Measurement
* Test
* Target
* Actual result
* Evidence

The NFR traceability matrix should connect:

```text
NFR
 ↓
Architecture
 ↓
Implementation
 ↓
Test
 ↓
Evidence
```

---

# 21. Troubleshooting

Use this section for recurring problems that teammates should not have to rediscover.

Examples:

## Frontend won't start

Document:

* Error
* Cause
* Fix
* Verification

## API unavailable

Document:

* Symptoms
* Relevant service
* Checks
* Fix

## Deployment failure

Document:

* Deployment stage
* Error
* Recovery procedure

## Authentication problem

Document:

* Symptoms
* Relevant service
* Configuration
* Fix

---

# 22. Decision Log

Important decisions should be recorded so the team knows:

* What was decided
* Why it was decided
* What alternatives were considered
* When the decision was made
* Who was involved

Example:

```text
## Decision: <title>

Date:
Status:

### Decision

<What was decided>

### Reason

<Why>

### Alternatives considered

<Alternatives>

### Impact

<What this affects>
```

Do not record every small implementation choice.

Record decisions that future team members may question or need to understand.

---

# 23. Formal Documentation

Formal graded documentation remains in `/docs`.

Relevant documents include:

* SRS
* SAS
* Coding Standards
* Testing Policy
* User Manual
* Brand Style Guide

The Wiki should link to these documents rather than becoming a duplicate copy of them.

---

# 24. Definition of Done

A piece of work is Done when:

* Acceptance criteria are met
* Frontend/backend integration works where applicable
* Relevant tests pass
* Code has been reviewed
* CI passes
* Deployed environment works
* Accessibility has been considered
* Relevant documentation is updated

---

# 25. Documentation Rule

Documentation is part of development.

If implementation changes something documented here:

> Update the documentation as part of the same piece of work.

Examples:

* New API → update API documentation
* Changed API response → update contract
* New deployment procedure → update Deployment Runbook
* Important decision → update Decision Log
* New sprint → update Continuous Sprint Planning
* Changed frontend architecture → update Frontend section
* New troubleshooting issue → add it to Troubleshooting

---

*Page owner: Hayley*
*Last updated: 12 August 2026*
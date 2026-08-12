# Boardwise Wiki

Welcome to the **Boardwise Wiki**.

This Wiki is the team's operational knowledge base for understanding, developing, testing, deploying and maintaining Boardwise.

For formally graded project documents, see the `/docs` folder in the repository.

---

# Current Status

## Demo 3

**Development period:** 12 August – 4 September 2026  
**Demo:** 4 September 2026

We are currently preparing for Demo 3 following Demo 2.

Our Demo 2 result was **62%**, which means the core system was demonstrated successfully but there are significant areas that need improvement before the next demo.

The goal of this sprint is not simply to add more features.

The goal is to make Boardwise:

> **Complete → Integrated → Tested → Accessible → Installable → Polished → Documented → Demo-ready**

---

# Demo 3 Goal

Deliver a complete, stable and polished Boardwise system that satisfies the client's priorities and demonstrates the value of the platform clearly.

The major priorities are:

- Core system completion
- RAG / AI rule resolution
- PWA
- Accessibility
- Vault
- Marketplace
- Authentication
- Testing and CI
- NFR testing and traceability
- Product polish
- Documentation
- Demo preparation

---

# Boardwise Product Vision

Boardwise is a platform designed to bring board-game information, rulebooks, community features, AI assistance and marketplace functionality together in one place.

The central AI use case is:

> A group of friends is playing a board game and encounters a confusing, ambiguous or disputed rule. Instead of manually searching through the rulebook, they can ask Boardwise to explain the rule using the relevant rulebook information.

The AI should help users understand the rule rather than simply acting as a generic chatbot.

---

# Current P0 Priorities

These are the areas that must be addressed before Demo 3.

### Core System
- Complete all five required core use cases
- Resolve remaining Demo 2 gaps
- Complete frontend/backend integration
- Stabilise authentication
- Ensure functionality works on the deployed system

### RAG
- Implement rulebook retrieval
- Explain confusing or disputed rules
- Ground explanations in relevant rulebook information
- Handle cases where information cannot be found
- Demonstrate a realistic rule dispute

### PWA
- Make Boardwise installable
- Implement manifest
- Implement service worker
- Configure icons
- Test installation
- Test on mobile devices
- Verify production behaviour

### Accessibility
- Keyboard navigation
- Focus states
- Accessible forms
- Semantic HTML
- Colour contrast
- Accessible errors and dialogs
- Mobile accessibility
- Accessibility testing/evidence

### Quality
- Unit testing
- Integration testing
- E2E testing
- CI/CD
- NFR testing
- NFR traceability
- Service contracts

### Product
- Polish landing page
- Polish Help Menu
- Update Brand Style Guide
- Improve responsive/mobile experience

### Documentation
- README
- Wiki
- SRS
- SAS
- User Manual
- Testing documentation
- Brand Style Guide

---

# Quick Navigation

## Planning

**[Continuous Sprint Planning](Continuous-Sprint-Planning)**

Current sprint priorities, milestones, Definition of Done and sprint history.

## Project Information

**[Project Guide](Project-Guide)**

Development workflow, architecture, APIs, frontend, testing, deployment, RAG and troubleshooting information.

---

# Live System

- **Frontend:** `<production frontend URL>`
- **Backend:** `<production backend URL>`
- **AI / RAG:** `<production AI/RAG URL if applicable>`
- **Database:** `<production database information>`

Update these links once the final production URLs are confirmed.

---

# Graded Documentation

Formal graded documents are maintained in the repository's `/docs` folder.

These include:

- Software Requirements Specification (SRS)
- Software Architecture Specification (SAS)
- Coding Standards Document
- Testing Policy Document
- User Manual
- Brand Style Guide
- Other required project documentation

The Wiki provides operational guidance and links to these documents rather than replacing them.

---

# GitHub

- **Repository:** `<GitHub repository URL>`
- **Project Board:** `<GitHub Project URL>`
- **Issues:** `<GitHub Issues URL>`

GitHub Projects is the team's source of truth for individual tasks.

---

# Team

Boardwise is developed as a team project.

Each team member is responsible for determining and managing the implementation tasks required for their assigned area.

The sprint plan defines **what must be achieved**.

GitHub Issues define **the individual tasks required to achieve it**.

---

# Team Principles

### 1. Vertical slices

A feature is not finished when it works in isolation.

It must work as part of the actual application.

### 2. GitHub is the source of truth

Individual tasks should be tracked through GitHub Issues and the Project board.

### 3. Communicate blockers early

Do not wait until the deadline to report a blocker.

### 4. Keep the date, cut scope

If something threatens the deadline, communicate early and prioritise P0 work.

### 5. Document as you work

Documentation should be updated when the relevant implementation changes.

---

# Definition of Done

A feature is considered Done when:

1. Acceptance criteria are met.
2. Frontend/backend integration works where applicable.
3. Relevant tests pass.
4. Code has been reviewed.
5. CI passes.
6. The deployed environment works.
7. Accessibility has been considered where applicable.
8. Relevant documentation has been updated.

---

*Page owner: Hayley*  
*Last updated: 12 August 2026*
# Boardwise Continuous Sprint Planning

This is the team's continuous sprint planning document.

It records:

- The current sprint
- Sprint goals
- Required outcomes
- Priorities
- Milestones
- Definition of Done
- Sprint history

The sprint plan defines **what the team needs to achieve**.

Individual team members decide how to break their area into GitHub Issues and implementation tasks.

GitHub Projects remains the source of truth for individual work.

---

# Current Sprint — Demo 3

**Dates:** 12 August – 4 September 2026  
**Demo:** 4 September 2026

## Sprint Goal

> Deliver a complete, stable, accessible, installable and polished Boardwise system for Demo 3.

### Sprint Focus

**Complete → Integrate → Test → Polish → Document → Rehearse**

---

# P0 — Must Be Completed

## 1. Core System

- [ ] All five required core use cases are complete
- [ ] Remaining Demo 2 gaps are resolved
- [ ] No major core functionality remains mocked or incomplete
- [ ] Frontend and backend are integrated
- [ ] Authentication is stable
- [ ] Core functionality works on the deployed system
- [ ] Major bugs affecting core user journeys are resolved

---

# 2. RAG / AI Rule Resolution

RAG is part of the **main core system**.

The client's intended use case is rule clarification.

### Required user experience

A group of friends encounters a confusing, ambiguous or disputed board-game rule.

The user asks Boardwise about the rule.

Boardwise retrieves relevant rulebook information and provides an explanation that helps the group understand the rule.

### Required outcomes

- [ ] RAG is implemented
- [ ] Relevant rulebook information can be retrieved
- [ ] AI explains rules using the relevant information
- [ ] The system handles questions where sufficient information cannot be found
- [ ] RAG is integrated into Boardwise
- [ ] RAG works in the deployed environment
- [ ] RAG is tested
- [ ] A realistic rule-dispute scenario can be demonstrated

---

# 3. Vault

The Vault must be stable and integrated with the rest of the system.

### Required outcomes

- [ ] Required rulebook functionality is complete
- [ ] Rulebook storage/retrieval works
- [ ] Required editing/versioning functionality works
- [ ] Required permissions work
- [ ] Vault integrates with other services
- [ ] Vault works on the deployed environment
- [ ] Vault is tested

---

# 4. Marketplace

The Marketplace must be stable enough to demonstrate as part of the complete Boardwise platform.

### Required outcomes

- [ ] Listing functionality is complete
- [ ] Users can browse listings
- [ ] Required search/filter functionality works
- [ ] Required listing management works
- [ ] Validation works
- [ ] Permissions work
- [ ] Images/media work correctly
- [ ] Marketplace is responsive
- [ ] Marketplace works on the deployed environment
- [ ] Marketplace is tested

---

# 5. Remaining Platform Functionality

All remaining required functionality must be reviewed and brought to a stable state.

This includes applicable functionality such as:

- [ ] Authentication
- [ ] Community
- [ ] Events
- [ ] Invitations
- [ ] Friends/groups/chat
- [ ] AI Game Architect
- [ ] Other required functionality identified during the Demo 2 review

The responsible owner should determine the specific implementation tasks.

---

# 6. Accessibility

Accessibility is a **client requirement**.

### Required outcomes

- [ ] Keyboard navigation works
- [ ] Focus states are visible
- [ ] Forms are accessible
- [ ] Interactive elements have appropriate accessible names
- [ ] Semantic HTML is used appropriately
- [ ] Colour contrast is checked
- [ ] Images have appropriate alternative text
- [ ] Error states are accessible
- [ ] Dialogues/components are accessible
- [ ] Mobile accessibility is checked
- [ ] Accessibility testing/evidence is available

---

# 7. PWA

PWA is a **client requirement** and must be completed for Demo 3.

### Required outcomes

- [ ] Web App Manifest
- [ ] App icons
- [ ] Service worker
- [ ] Installability
- [ ] Appropriate caching/offline behaviour
- [ ] Production configuration
- [ ] Tested on a real device
- [ ] Mobile experience is polished
- [ ] PWA is ready to demonstrate

---

# 8. Testing & CI

## Automated Testing

- [ ] Unit tests
- [ ] Integration tests
- [ ] E2E tests for critical user journeys
- [ ] Critical regressions fixed

## CI/CD

- [ ] CI pipeline is stable
- [ ] Tests run automatically
- [ ] Builds succeed
- [ ] Deployment process is reliable
- [ ] Production deployment is verified

---

# 9. Service Contracts

Relevant services should have clear contracts documenting:

- [ ] Endpoint
- [ ] HTTP method
- [ ] Authentication requirements
- [ ] Request parameters
- [ ] Request body
- [ ] Response structure
- [ ] Success responses
- [ ] Error responses
- [ ] Examples

Each service owner is responsible for keeping their contract current.

---

# 10. NFR Testing & Traceability

NFRs should be supported by evidence.

The process should be:

**Requirement → Measurement → Test → Target → Actual Result → Evidence**

### Required outcomes

- [ ] NFRs reviewed
- [ ] NFRs updated where necessary
- [ ] NFR tests implemented
- [ ] Results recorded
- [ ] Evidence collected
- [ ] NFR traceability completed
- [ ] NFRs connected to relevant architecture decisions
- [ ] NFRs connected to relevant tests

---

# 11. Product Polish

## Landing Page

- [ ] Professional first impression
- [ ] Clear Boardwise value proposition
- [ ] Consistent branding
- [ ] Clear navigation
- [ ] Responsive
- [ ] Accessible
- [ ] Final content checked

## Help Menu

- [ ] Clear navigation
- [ ] Useful help content
- [ ] Consistent styling
- [ ] Responsive
- [ ] Accessible
- [ ] No unfinished/placeholder sections

## Brand Style Guide

- [ ] Logo system updated
- [ ] Colours updated
- [ ] Typography updated
- [ ] Components updated
- [ ] Current UI examples
- [ ] Accessibility considerations
- [ ] Outdated content removed

---

# 12. Documentation

## README

- [ ] Project overview
- [ ] Purpose/value proposition
- [ ] Features
- [ ] Technology stack
- [ ] Architecture overview
- [ ] Setup
- [ ] Deployment
- [ ] Testing
- [ ] PWA
- [ ] Accessibility
- [ ] RAG
- [ ] Documentation links

## Wiki

- [ ] Home updated
- [ ] Continuous Sprint Planning updated
- [ ] Project Guide updated
- [ ] API information current
- [ ] Deployment information current
- [ ] Troubleshooting information current

## Graded Documentation

- [ ] SRS updated
- [ ] SAS updated
- [ ] Testing Policy updated
- [ ] User Manual updated
- [ ] Brand Style Guide updated
- [ ] Other required documents reviewed

---

# 13. Demo Preparation

The demo should tell one coherent user story.

## Central Demo Story

> A group of friends is playing a board game. They encounter a confusing or disputed rule. Boardwise provides access to the relevant rulebook information and allows them to ask the AI for an explanation.

### Demo readiness

- [ ] Demo story completed
- [ ] Demo script completed
- [ ] All presenters know their sections
- [ ] Transitions practised
- [ ] Q&A prepared
- [ ] Full rehearsal completed
- [ ] Production environment verified

---

# Sprint Timeline

## Week 1 — Audit & Recovery

**12–16 August**

### Focus

- Audit Demo 2
- Identify gaps
- Create GitHub Issues
- Confirm ownership
- Prioritise P0 work
- Begin core functionality
- Begin RAG
- Begin accessibility
- Begin PWA
- Begin documentation recovery

### Exit Condition

Every P0 outcome has:

- An owner
- GitHub issue(s)
- Priority
- Known dependencies
- Clear acceptance criteria

---

# Week 2 — Core Completion & Integration

**17–23 August**

### Focus

- Core system
- RAG
- Vault
- Marketplace
- Authentication
- Remaining platform functionality
- Frontend/backend integration
- Testing
- CI/CD
- Accessibility
- PWA

### Exit Condition

The deployed system is functionally complete enough to begin serious QA.

---

# Week 3 — Quality, Polish & Documentation

**24–30 August**

### Focus

- Accessibility completion
- PWA completion
- NFR testing
- Service contracts
- Testing
- Landing page
- Help Menu
- Brand Style Guide
- README
- Wiki
- SRS
- SAS
- User Manual
- Demo script

### Exit Condition

The product is Demo 3 ready.

The team should be fixing problems rather than building major new functionality.

---

# Final Demo Week

## 31 August — Feature Freeze

After feature freeze, only work on:

- Bug fixes
- Testing
- Accessibility fixes
- Deployment fixes
- Documentation
- Critical UX fixes
- Demo preparation

Avoid:

- Major new features
- Large refactors
- New architecture
- Risky database changes

---

## 1 September — Full Rehearsal

Run the complete demo from beginning to end.

Check:

- Timing
- Transitions
- Presenters
- User story
- Technical reliability
- Q&A

---

## 2 September — Failure Testing

Test important failure scenarios:

- [ ] AI unavailable
- [ ] Backend unavailable
- [ ] Authentication failure
- [ ] Empty data
- [ ] Invalid input
- [ ] Slow connection
- [ ] Mobile device
- [ ] PWA installation

---

## 3 September — Production Verification

- [ ] Production application works
- [ ] Main branch is clean
- [ ] CI is green
- [ ] Authentication works
- [ ] Vault works
- [ ] RAG works
- [ ] Marketplace works
- [ ] Community/events work
- [ ] PWA works
- [ ] Accessibility checks passed
- [ ] No exposed secrets
- [ ] Documentation is current

---

# Definition of Done

A feature is Done when:

1. Acceptance criteria are met.
2. Frontend/backend integration works where applicable.
3. Relevant tests pass.
4. Code has been reviewed.
5. CI passes.
6. The deployed environment works.
7. Accessibility has been considered.
8. Relevant documentation is updated.

---

# Sprint Ownership

The sprint plan defines **what needs to be achieved**.

The responsible team member decides:

- What technical tasks are required
- How those tasks should be divided into GitHub Issues
- What dependencies exist
- What testing is required
- What documentation needs updating

The GitHub Project remains the source of truth for individual tasks.

---

# Sprint History

Previous sprint planning should be retained below this section.

## Demo 2

## This sprint

- **Sprint:** 1 — Pre-Recess Reset
- **Dates:** Mon 25 May → Sun 13 Jun 2026
- **Goal:** Close Demo 1 gaps. Deploy the system to a public URL. Get the conventions, CI, and project board enforced automatically so the rest of the year can run on rails.
- **Next demo:** Demo 2 — Fri 31 Jul 2026 (in person at IT 4-66)

## This sprint's focus

| Stream | Working on |
|---|---|
| **Frontend** | Integrating the Demo 1 community/chat pages that weren't wired up. Finish any frontend and integration still needed |
| **Backend** | Fixing the two route inconsistencies (PATCH/DELETE listings); deploying to free-tier |
| **DevOps** | CI pipeline with lint + build + test on every PR; branch protection |
| **Docs** | SRS refresh; SAS skeleton; CONVENTIONS.md finalised |

## Sprint 1 — Pre-Recess Reset

**25 May – 13 June 2026**

Original goal:

> Close Demo 1 gaps, deploy the system to a public URL, and establish development conventions, CI and project-board processes.

This section is retained as project history.
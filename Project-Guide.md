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
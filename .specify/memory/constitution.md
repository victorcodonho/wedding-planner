<!--
SYNC IMPACT REPORT
==================
Version Update: INITIAL → 1.0.0 (NEW - First Constitution)
Bump Rationale: Initial establishment of governance framework with 5 core principles

New Principles Established:
  ✅ I. Clean Code & Readability
  ✅ II. Separation of Concerns (Front-end & Back-end)
  ✅ III. Test-Driven Development (TDD)
  ✅ IV. Simplicity & YAGNI
  ✅ V. Clear Documentation & Contracts

Sections Added:
  ✅ Architecture & Separation (front-end/back-end structure)
  ✅ Development Workflow (5-step process aligned to TDD + spec-driven)
  ✅ Governance (amendment rules, versionning policy, compliance)

Templates Validation Status:
  ✅ plan-template.md - Already includes "Constitution Check" gate; verified alignment
  ✅ spec-template.md - User scenarios + requirements sections align with documentation principle
  ✅ tasks-template.md - Test-First pattern matches TDD principle; "Write tests FIRST" instruction present

Follow-up Actions:
  ℹ️ Optional: Create DEVELOPMENT.md in repository root for runtime guidance on day-to-day workflow
  ℹ️ Optional: Add code style guides (.eslintrc, prettier config) for front-end/back-end consistency
  ℹ️ Consider: Add PR template to enforce Constitution Check gate in code review process

No TODOs - all placeholder tokens resolved.
Date: 2026-03-29
-->

# Wedding Planner Constitution

## Core Principles

### I. Clean Code & Readability

Every line of code MUST be readable, self-explanatory, and maintainable. Naming conventions
are strict: meaningful variable/function/class names (no abbreviations unless universally
understood), consistent formatting, and maximum cyclomatic complexity enforced. Comments
explain WHY, not WHAT. Code is for humans first, machines second.

### II. Separation of Concerns (Front-end & Back-end)

Front-end (wedding-planner-web) and back-end (wedding-planner-api) are strictly separated.
Front-end communicates exclusively via REST/API contracts; back-end contains no UI logic.
Each component follows single responsibility: presentation logic in UI, business logic in API,
data models shared only via documented contracts. No cross-cutting concerns between layers.

### III. Test-Driven Development (TDD)

Unit tests written BEFORE implementation. All business logic in the back-end is covered by
unit tests (minimum 80% coverage target). Front-end UI components have integration tests
verifying API contracts. Failed test → implementation → green test cycle MUST be followed.
Testing is non-negotiable; untested code is unfinished code.

### IV. Simplicity & YAGNI

Start simple; don't build features until required. No premature abstractions, over-engineering,
or speculative features. Prefer straightforward code over clever tricks. Keep projects small and
focused. For a wedding planner at this stage: features must directly serve core planning needs.

### V. Clear Documentation & Contracts

API contracts (request/response schemas) MUST be documented; back-end service contracts
explicitly defined. README files in each folder (front-end, back-end) explain setup, architecture,
and how to run tests. Complex business logic includes decision documents. Documentation lives
with code (not external wikis).

## Architecture & Separation

**Front-end (wedding-planner-web)**

- React/Vue/Svelte components consuming REST API
- State management for UI only; no business logic
- E2E integration tests verifying API contract compliance

**Back-end (wedding-planner-api)**

- RESTful API exposing documented contracts
- All business logic and data access centralized
- Unit tests for all service layers; integration tests for API endpoints

## Development Workflow

1. **Feature Request**: Issue created with acceptance criteria aligned to core principles
2. **Spec Writing**: Feature discussed for compliance with clean code & simplicity rules
3. **Test-First Design**: Tests written before code; back-end MUST include unit + API tests
4. **Code Review**: Reviews verify readability, test coverage, and principle compliance
5. **Merge**: Only after tests pass and reviewer approves

## Governance

This Constitution supersedes all other development practices. Principles apply equally to
front-end and back-end projects. Amendments MUST include rationale, impact analysis, and
migration plan. Versioning follows semantic versioning: MAJOR (principle removals/redefinitions),
MINOR (new principles/guidance), PATCH (clarifications/fixes).

All pull requests MUST verify compliance before merge. If principle conflicts arise during
development, escalate for immediate clarification.

**Version**: 1.0.0 | **Ratified**: 2026-03-29 | **Last Amended**: 2026-03-29

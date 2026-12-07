# Architecture Decision Records

## ADR-001: Monorepo

**Decision:** Keep web, API, AI service, and shared TypeScript packages in one repository.

**Reason:** Shared contracts and coordinated changes are important during the initial product build. pnpm workspaces keep JavaScript dependencies manageable.

## ADR-002: Modular API plus separate AI service

**Decision:** Build the main application as a modular Express API and keep PDF/AI processing in FastAPI.

**Reason:** Business workflows remain straightforward while Python's document/AI ecosystem is isolated behind a service boundary.

## ADR-003: Admin approval before publication

**Decision:** AI output is always draft content until reviewed and approved by an authorized creator.

**Reason:** Generated questions can be ambiguous, incorrect, duplicated, or unsupported by the uploaded material.

## ADR-004: Immutable exam attempt snapshots

**Decision:** Persist question and option ordering for each attempt.

**Reason:** A refresh or reconnect must never change the mapping between displayed options and saved answers.

## ADR-005: Server-authoritative assessment

**Decision:** Server owns timing, eligibility, answer persistence, submission, and grading.

**Reason:** Client-side controls can be modified and must not be trusted for exam integrity.

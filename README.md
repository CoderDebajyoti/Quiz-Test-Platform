# QuizForge

AI-powered quiz and examination management platform.

QuizForge helps educators and institutions create question banks from PDF learning material, review AI-generated multiple-choice questions, publish randomized examinations, and evaluate student attempts. Individual creators can also build and share quizzes.

## Product scope

- **AI-assisted question generation:** Upload a PDF, extract its content, generate a configured number of MCQs, validate them, and review them before approval.
- **Multi-audience access:** Institutions, teachers, independent creators, and students use one identity system with role- and organization-scoped permissions.
- **Examination engine:** Stable per-attempt question and option randomization, server-authoritative timing, autosaved answers, question navigation, review marking, and automatic grading.
- **Admin exports:** Approved answer keys, student question papers, and result reports.

## Architecture

This repository is a pnpm monorepo with a modular Node.js API and a separate Python AI service.

| Application | Responsibility | Stack |
| --- | --- | --- |
| `apps/web` | Admin, student, and platform UI | React, TypeScript, Vite |
| `apps/api` | Authentication, organizations, question banks, exams, attempts, grading | Node.js, Express, TypeScript, Prisma |
| `apps/ai-service` | PDF extraction, chunking, question generation, validation | Python, FastAPI |
| `packages/*` | Shared contracts and validation | TypeScript |
| PostgreSQL | Persistent application data | PostgreSQL |
| Redis | Background job queue | Redis / BullMQ |
| Object storage | Private source PDFs and generated artifacts | S3-compatible storage |

## Repository layout

```text
apps/
  web/                  React frontend
  api/                  Express API
  ai-service/           FastAPI document and AI service
packages/
  shared-types/         Shared TypeScript types
  validation/           Shared validation contracts
  api-contracts/        API request/response contracts
prisma/                 Prisma schema, migrations, seed
infrastructure/         Docker and deployment configuration
docs/                   Architecture, database, API, development docs
scripts/                Local development utilities
```

## Prerequisites

- Node.js 22 LTS
- pnpm 9+
- Python 3.11+
- Docker Desktop with Docker Compose
- Git

## Getting started

The repository foundation is being established first. Application modules will be implemented incrementally.

1. Clone the repository.
2. Copy `.env.example` to `.env` and set local values.
3. Install JavaScript dependencies with `pnpm install`.
4. Start PostgreSQL and Redis using `docker compose up -d`.
5. Follow the app-specific README files as the applications are implemented.

No production secrets belong in Git. Never commit `.env`, API keys, database credentials, uploaded PDFs, or generated private answer keys.

## Key engineering rules

1. **Answer-key isolation:** Correct answers must never be returned by student-facing APIs.
2. **Attempt snapshots:** On exam start, persist the selected questions, their order, and option mapping. Refreshes must not reshuffle an attempt.
3. **Server authority:** The server controls start/end times, attempt limits, submission state, and grading.
4. **Reliable autosave:** Answer writes are idempotent and recoverable after network interruption.
5. **Tenant isolation:** Every organization-scoped request must verify membership and resource ownership on the server.
6. **AI output validation:** Validate structured output, exact requested question counts, option correctness, source relevance, and duplicates. Admin approval is required before publication.
7. **Immutable published attempts:** Changes to a question bank must not mutate published exam snapshots or existing attempts.

## Development status

**Current milestone:** Repository foundation and architecture documentation.

See [docs/DEVELOPMENT_ROADMAP.md](docs/DEVELOPMENT_ROADMAP.md) for the staged build plan.

## License

See [LICENSE](LICENSE). Review the selected license before distributing or deploying the project.

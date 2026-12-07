# QuizForge Development Roadmap

## Milestone 0 — Foundation
- [x] Define monorepo layout and architecture.
- [x] Add workspace scripts and TypeScript defaults.
- [x] Add local PostgreSQL and Redis Compose services.
- [ ] Scaffold web, API, and AI service packages.
- [ ] Verify clean install and local service health.

## Milestone 1 — Identity and tenancy
- [ ] Registration, login, logout, refresh, email verification, password reset.
- [ ] Secure cookie/session design, CSRF protection, rate limiting.
- [ ] Platform roles and organization membership roles.
- [ ] Organization creation, invitations, and tenant isolation tests.

## Milestone 2 — PDF and AI question banks
- [ ] Private PDF upload and validation.
- [ ] Background extraction jobs and page-aware text representation.
- [ ] OCR fallback for scanned PDFs.
- [ ] Configurable exact-count structured question generation.
- [ ] Schema, source-grounding, option, answer, and duplicate validation.
- [ ] Draft question editor and mandatory creator approval.

## Milestone 3 — Exam authoring and publication
- [ ] Exam configuration: duration, schedule, marks, negative marking, attempts.
- [ ] Select from approved banks and create immutable published version.
- [ ] Generate admin answer key and student paper from the same version.
- [ ] Access link/code and participant eligibility.

## Milestone 4 — Student exam engine
- [ ] Transactional attempt creation and per-attempt randomization.
- [ ] Persist question order and option mapping; never reshuffle on refresh.
- [ ] Student-safe question API without correct-answer fields.
- [ ] Timer, question palette, visit/answer/review states.
- [ ] Idempotent autosave, reconnection recovery, and submission.
- [ ] Full-screen UX and best-effort focus/visibility event logging.

## Milestone 5 — Grading and reporting
- [ ] Server-side objective grading and negative marking.
- [ ] Configurable result release and explanations.
- [ ] Student results, exam analytics, CSV export.

## Milestone 6 — Hardening and public release
- [ ] Unit, integration, authorization, concurrency, and browser E2E tests.
- [ ] Upload malware scanning, storage access controls, and quotas.
- [ ] Observability, audit logs, backups, and restore test.
- [ ] CI/CD, production secrets, domain, HTTPS, and load testing.

## Release gate

Do not call the MVP production-ready until tenant-isolation tests pass, no student endpoint leaks answer keys, an attempt survives refresh/network loss, concurrent starts do not exceed attempt limits, and submission/grading are idempotent.

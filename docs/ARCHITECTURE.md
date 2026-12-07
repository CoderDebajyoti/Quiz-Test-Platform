# QuizForge Architecture

## Architectural style

Use a modular monolith for the primary TypeScript API and a separate Python service for document extraction and AI generation. This keeps deployment and domain boundaries understandable without premature microservices.

## Runtime components

- **Web:** React + TypeScript + Vite. Presents platform-admin, organization-admin/teacher, individual-creator, and student experiences.
- **API:** Express + TypeScript. Owns authentication, authorization, organizations, question banks, exams, attempts, grading, exports, and audit events.
- **AI service:** FastAPI. Performs PDF text extraction, OCR fallback where appropriate, chunking, LLM requests, structured parsing, and content validation.
- **PostgreSQL:** Source of truth for identities, organization membership, document metadata, question banks, examinations, attempts, answers, and results.
- **Redis/BullMQ:** Background processing for PDF extraction, AI generation, and export creation.
- **Object storage:** Private PDFs and generated artifacts; use short-lived signed URLs and verify access in the API.

## Trust boundaries

The browser is untrusted. The API must enforce roles, tenant membership, exam timing, attempt rules, submission, and grading. Never send correct answers or grading metadata to student clients before an explicitly configured result/explanation release.

## AI processing flow

1. API authenticates the creator and validates PDF size/type/content.
2. Source is stored privately; metadata and an AI-generation job are persisted.
3. Worker requests extraction from the AI service.
4. Extractor records page-aware text and reports low-confidence/scanned pages for OCR handling.
5. Generator creates structured MCQs in bounded chunks with source references.
6. Server validates schema, exact count, option count, valid correct-option IDs, duplicate similarity, and source grounding.
7. Validated questions enter a draft bank for creator review. Only approved banks can be used in a published exam.

## Examination attempt flow

1. Student is authorized for the exam and attempt limits are checked transactionally.
2. Server selects the configured questions, shuffles order and eligible options, and persists an immutable attempt snapshot including the option mapping.
3. Student API returns question content and opaque option IDs, never the correct-option mapping.
4. Answer writes are idempotent and persisted on the server. Client state is only a recovery aid.
5. Server-authoritative deadlines determine whether an attempt remains active. Submission is idempotent.
6. Grading uses the private snapshot mapping in a transaction. Results are released according to exam settings.

## Multi-tenancy

Use one identity system. A user may be an individual creator and a member of multiple organizations. Scope every organization-owned resource to its organization and verify membership/role on every API operation. Do not rely on frontend route guards for isolation.

## Initial deployment topology

Deploy the static web frontend, API, AI service/worker, managed PostgreSQL, managed Redis, and private object storage independently. Keep credentials in provider secrets; use TLS for all external traffic.

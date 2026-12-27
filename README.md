# UPSC PrepLab

AI-assisted UPSC preparation with structured practice, assessments, analytics, and source-grounded tutoring.

## Product direction
- Subject/topic and NCERT-based practice
- UPSC Prelims PYQs and full-length GS/CSAT tests
- Timed and untimed practice
- Results, topic-level analytics, and weak-area identification
- AI explanations and RAG-based tutoring using approved sources
- Admin workflow for creating, reviewing, and publishing questions

## Technology
- Frontend: Next.js, TypeScript, Tailwind CSS, shadcn/ui
- Backend: Java 21, Spring Boot
- Database: PostgreSQL + pgvector
- Persistence/migrations: Spring Data JPA + Flyway
- AI: Spring AI + LLM API
- Local environment: Docker Compose

## Repository structure
```text
upsc-preplab/
├── AGENTS.md
├── frontend/
├── backend/
├── data/
├── infrastructure/docker/
├── docs/
└── README.md
```

## Project documentation
Start with:
1. `AGENTS.md` — coding-agent and engineering rules
2. `docs/PRODUCT_REQUIREMENTS.md` — MVP scope and user journeys
3. `docs/SYSTEM_ARCHITECTURE.md` — architecture and module boundaries
4. `docs/DATABASE_SCHEMA.md` — initial data model
5. `docs/API_CONTRACTS.md` — proposed API surface
6. `docs/AI_RAG_DESIGN.md` — AI/RAG pipeline and guardrails
7. `docs/DEVELOPMENT_ROADMAP.md` — implementation sequence
8. `docs/PROJECT_STATUS.md` — living implementation status

## Development status
Documentation baseline only. Application code and deployment configuration have not yet been established.

## Principles
- Backend is authoritative for scoring and permissions.
- Never expose answer keys before submission.
- Attempts preserve immutable question snapshots.
- AI-generated questions require human verification.
- RAG answers should cite the source material used.

## Agreed application topology
The product presents one unified user experience through Next.js while using two independently deployed backends:
- **Spring Boot modular monolith:** identity initially, subjects/topics, question bank, formal quizzes/tests, attempts, scoring and assessment analytics.
- **FastAPI learning application:** current affairs, concept revision and learning progress.

The applications communicate through versioned APIs. They do not share writable database tables. Scored quizzes use Spring Boot's assessment engine rather than a second quiz implementation in FastAPI. See `docs/SYSTEM_ARCHITECTURE.md` and `docs/decisions/005-unified-experience-independent-backends.md`.

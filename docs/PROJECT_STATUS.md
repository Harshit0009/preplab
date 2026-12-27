# Project Status

**Last updated:** 2026-12-27  
**Current phase:** Documentation and repository foundation  
**Overall status:** Not yet implemented

## Completed
- [x] Product direction and MVP scope documented.
- [x] Proposed modular-monolith architecture documented.
- [x] Initial logical database model documented.
- [x] Proposed API surface documented.
- [x] AI/RAG design and guardrails documented.
- [x] Initial development roadmap documented.
- [x] Root-level coding-agent instructions documented.

## Not yet completed
- [ ] Confirm repository branch and baseline commit.
- [ ] Verify local Java, Node, Docker and Git versions.
- [ ] Create Next.js frontend.
- [ ] Create Spring Boot backend.
- [ ] Configure local PostgreSQL with pgvector.
- [ ] Add Flyway migrations.
- [ ] Implement authentication and authorization.
- [ ] Implement content and question-bank modules.
- [ ] Implement test authoring and attempt engine.
- [ ] Implement scoring and result review.
- [ ] Implement analytics.
- [ ] Implement AI provider integration and RAG ingestion.
- [ ] Add automated tests and deployment pipeline.

## Decisions currently agreed
- Modular monolith; no microservices for MVP.
- Frontend: Next.js + TypeScript + Tailwind + shadcn/ui.
- Backend: Java 21 + Spring Boot.
- Database: PostgreSQL + pgvector.
- Persistence: Spring Data JPA; migrations with Flyway.
- AI: Spring AI with a server-side LLM API.
- Docker for local infrastructure.
- AI-generated questions remain drafts until reviewed.
- Backend is authoritative for scoring.
- Attempts preserve immutable question snapshots.

## Open decisions
1. Exact Spring Boot and Next.js versions.
2. LLM and embedding provider/model; vector dimension.
3. Authentication flow details and public vs invite-only registration.
4. Multiple-correct question scoring and MVP inclusion.
5. Test retake and randomisation rules.
6. Exact CSAT scoring/display policy.
7. Rights-cleared initial RAG corpus.
8. Hosting/database provider and environment strategy.

## Current next task
Verify local tooling and create the minimal frontend/backend skeleton plus local PostgreSQL/pgvector development environment. Do not implement feature modules until the skeleton starts successfully.

## Agreed architecture update (2026-12-27)
- [x] Unified user experience through one Next.js frontend.
- [x] Independent backend deployments.
- [x] Spring Boot modular monolith owns identity initially, canonical catalogue, questions, formal assessments, scoring and assessment analytics.
- [x] FastAPI owns current affairs, concept revision and learning progress.
- [x] Versioned REST APIs for MVP; no broker required.
- [x] No direct cross-database access; each backend owns its data and migrations.
- [ ] Inspect existing FastAPI project and map its actual routes/models/auth/database.
- [ ] Finalise token issuer/audience/JWKS and browser cookie/CSRF details.
- [ ] Decide monorepo versus separate repositories.
- [ ] Define catalogue projection/synchronisation approach.
- [ ] Confirm database topology and migration tooling for FastAPI.

**Next task:** inspect the existing FastAPI project before making changes. Do not assume its current structure or capabilities from this high-level plan.

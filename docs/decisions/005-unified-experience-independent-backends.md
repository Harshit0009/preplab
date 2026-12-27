# ADR 005: Unified Experience with Independent Backends

- **Status:** Accepted (2026-12-27)
- **Decision:** Provide one unified Next.js user experience backed by independently deployed Spring Boot and FastAPI applications.
- **Spring Boot ownership:** identity initially, canonical subject/topic catalogue, question bank/PYQs, formal scored tests/quizzes, attempts, scoring and assessment analytics.
- **FastAPI ownership:** current affairs, concept revision, learning sessions and revision progress.
- **Integration:** versioned REST APIs for MVP. No direct cross-database access and no message broker initially.
- **Authentication:** Spring Boot is the initial identity authority; FastAPI validates signed access tokens. Token issuer/audience/JWKS, rotation, cookie and CSRF details remain to be specified.
- **Rationale:** preserve a coherent product experience while allowing independent backend deployment and domain ownership. Avoid duplicating formal assessment functionality.
- **Consequences:** two build/deploy pipelines, API integration and cross-application observability are required. Data ownership must remain explicit. The Spring modular monolith can later be decomposed, but extraction requires deliberate contract and data migration work.

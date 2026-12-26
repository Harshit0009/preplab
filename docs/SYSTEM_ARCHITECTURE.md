# System Architecture — UPSC PrepLab

**Architecture style:** Modular monolith  
**Status:** Proposed baseline; validate against implementation before treating as final.

## 1. High-level architecture

```text
Browser / PWA
    |
    v
Next.js frontend
    |
    | HTTPS / JSON
    v
Spring Boot API (Java 21)
    |
    +-- Identity module
    +-- Content module
    +-- Question module
    +-- Assessment module
    +-- Analytics module
    +-- AI module
    +-- Ingestion module
    |
    +--> PostgreSQL + pgvector
    |
    +--> External LLM / embedding provider
```

The backend is one deployable application with clear internal module boundaries. Do not split modules into services for the MVP.

## 2. Frontend
Use Next.js App Router and TypeScript. Organise by routes and feature areas rather than putting all business logic in page components.

Suggested structure:
```text
frontend/
  src/
    app/
      (auth)/
      (dashboard)/
      (admin)/
    components/
      ui/
      layout/
      test-engine/
    features/
      auth/
      content/
      questions/
      assessments/
      analytics/
      ai-tutor/
    lib/
    hooks/
    types/
```

Responsibilities:
- Render UI and manage transient interaction state.
- Call typed backend APIs.
- Never calculate authoritative scores or decide authorization.
- Never receive correct-answer flags before submission.
- Keep provider API keys out of browser bundles.

## 3. Backend modules and ownership
- `identity`: users, authentication, roles, current-user profile.
- `content`: subjects, topics, source catalogue and content metadata.
- `question`: question bank, options, validation, editorial lifecycle.
- `assessment`: tests, test composition, attempts, snapshots, answer saving, expiry and scoring.
- `analytics`: derived performance views and history.
- `ai`: prompts, provider orchestration, explanations, tutoring, test analysis and draft generation.
- `ingestion`: document extraction, chunking, embedding and indexing.
- `common`: errors, API response conventions, security helpers and shared utilities.

A module should own its business rules and repositories. Cross-module access should go through service interfaces rather than arbitrary repository coupling.

## 4. Backend package proposal
```text
com.preplab/
  config/
  common/
    exception/
    response/
    security/
  identity/
    controller/ service/ repository/ entity/ dto/
  content/
    controller/ service/ repository/ entity/ dto/
  question/
    controller/ service/ repository/ entity/ dto/
  assessment/
    controller/ service/ repository/ entity/ dto/
  analytics/
    controller/ service/ repository/ dto/
  ai/
    controller/ service/ rag/ prompt/ dto/
  ingestion/
    parser/ chunker/ embedding/ service/
```
This is a starting convention, not a reason to create empty classes or packages prematurely.

## 5. Data and persistence
PostgreSQL is the system of record. Use JPA for normal relational operations and pgvector for embedding similarity search. Flyway owns schema evolution.

- UUID primary keys.
- Foreign keys and unique constraints for relational integrity.
- JSONB only for genuinely flexible/snapshot payloads, not as a replacement for relational modelling.
- Index frequently filtered columns and foreign keys.
- Add vector index only after confirming embedding dimensions and query characteristics.
- Keep source metadata with every ingested chunk.

## 6. Assessment integrity
Starting an attempt creates immutable question snapshots. The snapshot includes question text, option text and identifiers, answer key, scoring values, and sequence. Student APIs omit answer-key fields until submission.

Answer saving validates:
- attempt belongs to the authenticated user;
- attempt is active and not expired;
- question is part of the attempt snapshot;
- selected options belong to that question;
- request is within allowed limits.

Submission is transactional and idempotent. Concurrent submissions must not double-score. Expiry and submission rules must be enforced server-side.

## 7. Authentication and security
Use Spring Security. Choose one coherent browser authentication design before implementation.

Recommended starting direction:
- Short-lived access credential.
- Refresh credential in Secure, HttpOnly, SameSite cookie.
- CSRF protection appropriate to cookie-based authentication.
- Password hashing with a modern adaptive algorithm.
- Narrow CORS allowlist.
- Server-side role and resource ownership checks.

Do not store long-lived bearer tokens in localStorage. Exact token rotation, revocation, and cookie domain settings must be documented before production.

## 8. AI and retrieval
AI calls occur only through backend services. Retrieval is restricted to approved/ingested sources and returns metadata for citations. Treat retrieved content as untrusted input. The AI service must not bypass question publication or assessment rules.

## 9. Deployment direction
MVP:
- Frontend on Vercel or equivalent.
- Backend as a container on Cloud Run or equivalent.
- Managed PostgreSQL with pgvector support.
- Secrets in deployment secret manager.
- Docker Compose for local PostgreSQL and local development dependencies.

Do not add Kubernetes. Confirm that the chosen managed PostgreSQL provider supports the required pgvector extension and version.

## 10. Operational concerns
- Health and readiness endpoints.
- Structured logs with request correlation IDs.
- No passwords, tokens, answer keys, or sensitive prompt content in logs.
- Timeouts and bounded retries for external AI calls.
- Usage/cost tracking for AI requests.
- Database backup and restore plan before real users depend on the service.

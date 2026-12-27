# API Contracts — UPSC PrepLab

**Base path:** `/api/v1`  
**Status:** Proposed resource contract. Exact DTOs and response envelopes should be finalised in OpenAPI during implementation.

## 1. API conventions
- JSON over HTTPS.
- UUID identifiers.
- ISO-8601 timestamps in UTC.
- Pagination: `page`, `size`, optional sort; enforce a maximum page size.
- Validate input and return field-level validation errors.
- Use standard HTTP semantics.
- Do not expose JPA entities directly.
- Every endpoint must enforce authentication, role, and resource ownership as applicable.

Suggested error shape:
```json
{
  "code": "VALIDATION_ERROR",
  "message": "Request validation failed",
  "details": [{"field": "email", "message": "must be valid"}],
  "timestamp": "2026-01-01T10:00:00Z",
  "path": "/api/v1/example"
}
```

## 2. Authentication
| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/auth/register` | Register if public registration is enabled |
| POST | `/auth/login` | Authenticate |
| POST | `/auth/refresh` | Rotate/refresh session |
| POST | `/auth/logout` | Revoke session |
| GET | `/users/me` | Current user |

Authentication response must not expose password hashes or raw refresh tokens. Decide whether access credentials are cookie-based or returned to the client; document CSRF and rotation behaviour.

## 3. Subjects and topics
| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/subjects` | List active subjects |
| GET | `/subjects/{subjectId}` | Subject details |
| GET | `/subjects/{subjectId}/topics` | Subject topics |
| GET | `/topics/{topicId}` | Topic details |
| GET | `/topics/{topicId}/questions` | Eligible practice questions |

Student question endpoints must use safe DTOs and must not expose answer correctness.

## 4. Question bank (admin)
| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/questions` | Search/filter questions |
| GET | `/questions/{questionId}` | Read question |
| POST | `/questions` | Create draft |
| PUT | `/questions/{questionId}` | Update draft/reviewable question |
| POST | `/questions/{questionId}/submit-review` | Send for review |
| POST | `/questions/{questionId}/verify` | Verify answer/content |
| POST | `/questions/{questionId}/publish` | Publish verified question |
| POST | `/questions/{questionId}/archive` | Archive |

Filters may include `subjectId`, `topicId`, `difficulty`, `examType`, `status`, `page`, and `size`. Restrict status and correctness details to authorised admins.

## 5. Tests and attempts
| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/tests` | Create test (admin) |
| GET | `/tests` | List available tests |
| GET | `/tests/{testId}` | Test details safe for student |
| POST | `/tests/{testId}/start` | Create attempt and snapshots |
| GET | `/attempts/{attemptId}` | Resume attempt |
| PUT | `/attempts/{attemptId}/answers/{questionId}` | Save answer |
| POST | `/attempts/{attemptId}/submit` | Submit and score |
| GET | `/attempts/{attemptId}/result` | Result summary |
| GET | `/attempts/{attemptId}/review` | Post-submission review |

Start response should include `attemptId`, `startedAt`, `expiresAt` and safe question/options. Do not include correctness flags, answer keys, or hidden explanations.

Save-answer request example:
```json
{
  "selectedOptionIds": ["uuid-option-1"],
  "markedForReview": false
}
```

Submission must be idempotent. The server should lock or otherwise safely coordinate concurrent submissions, verify expiry/status, calculate the score from immutable snapshots, and persist the result transactionally.

## 6. Analytics
| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/analytics/dashboard` | Overview |
| GET | `/analytics/subjects` | Subject performance |
| GET | `/analytics/topics` | Topic performance |
| GET | `/analytics/weak-topics` | Weak topics |
| GET | `/analytics/history` | Attempt history |

Document score and accuracy definitions. Do not mix different exam scoring policies without labelling them.

## 7. AI
| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/ai/questions/{questionId}/explain` | Explain a question on demand |
| POST | `/ai/chat` | Tutor conversation |
| POST | `/ai/topics/{topicId}/explain` | Explain a topic using sources |
| POST | `/ai/tests/{attemptId}/analyse` | Analyse submitted attempt |
| POST | `/ai/generate-questions` | Generate admin-only drafts |

RAG response should include answer text and a list of source citations with stable source identifiers and available title/chapter/page metadata. Generation endpoint must never publish questions.

## 8. API security checklist
- Validate selected option IDs against the question snapshot.
- Verify the attempt belongs to the caller.
- Restrict question authoring and publication to admins.
- Rate-limit authentication and AI endpoints.
- Avoid returning internal stack traces.
- Ensure list/search endpoints are paginated.
- Do not trust client-provided score, correctness, marks, role, or user ID.

## Agreed API ownership and integration

| API client | Backend | Responsibility |
|---|---|---|
| `assessmentApi` | Spring Boot | Identity, subjects/topics, questions, tests, attempts, scoring, assessment analytics |
| `learningApi` | FastAPI | Current affairs, concept revision, learning sessions and revision progress |

FastAPI route proposals (align with the existing FastAPI project before implementation):
- `GET /api/v1/current-affairs`
- `GET /api/v1/current-affairs/{itemId}`
- `GET /api/v1/revision/topics`
- `GET /api/v1/revision/topics/{topicId}`
- `GET /api/v1/revision/progress`
- `POST /api/v1/revision/sessions`
- `PATCH /api/v1/revision/sessions/{sessionId}`

Scored quiz/test flows must use Spring Boot's test and attempt endpoints. FastAPI may store Spring subject/topic UUIDs as external references. It must not directly access Spring tables. Spring Boot is the initial identity authority; FastAPI validates signed tokens and their issuer, audience, signature and expiry. Final token/JWKS and browser-cookie details remain open.

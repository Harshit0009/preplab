# Development Roadmap — UPSC PrepLab

**Target:** 10–14 focused days for a narrow, usable MVP. The schedule is a planning target, not a guarantee. Reduce scope rather than compromising assessment integrity.

## Phase 0 — Foundation
- Repository, Git workflow, AGENTS.md and core documentation.
- Confirm Java, Node, Docker and database versions.
- Create frontend/backend skeletons and local PostgreSQL setup.
- Establish environment-variable conventions.

**Exit:** Both applications start locally; database health is verified.

## Suggested day-by-day sequence
| Day | Focus | Deliverable |
|---|---|---|
| 1 | Foundation | Repo structure, Spring Boot and Next.js skeletons, local DB |
| 2 | Persistence and identity | Flyway baseline, user model, authentication skeleton |
| 3 | Content | Subjects/topics APIs and initial UI |
| 4 | Question bank | Question/options model, admin create/edit and validation |
| 5 | Test authoring | Test builder using published questions |
| 6 | Attempt engine | Start attempt, snapshots, answer save/resume |
| 7 | Scoring and review | Transactional submission, result and answer review |
| 8 | Student experience | Dashboard, practice flow, responsive polish |
| 9 | Analytics | Attempt history and basic subject/topic metrics |
| 10 | AI foundation | Provider integration, controlled explanation endpoint |
| 11 | RAG | Ingest a small rights-cleared corpus, retrieval and citations |
| 12 | AI and admin polish | Topic tutor, draft generation, admin review |
| 13 | Quality | Integration/security tests, edge cases, accessibility |
| 14 | Release | Deployment, smoke tests, README and operational notes |

## Priority order
### Must have
- Content taxonomy
- Admin question authoring and verification
- Test creation
- Secure attempt lifecycle and scoring
- Result review
- Basic responsive UI

### Should have if time permits
- Basic analytics
- AI explanations
- Small RAG corpus with source citations

### Defer if schedule slips
- Advanced analytics
- Full offline test sync
- Sophisticated adaptive testing
- Complex question formats
- Current-affairs automation
- Payments, social features and multi-tenant administration

## Working agreement with Codex
For each feature:
1. Read AGENTS.md and relevant docs.
2. Inspect the actual repository and current status.
3. State a short plan and assumptions.
4. Implement only the agreed scope.
5. Run focused tests and report actual results.
6. Update docs/PROJECT_STATUS.md and relevant contracts.
7. Review `git diff`; commit a coherent checkpoint.

Do not ask Codex to implement the whole roadmap in one prompt.

## Two-backend integration work
The unified frontend must use separate typed API clients for Spring Boot and FastAPI. Build and deploy both backends independently. Before connecting them, finalise the access-token validation contract and subject/topic reference strategy. For MVP use REST; defer brokers and asynchronous event infrastructure. Inspect the existing FastAPI repository before estimating integration effort or rewriting its structure.

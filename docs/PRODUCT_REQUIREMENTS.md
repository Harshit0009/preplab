# Product Requirements — UPSC PrepLab

**Status:** MVP baseline  
**Target:** A usable first release in approximately 10–14 focused development days. This is an aggressive target; scope must be protected.

## 1. Product objective
Help a UPSC aspirant prepare consistently through structured content, high-quality practice, realistic tests, feedback, and AI assistance grounded in trusted learning material.

The first deployment is expected to support a very small user base. Build sound foundations without introducing enterprise-scale infrastructure prematurely.

## 2. Users and roles
### Student
- Browse subjects, topics, and available tests.
- Practise questions and take assessments.
- Review submitted answers and explanations.
- See personal performance and weak topics.
- Ask the AI tutor questions within supported limits.

### Admin/content editor
- Create and edit questions.
- Attach source references.
- Review AI-generated drafts.
- Verify answer keys and explanations.
- Assemble and publish tests.
- Manage subject/topic taxonomy.

For MVP, a single admin account and a small student cohort are sufficient. Fine-grained permissions can follow later.

## 3. MVP functional requirements

### 3.1 Content navigation
- Display active subjects and nested topics.
- Support NCERT class/book/chapter metadata where relevant.
- Allow filtering by subject, topic, exam type, and difficulty.
- Show only active/published student-facing content.

### 3.2 Question bank
Support initially:
- Single-correct MCQ
- Multiple-correct MCQ only if the scoring and UX are clearly specified
- Statement-based questions represented using the supported question structure

Each question should include:
- Prompt and options
- Question type and difficulty
- Subject/topic association
- Explanation
- Exam classification (e.g. Prelims GS, CSAT)
- Marks and negative marks
- Source references and review status

Question quality is a product-critical dependency. AI-generated content must be reviewed before publication.

### 3.3 Practice and tests
- Topic-wise and subject-wise practice
- NCERT chapter-based tests
- PYQ practice
- Sectional and full-length tests
- Timed and untimed modes where appropriate
- Question navigation, answer selection, clear answer, mark for review
- Autosave answers during an attempt
- Submit and review after submission

Initial Prelims full-length configuration:
- GS Paper I: 100 questions
- CSAT: 80 questions

Test configuration must explicitly define duration, marks, negative marking, and question selection. Do not hardcode every test to one scoring scheme.

### 3.4 Results and analytics
After submission, show:
- Total score and maximum score
- Correct, incorrect, and unanswered counts
- Question-by-question review
- Time taken
- Subject/topic performance where enough data exists
- Attempt history

For the conventional UPSC Prelims GS Paper I scheme, the commonly used scoring is +2 for correct, −2/3 for incorrect, and 0 for unanswered. Store scoring values per test so the backend can support changes and other exam formats.

### 3.5 AI features
MVP AI capabilities:
- Explain a question on demand.
- Answer topic-related questions using retrieved approved material.
- Analyse a submitted test and identify patterns.
- Generate question drafts for admin review only.

AI must not be required for core test-taking, scoring, or results. The platform should remain usable if the AI provider is unavailable.

### 3.6 Admin content workflow
Question states:
`DRAFT -> UNDER_REVIEW -> VERIFIED -> PUBLISHED`

Also support rejection and archival. Only verified, published questions can enter student tests. Record who created/reviewed/published content and when.

## 4. Later features (not MVP commitments)
- Personalised spaced-repetition scheduler
- Daily challenge and streaks
- Advanced revision and weak-area modes
- Offline test-taking with conflict-safe synchronisation
- Social/group study and leaderboards
- Current-affairs ingestion pipeline
- Payments/subscriptions
- Multi-admin editorial workflow
- Advanced adaptive test generation

## 5. Non-functional requirements
- Responsive desktop and mobile UI.
- Secure authentication and role-based authorization.
- Server-side validation and scoring.
- Durable autosave for active attempts.
- Reasonable API pagination and query limits.
- Observability for errors and AI usage.
- Database migrations tracked in source control.
- Accessibility basics: keyboard navigation, labels, readable contrast.
- Avoid unnecessary collection of personal data.

## 6. MVP acceptance criteria
1. A student can sign in and browse subjects/topics.
2. A student can start an eligible test and receive only safe question data.
3. Answers can be saved and restored after refresh.
4. Backend can submit and score an attempt exactly once.
5. A submitted attempt shows a stable review based on its original snapshot.
6. Admin can create, verify, and publish questions.
7. Admin can assemble a test from published questions.
8. AI explanation/tutor endpoints return controlled responses and source references when RAG is used.
9. Core flows have automated tests.
10. The app can be run locally from documented setup instructions.

## 7. Open product decisions
Resolve before implementing the affected feature:
- Whether multiple-correct questions are in MVP and their exact scoring.
- Whether students can retake the same test and how attempts are labelled.
- Whether a test draws a fixed question set or randomises from a pool.
- Exact CSAT scoring and qualifying-score display.
- Whether user registration is open or admin-invited.
- Which source documents are legally cleared for ingestion and display.

## Agreed two-backend ownership
The user experience is unified in one Next.js frontend, but backend deployments are separate.

- **Spring Boot:** identity initially, canonical subject/topic catalogue, question bank/PYQs, formal scored quizzes and tests, attempts, scoring, assessment results and assessment analytics.
- **FastAPI:** current affairs, concept revision content, learning sessions and revision progress.

FastAPI should not implement a second formal scored quiz engine. Scored quizzes launched from the learning area use Spring Boot assessment APIs. Learning progress remains owned by FastAPI; assessment performance remains owned by Spring Boot. The frontend may combine these views without merging their databases.

Each backend must be independently deployable and must expose a domain-specific unavailable state if the other backend is down. Cross-application data access is through versioned APIs, not direct database access.

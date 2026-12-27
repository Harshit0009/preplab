# Database Schema — UPSC PrepLab

**Status:** Logical proposal, not executable migration SQL. Confirm field types, constraints, indexes, and naming before creating Flyway migrations.

## 1. Conventions
- PostgreSQL; UUID primary keys.
- `created_at` and `updated_at` use `timestamptz`.
- Foreign keys should have explicit delete behaviour.
- Use soft archival for published content referenced by attempts.
- Store timestamps in UTC.
- Do not store secrets or raw refresh tokens; store token hashes if persistence is needed.

Enable extensions where supported:
```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;
CREATE EXTENSION IF NOT EXISTS vector;
```
The vector dimension is provider/model-specific. Do not assume 1536; select the embedding model first and align the column dimension.

## 2. Identity
### users
- `id`
- `name`
- `email` (unique, normalised)
- `password_hash`
- `role` (`STUDENT`, `ADMIN`)
- `is_active`
- `created_at`, `updated_at`

If refresh-token rotation is implemented, use a separate session/token table storing hashes, expiry, revocation and device/session metadata. Never store raw refresh tokens.

## 3. Content taxonomy
### subjects
- `id`, `name`, `slug` (unique)
- `description`
- `display_order`, `is_active`
- timestamps

### topics
- `id`
- `subject_id` FK
- `parent_topic_id` nullable self-FK
- `name`, `slug`, `description`
- `display_order`, `is_active`
- timestamps

Define slug uniqueness scope deliberately (global or per subject/parent).

## 4. Sources
### sources
- `id`
- `title`, `source_type`
- `author`, `publisher`
- `class_level`, `subject_id` nullable
- `publication_year`
- `document_uri` or managed storage key
- `copyright_status` / rights notes
- `created_at`

Do not treat a public URL as permission to copy or redistribute the underlying work.

## 5. Question bank
### questions
- `id`, `topic_id`
- `question_text`
- `question_type` (`SINGLE_CORRECT`, `MULTIPLE_CORRECT`, `STATEMENT_BASED`, `MATCH_THE_FOLLOWING`)
- `difficulty`, `exam_type`
- `explanation`
- `marks`, `negative_marks`
- `status` (`DRAFT`, `UNDER_REVIEW`, `VERIFIED`, `PUBLISHED`, `REJECTED`, `ARCHIVED`)
- `created_by`, `reviewed_by` nullable
- `verified_at`, `published_at` nullable
- `version` or equivalent optimistic version field
- timestamps

### question_options
- `id`, `question_id`
- `option_label`, `option_text`
- `is_correct`
- optional `explanation`
- `display_order`

Correctness is internal data. Student DTOs must omit it before submission.

### question_sources
- `question_id`, `source_id`
- `chapter`, `page_reference`, `reference_note`
- Composite unique key or dedicated UUID, chosen consistently.

Question validation:
- At least two options.
- Single-correct has exactly one correct option.
- Multiple-correct has at least two.
- Validate all referenced options belong to the same question.
- Only verified questions can be published; only published questions can be added to student tests.

## 6. Tests and attempts
### tests
- `id`, `title`, `description`
- `test_type` (`TOPIC_WISE`, `SUBJECT_WISE`, `NCERT`, `PYQ`, `FULL_LENGTH`, `CUSTOM`, `REVISION`)
- `subject_id` nullable
- `duration_minutes` nullable for untimed tests
- `total_marks`
- `is_negative_marking`
- `status` (`DRAFT`, `PUBLISHED`, `ARCHIVED`)
- `created_by`, timestamps
- Consider explicit scoring-policy fields or a referenced scoring policy rather than assuming one global rule.

### test_questions
- `id`, `test_id`, `question_id`
- `sequence_number`
- `marks_override`, `negative_marks_override`
- unique `(test_id, sequence_number)` and suitable uniqueness for question inclusion.

### attempts
- `id`, `test_id`, `user_id`
- `started_at`, `submitted_at`, `expires_at`
- `status` (`IN_PROGRESS`, `SUBMITTED`, `EXPIRED`, `ABANDONED`)
- `score`, `correct_count`, `incorrect_count`, `unanswered_count`
- `time_taken_seconds`
- timestamps if needed

### attempt_question_snapshots
- `id`, `attempt_id`, `question_id`
- `question_data` JSONB (question text and options as presented)
- `answer_key` JSONB (private server-side data)
- `marks`, `negative_marks`, `sequence_number`
- unique `(attempt_id, question_id)` and `(attempt_id, sequence_number)`

### attempt_answers
- `id`, `attempt_id`, `question_id`
- `selected_option_ids` JSONB or a normalised child table
- `is_correct`, `marks_awarded` (written at scoring time)
- `time_taken_seconds`, `marked_for_review`, `answered_at`
- unique `(attempt_id, question_id)`

Use JSONB for selected IDs only if the simpler access pattern justifies it. A join table is preferable if option-level querying or strong FK integrity is required.

## 7. Analytics
For MVP, derive analytics from attempts and answers with indexed queries. Add a materialised/aggregate table only when performance justifies it.

Optional `topic_performance`:
- `id`, `user_id`, `topic_id`
- `total_attempted`, `correct_answers`, `incorrect_answers`
- `accuracy`, `average_time_seconds`, `last_attempted_at`
- unique `(user_id, topic_id)`

Define whether unanswered questions count in the accuracy denominator. Keep the definition consistent in API and UI.

## 8. RAG and AI
### source_chunks
- `id`, `source_id`
- `chunk_index`, `content`
- `page_number`, `chapter`
- `embedding vector(N)` where N matches selected model
- `metadata` JSONB
- `created_at`
- unique `(source_id, chunk_index)` where appropriate

### ai_conversations
- `id`, `user_id`, `title`, timestamps

### ai_messages
- `id`, `conversation_id`, `role`, `content`, `model`, `token_usage`, `created_at`

### ai_message_sources
- `id`, `message_id`, `source_chunk_id`
- optional retrieval score and citation ordering

Define retention and deletion rules for conversations and source files before production.

## 9. Important integrity rules
- Attempt and test ownership must be checked in services.
- Snapshot rows are immutable after attempt creation.
- An attempt can be submitted only once.
- Scoring is performed transactionally on the server.
- A submitted result is based on the snapshot, not the current question bank.
- Do not expose `answer_key`, `is_correct`, or pre-submit explanation through student endpoints.
- Published tests must not silently change after attempts have started.

## Agreed database ownership boundary
This schema describes the **Spring Boot-owned database**. The FastAPI project must document and migrate its learning schema independently.

Spring Boot owns users/identity initially, subjects, topics, sources used by assessment content, questions, options, tests, attempts, immutable attempt snapshots, answers and assessment analytics. FastAPI owns current-affairs items, concept revision content, learning sessions and revision progress in its own database/schema.

Do not let FastAPI directly query or update Spring-owned tables. Store stable Spring subject/topic UUID references in FastAPI where needed. Prefer separate databases; at minimum use separately owned schemas and credentials with no cross-write privileges. Do not duplicate Spring users/questions/tests/attempts as writable copies. Cross-domain data is obtained through versioned APIs or a deliberately maintained read-only projection.

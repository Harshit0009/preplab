# ADR 002: PostgreSQL and pgvector

- **Status:** Accepted, subject to hosting compatibility
- **Decision:** Use PostgreSQL for transactional application data and pgvector for the initial semantic retrieval store.
- **Context:** The MVP benefits from one primary database and avoids introducing a separate vector database.
- **Consequences:** Confirm provider support, extension version, embedding dimension, indexing approach, and backup coverage before production. Keep vector search isolated behind the ingestion/AI module so it can evolve.

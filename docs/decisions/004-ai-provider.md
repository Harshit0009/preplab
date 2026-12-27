# ADR 004: AI Provider Abstraction

- **Status:** Proposed; provider not selected
- **Decision:** Integrate AI through backend services using Spring AI, keeping provider-specific configuration behind a small application-facing interface.
- **Context:** The product needs explanations, tutoring, embeddings, and draft generation, but provider choice and cost/quality trade-offs remain open.
- **Consequences:** Select chat and embedding models before finalising vector schema. Record provider/model versions and evaluate quality, latency, cost, data handling, and availability. Never expose provider keys to the frontend.

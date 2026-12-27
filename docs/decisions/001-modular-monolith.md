# ADR 001: Modular Monolith

- **Status:** Accepted for MVP
- **Decision:** Build one Spring Boot backend with clearly separated business modules.
- **Context:** The MVP has a small expected user base and a short delivery window. Distributed services would add deployment, networking, observability, and data-consistency costs without a demonstrated need.
- **Consequences:** Modules can be tested and maintained independently inside one deployment. Enforce boundaries in code; revisit service extraction only when scale or team ownership justifies it.

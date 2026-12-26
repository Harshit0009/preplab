# ADR 003: Browser Authentication

- **Status:** Proposed; implementation details open
- **Decision direction:** Use Spring Security with short-lived access credentials and refresh credentials held in Secure, HttpOnly, SameSite cookies.
- **Context:** Avoid exposing long-lived credentials to JavaScript-accessible storage.
- **Consequences:** The implementation must define CSRF protection, token rotation, revocation, cookie domain/path, CORS, and local-development behaviour before shipping. Do not treat this ADR as a complete security specification.

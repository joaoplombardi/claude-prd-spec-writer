# Generic PRD Template

Use this when no specific project-type template (web-app, mobile-app, backend-api, cli-tool, data-pipeline) fits cleanly, or when the project is a hybrid that spans several types.

This file shows what concrete, specific content looks like — it is not a structural rewrite of SKILL.md. Use SKILL.md for the 9-section structure and validation rules.

---

## Common features to consider including

Even when not asked, ask yourself if these belong:

- **Authentication / user accounts** — almost always Foundation if the product has users
- **Authorization / roles** — almost always when there is more than one type of user
- **Data persistence** — what is stored, where, for how long
- **Notifications** — email, in-app, push, SMS
- **Search / filtering** — over what data, what fields are indexed
- **Settings / preferences** — user-scoped and account-scoped
- **Audit trail / activity log** — required for many B2B or regulated products
- **Onboarding** — first-run experience, empty states
- **Help / documentation** — in-product or external

Don't add features the user didn't ask for, but during Phase 2 interview, surface these so the user can confirm in/out of scope.

---

## What "specific" looks like — capability examples

Compare:

> Bad: "Users can upload files."

> Good: "Users can upload files up to 100 MB each, in PDF, DOCX, PNG, or JPG format. Up to 20 files per upload batch. Files are scanned for malware within 30 seconds of upload; results appear in the file detail view."

Compare:

> Bad: "The system supports search."

> Good: "Search matches across the document title and body text. Results return within 500 ms for indexes up to 1M documents. Up to 50 results per page, ranked by relevance score. Empty queries return the 20 most recently modified documents."

Always include:
- Concrete numeric limits (size, count, time, frequency)
- Supported formats / values
- Latency or throughput targets when relevant
- Edge case behavior (empty input, exceeded limit, malformed data)

---

## Common Foundation features for generic projects

Mark as Foundation in Section 8 Part 2 when present:
- Initial scaffolding (project skeleton, framework setup, dependency installation)
- Database setup (ORM, migration system, base schema)
- Authentication wiring (session middleware, password hashing, token issuance)
- Core navigation / layout (top-level routes, primary navigation shell)
- Global styling / theming (design tokens, base components)
- Logging / observability baseline (request logging, error reporting)
- CI/CD pipeline setup

Foundation features almost always sit at the top of the dependency graph (Wave 1 or Wave 2).

---

## Error Handling — generic scenarios worth considering

When a feature qualifies for Error Handling (auth, payments, data loss risk, security, long-running ops), draft scenarios for these common failure modes:

- Network failure mid-operation — what state is left behind, how is recovery framed
- Validation failure — what message the user sees, which field is highlighted
- Concurrent modification — last-write-wins vs conflict detection
- Permission denied — generic message vs informative, security tradeoff
- Rate limit / quota exceeded — how the user knows when they can retry
- Timeout — what the user sees, whether the operation is rolled back

Each scenario should have a concrete user-facing message, not a generic "an error occurred."

---

## Cross-Feature Integration examples

When deriving Cross-Feature Integration criteria in Section 9, write them as observable end-to-end checks. Examples:

- "User profile updates in F02 propagate to the comment author display in F05 within 1s"
- "Disabling a user account in F03 immediately invalidates active sessions consumed by F04"
- "An item created via F06 appears in the search index used by F07 within 10s"

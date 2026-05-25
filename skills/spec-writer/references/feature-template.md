# Feature Spec & Plan Template

This file is the authoritative format reference for the two documents that the `spec-writer` skill produces. The SKILL.md handles the workflow (what to read, what to ask, what to validate); this file handles the output shape (which sections, which tables, which examples).

Each feature produces TWO files in a subfolder:

| File | Purpose | Content focus |
|---|---|---|
| `spec.md` | Technical specification | Architecture, API contracts, data models, testing strategy |
| `plan.md` | Implementation roadmap | Phases, numbered steps with high-level descriptions |

---

## Complexity Levels

Classify the feature before generating documents. This drives both how deep each spec section goes and how many phases/steps the plan contains.

| Complexity | Criteria |
|---|---|
| `trivial` | Single component, no API changes, no DB changes, no integrations |
| `simple` | Few components, 1–10 endpoints, slight DB schema changes, no integrations |
| `medium` | Multiple components, 11–30 endpoints, regular DB schema changes, basic integrations |
| `complex` | Multiple layers, 30+ endpoints, complex DB migrations, external services |

### Depth scaling — SPEC

| Section | trivial | simple | medium | complex |
|---|---|---|---|---|
| 1. Overview | 2-3 paragraphs | 2-3 paragraphs | 3-4 paragraphs | 4-5 paragraphs |
| 2. Architecture | 1-2 components | 2-4 components | 4-8 components | 8+ components |
| 3. Decisions | 1 decision | 1-2 decisions | 2-4 decisions | 4-6 decisions |
| 4. Components | 2-4 files | 4-6 files | 6-10 files | 10+ files |
| 5. API Contracts | Skip if N/A | 1-2 endpoints | 3-5 endpoints | 5+ endpoints |
| 6. Data Model | Skip if N/A | Basic schema | Full schema + indexes | Full schema + migration |
| 7. Testing | Basic tests | Test files + functions | Comprehensive | Full test matrix |

### Depth scaling — PLAN

| Complexity | Phases | Steps per phase | Description detail |
|---|---|---|---|
| `trivial` | 1 | 1 | High-level (1-2 sentences) |
| `simple` | 2 | ~3 | High-level (1-3 sentences) |
| `medium` | 3-4 | ~4-5 | High-level (1-3 sentences) |
| `complex` | 5-7 | ~5-10 | High-level (1-3 sentences) |

Plan steps are always high-level regardless of complexity — only the **number** of phases/steps scales. Implementation details belong in the spec.

---

## SPEC Document Structure (7 Sections)

The spec starts with the feature name as H1, then proceeds to Section 1. **Never** include Feature ID / Date / Version metadata headers at the top.

### Section 1: Technical Overview

- **What:** what will be implemented (one paragraph)
- **Why:** the technical motivation (not the business case — that's in the PRD)
- **Scope:** included vs. excluded
  - When the user picked Core only and the PRD has Full Scope additions, list those as "Deferred to a later iteration"
  - When Auto-Accept ran in Batch mode, include an **Assumptions / Decisions** subsection here listing each Auto-Accept default that was applied

### Section 2: Architecture Impact

- Affected components with file paths (prose list or short table)
- Mermaid diagram showing components and data flow

**Mermaid label quoting rule** — wrap any node label in double quotes when it contains shape-delimiter or edge characters: `/`, `\`, `(`, `)`, `[`, `]`, `{`, `}`, `|`, or `"`. Otherwise the Mermaid parser treats them as shape modifiers and the diagram breaks silently.

- Wrong: `A[/login page]` — the leading `/` opens a trapezoid shape that never closes
- Right: `A["/login page"]`
- Wrong: `B[src/app/page.tsx (RSC)]` — slash plus parentheses inside the label
- Right: `B["src/app/page.tsx (RSC)"]`
- Plain ASCII identifiers stay unquoted: `[SiteHeader]`, `[Hero]`, `[Database]`

Rule of thumb: if the label contains a path, a type annotation, a parenthetical clarifier, or any punctuation beyond spaces and hyphens, quote it.

**Diagram patterns by surface:**

Frontend-only:
```mermaid
graph TD
    A[User] --> B[Component]
    B --> C[State Management]
    C --> D[UI Update]
```

Fullstack:
```mermaid
graph TD
    A[User] --> B[Frontend]
    B --> C[API Client]
    C --> D[API Endpoint]
    D --> E[Service Layer]
    E --> F[Database]
```

With external services:
```mermaid
graph TD
    A[User] --> B[Frontend]
    B --> C[Backend API]
    C --> D[Service Layer]
    D --> E[Database]
    D --> F[External API]
```

### Section 3: Technical Decisions

| Decision | Chosen approach | Alternative considered | Trade-off |
|---|---|---|---|
| <Decision> | <Choice> | <Alternative> | <What we accept> |

The point of this section is to make non-obvious choices explicit so future readers don't re-litigate them. If a decision is obvious from the codebase patterns (e.g., "use the same ORM as everything else"), don't list it — only list decisions where there was a real fork in the road.

### Section 4: Component Overview

Organize by layer. Use the layers that apply — drop any that don't.

**Frontend:**

| File path | New/Modified | Purpose | Key responsibilities |
|---|---|---|---|
| `src/components/Feature.tsx` | New | What this file is for | 2-3 responsibilities |

**Backend:**

| File path | New/Modified | Purpose | Key responsibilities |
|---|---|---|---|
| `app/services/feature.py` | New | Business logic | 2-3 responsibilities |

**Database:**

| Migration file | Tables affected | Operation | Notes |
|---|---|---|---|
| `YYYYMMDD_create_table.sql` | `table_name` | CREATE | Purpose |

### Section 5: API Contracts

For each endpoint:

- Method, Path, Authentication
- Request table: Field, Type, Required, Validation, Description
- Request JSON example
- Response table: Field, Type, Description
- Response JSON example
- Error codes table: Code, HTTP Status, Description

**Example:**

**Endpoint: Record Token Usage**
- **Method:** POST
- **Path:** `/api/v1/analytics/token-usage`
- **Authentication:** JWT Bearer

**Request:**

| Field | Type | Required | Validation | Description |
|---|---|---|---|---|
| `video_id` | `uuid` | Yes | valid UUID | Reference to video |
| `service` | `string` | Yes | enum: openai, anthropic | AI provider |
| `tokens_input` | `integer` | Yes | min: 0 | Input tokens |

**Request example:**
```json
{
  "video_id": "550e8400-e29b-41d4-a716-446655440000",
  "service": "openai",
  "tokens_input": 1500
}
```

**Response (Success — 201):**

| Field | Type | Description |
|---|---|---|
| `status` | `string` | Always "success" |
| `data.id` | `uuid` | Created record ID |
| `data.video_id` | `uuid` | Video reference |
| `data.tokens_total` | `integer` | Computed total tokens |
| `data.cost_usd` | `decimal` | Calculated cost |

**Response example:**
```json
{
  "status": "success",
  "data": {
    "id": "660e8400-e29b-41d4-a716-446655440001",
    "video_id": "550e8400-e29b-41d4-a716-446655440000",
    "service": "openai",
    "tokens_input": 1500,
    "tokens_total": 1500,
    "cost_usd": 0.0045
  }
}
```

**Error codes:**

| Code | HTTP Status | Description |
|---|---|---|
| `TOKEN001` | 400 | Invalid service provider |
| `TOKEN002` | 404 | Video not found |

### Section 6: Data Model

For each table:

**Table: `table_name`**

| Column | Type | Nullable | Default | Description |
|---|---|---|---|---|
| `id` | `uuid` | No | `gen_random_uuid()` | Primary key |
| `field` | `varchar(255)` | No | — | Description |

**Indexes:**

| Index name | Columns | Type | Purpose |
|---|---|---|---|
| `ix_table_field` | `field` | btree | Query optimization |

**Constraints:**

| Constraint | Type | Definition | Purpose |
|---|---|---|---|
| `pk_table` | PRIMARY KEY | `id` | Unique identifier |
| `fk_table_ref` | FOREIGN KEY | `ref_id REFERENCES other(id)` | Referential integrity |

**Cross-database notes** (when relevant):
- `uuid` with a GUID helper for PostgreSQL/SQLite compatibility
- `decimal(10,4)` instead of the `money` type
- `varchar(N)` enum pattern instead of native ENUM for SQLite
- `timestamptz` (PostgreSQL) with fallback to `datetime` (SQLite)

**Migration example:**
```sql
CREATE TABLE table_name (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    field VARCHAR(255) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX ix_table_field ON table_name(field);
```

### Section 7: Testing Strategy

**Test file structure:**

| Test file | Test type | Target | Coverage goal |
|---|---|---|---|
| `tests/unit/test_service.py` | Unit | `service` | 90% |
| `tests/integration/test_api.py` | Integration | API endpoints | 80% |

**For each test file, list functions:**

| Test function | Description | Assertions |
|---|---|---|
| `test_create_success` | Valid creation | Returns object, DB record exists |
| `test_create_invalid` | Validation failure | Raises ValidationError |

**Acceptance tests** — one test function per per-feature acceptance criterion from PRD Section 9.

**Integration tests** — one test function per Cross-Feature Integration criterion from PRD Section 9 that references this feature.

---

## PLAN Document Structure

### Header

```markdown
# Implementation Plan: <Feature Name>

**Prerequisites:**
- Tools/libraries with versions
- Environment variables
- Configuration files
```

### Phases and steps

```markdown
### Stage N: <Phase Name>

**1. Component Name** — High-level description of what needs to be done. Reference the spec for technical details.

**2. Next Component** — Another high-level description...
```

**Numbering** — continuous across phases (1, 2, 3, 4...), not reset per phase.

**Step description requirements:**
- 1-3 sentences describing WHAT needs to be done
- Focus on the outcome, not implementation details
- Reference the spec for technical details

**Avoid in step descriptions:**
- Specific data types, column names, method signatures
- Validation rules, constraints, cascade behaviors
- Code snippets or pseudo-code
- Testing references (testing is implicit in each step, not a separate step)

---

## Content Guidelines

### SPEC — Do

1. Include complete file paths with responsibilities
2. Include detailed JSON request/response examples
3. Include field types, validation rules, error codes
4. Include complete table schemas with indexes and constraints
5. Include SQL migration examples
6. Include specific test file names and function names
7. Use Mermaid diagrams for architecture (and follow the quoting rule)
8. Present trade-offs for non-obvious decisions
9. Reference existing patterns explicitly: "Follow the X pattern from F<Y>"

### SPEC — Don't

1. Include actual code implementation (describe structure only)
2. Include step-by-step instructions (those belong in the plan)
3. Repeat product requirements from the PRD verbatim
4. Include time estimates
5. Include user stories or business justification

### PLAN — Do

1. Use a numbered list spanning all phases
2. Format: `**N. Component Name** — high-level paragraph`
3. Describe WHAT (1-3 sentences)
4. Reference the spec for technical details
5. Group into phases

### PLAN — Don't

1. Include code snippets or pseudo-code
2. Include implementation details (data types, columns, methods)
3. Add dedicated testing sections within steps
4. Mention test file names or test functions
5. Repeat architecture decisions from the spec
6. Add time estimates
7. Use bullet points inside steps
8. Include priority levels

---

## Examples — Plan step quality

**Correct (high-level):**
```markdown
**1. Token Usage Model and Migration** — Create the database model and migration for tracking API token usage per video. Set up relationships to users and videos with appropriate indexes for query performance.
```

**Wrong — too detailed (this belongs in the spec):**
```markdown
**1. Token Usage Model and Migration** — Create the SQLAlchemy model for the `token_usage` table with fields including `user_id` (uuid, FK to users, ON DELETE CASCADE), `video_id` (uuid, FK to videos), `service` (varchar(50), enum: openai/anthropic/google)...
```

**Wrong — too vague (gives the implementer nothing to act on):**
```markdown
**1. Token Usage Model** — Create a model to track token usage with the necessary fields.
```

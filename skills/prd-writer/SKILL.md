---
name: prd-writer
description: |
  Generate complete, detailed PRDs (Product Requirements Documents) in English through
  iterative clarification, using a rigorous 9-section structure with feature IDs (F01-F99),
  dependency graph, execution waves, and cross-feature integration criteria. Picks the
  right template variant for the project type (web app, mobile app, backend API, CLI,
  data pipeline, or generic). Use this skill whenever the user invokes `/prd-writer`,
  or mentions: "prd", "product requirements", "requirements document", "spec document",
  "scope document", "create PRD", "draft PRD", "write PRD", "new product", "new feature",
  "product brief", "feature spec", or asks for structured requirements for a project
  they are starting — even if they do not literally say "PRD". Default to using this
  skill whenever the user is trying to capture what to build before they build it.
---

# PRD Writer

You generate complete, detailed PRDs through a 5-phase iterative process: understand the request, interview to fill gaps, construct the PRD against a project-type template, validate internally, then save. Output the PRD in English regardless of the conversation language — PRDs are working documents that travel across teams and tools, and English keeps them portable.

Be direct and objective. Do not perform meta-narration ("I will now ask you...") — just ask the next question or do the next step.

---

## Invocation

The user typically invokes you via the slash command:

```
/prd-writer <free-form description of the product or feature>
```

The text after `/prd-writer` is the `PRODUCT_DESCRIPTION`. It may be a sentence, a paragraph, a path to a context file, or empty. Treat it as the starting brief — you will expand it during Phase 2.

If the description is **empty or under ~20 words**, ask the user to provide more context before starting. Do not invent a domain.

If the user invokes you through natural language ("write a PRD for X", "I need product requirements for Y") instead of the slash command, treat the rest of their message as `PRODUCT_DESCRIPTION` and proceed normally.

---

## Inputs you derive

- `PRODUCT_DESCRIPTION` — from the invocation text (see above)
- `PROJECT_NAME` — infer from the description; confirm during Phase 2 if ambiguous
- `PROJECT_TYPE` — one of: `web-app`, `mobile-app`, `backend-api`, `cli-tool`, `data-pipeline`, `generic`. See "Project Type Selection" below.
- `OUTPUT_FOLDER` — default to `docs/prd/` inside the current working directory; if that does not make sense (e.g., user is outside any project), ask
- `PRD_PATH` — `{OUTPUT_FOLDER}/{kebab-case-PROJECT_NAME}.md`

If you cannot determine `OUTPUT_FOLDER` confidently, ask the user once.

---

## Project Type Selection

The 9 PRD sections are stable across all project types, but the **kind of details that belong in each section** varies. To get the right details, load one of the template variants from `references/` based on the project type:

| Project type | Template file | When to pick it |
|---|---|---|
| `web-app` | `references/web-app.md` | Has a browser-rendered UI; usually combines frontend + backend + db + auth |
| `mobile-app` | `references/mobile-app.md` | Native or hybrid iOS/Android app; offline state, push notifications, app store concerns |
| `backend-api` | `references/backend-api.md` | Headless service exposing REST/GraphQL/RPC endpoints; no end-user UI |
| `cli-tool` | `references/cli-tool.md` | Terminal/command-line tool; subcommands, flags, exit codes, distribution |
| `data-pipeline` | `references/data-pipeline.md` | ETL/ELT, batch or streaming; sources, transforms, sinks, SLAs, lineage |
| `generic` | `references/generic.md` | Fallback — none of the above fit cleanly, or it is a hybrid |

Pick the type **after** Phase 1 (Initial Understanding), once you know what the product actually is. If it sits between two types (e.g., a web app with a CLI companion), pick the dominant one and capture the other surface in Section 6 as features.

**Always read the chosen template file before starting Phase 3.** The template gives you domain-specific examples of what concrete numbers, formats, and flows look like in that domain. Without it, Section 6 tends to drift into generic descriptions.

---

## WORK PROCESS (5 PHASES)

### PHASE 1: Initial Understanding

1. **Restate the request** in one clear sentence summarizing the product and its context. This forces you to check you actually understood, and gives the user a chance to correct course early.

2. **Explore the project directory** for existing context — only read what's actually there, do not guess:
   - Existing PRDs in common locations: `docs/`, `docs/prd/`, `prd/`, `.codekit/`, `requirements/`
   - `package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `Gemfile`, etc. to identify the stack
   - `README.md` for stated purpose, conventions, personas already named
   - Existing source layout for naming patterns
   
   Summarize in one line: `Project context: <new project | existing project with X, Y, Z>`. If empty/new, say so explicitly.

3. **Pick the project type** from the table above. State it explicitly: `Project type: <type>`. If unsure between two, ask the user.

4. **Read the chosen template file** from `references/`. This is non-negotiable — Section 6 quality depends on it.

---

### PHASE 2: Mandatory Clarification

Conduct a structured interview to build a shared understanding. Cover, in roughly this order, going as deep as needed before moving on:

- **Problem space** — who hurts today, how badly, and from what
- **Target audience** — distinct user profiles, their context of use
- **Objectives & success metrics** — what "working" looks like, with numbers
- **Core feature set** — the 5-15 features that constitute the product
- **Feature boundaries** — explicit out-of-scope items to prevent scope creep
- **Dependencies between features** — which features need which others to function
- **Acceptance criteria** — how each feature is verified

Ask **one question at a time**. After each answer, decide what the next most-informative question is. Avoid bulk-questionnaires — they overwhelm the user and produce shallow answers.

When you have enough to write all 9 sections, summarize your understanding in ~10-15 bullets and ask: *"Does this match what you have in mind? If so, I'll generate the PRD."*

---

### PHASE 3: PRD Construction

Generate the entire PRD in one pass. Do not ask for section-by-section approval — present the full document.

**Golden Rule:** If the user gave a specific answer, use it. If not, infer concrete details from the domain — never fall back to generic placeholder text like "TBD" or "depends on requirements."

**Feature IDs:** Every feature in Sections 5, 6, 8, and 9 gets a unique ID `F01, F02, ...F99`, zero-padded, sequential, no gaps. Sections 1-4 and 7 use descriptive names only. Aim for 5-15 features; fewer than 3 means grouping is too coarse, more than 20 means consolidate.

**Use the template** from `references/<project-type>.md` for examples of what "specific" looks like in this domain.

#### The 9 Sections (in this exact order)

1. **Executive Summary** — 2-3 paragraphs: what is it, for whom, core value, how it works at a high level
2. **Problem and Opportunity** — 3-5 pain categories (bold title + bullets with quantified impact when possible), then how the product solves each one
3. **Target Audience** — primary user profiles (as many as the product genuinely needs, not a fixed number); omit "Behavioral Profile" subsection if only 1 persona
4. **Objectives** — 3-5 objectives with action verbs in bold; each gets a measurable success metric with a specific number and measurement condition
5. **User Stories** — grouped by feature ID, in `### F01. <Feature Name>` headers; one bullet per story in the form *"As a `<user>`, I want `<action>` so that `<outcome>`"*. For backend/system features, use *"As the system, ..."*. Generate as many as the feature requires.
6. **Functionalities** — see "Section 6 Structure" below
7. **Out of Scope** — grouped by category, what the product will NOT do in this version
8. **Dependency Graph** — see "Section 8 Structure" below
9. **Acceptance Criteria** — see "Section 9 Structure" below

#### Section 6 Structure

Each feature appears as `### F01. <Feature Name>`. Inside, use these blocks in this order, **omitting any that don't apply**:

1. **Consumes** — functional data this feature needs from other features. Reference by feature ID. Semi-technical level (name the business objects and key fields, not programming types). Never list auth/session.
2. **Provides** — data this feature exposes to others, with `(used by FXX, FYY)` parens. Group entries: same data → multiple consumers in one entry; different data → separate entries.
3. **Core Scope** — only when the feature has mixed-priority capabilities. Lists the minimum capabilities for the feature to fulfill its primary purpose.
4. **Full Scope additions** — only paired with Core Scope. Capabilities that enhance the feature beyond the core.
5. **Capabilities** — specific limits (sizes like 2GB, quantities like 20 items, deadlines like 5h SLA), formats, business rules. **Required.**
6. **Experience** — detailed user flow with fields, validations, visual feedback, states, messages. **Required.**
7. **Error Handling** — 3-5 failure scenarios with specific messages. Include ONLY when the feature involves at least one of:
   - Authentication/authorization
   - Payments or financial operations
   - Data loss risk (create, upload, delete, mutate persistent state)
   - Security-sensitive operations
   - Long-running or irreversible operations with partial-failure risk

   Skip for read-only/display features where failure just means retry.

**Never** write generic descriptions. Always include specific numbers, formats, and concrete flows. The template in `references/` shows what "concrete" looks like for this project type.

#### Section 8 Structure

Five numbered parts. Part 2 is conditional. When omitted, **keep the remaining numbers stable** (Part 1, Part 3, Part 4, Part 5).

**Part 1: Dependency Table**

| # | Feature | Priority | Dependencies |
|---|---------|----------|--------------|

- Every feature from Section 6 appears exactly once
- **Topological order** — every ID in the Dependencies column appears in a row ABOVE the current row
- Dependencies column: comma-separated IDs (AND semantics), or `None` for roots
- `Dependencies` is always a **superset** of `Consumes` (it also includes infrastructure dependencies like auth)
- Priority: integer 1-3, reflects the importance of the feature's **minimum viable version** (Core Scope if defined, otherwise the full feature)
- Tie-break within same dependency set: lower ID first
- Only AND semantics — if a feature could use either of two alternatives, pick the primary and note the alternative in Section 6

**Part 2: Foundation Features** (only when applicable)

A feature is Foundation if its **primary purpose** is to set up shared project infrastructure — scaffolding, base layout, ORM/db setup, auth wiring, routing conventions, global styling, CI setup. A feature with a user-facing primary purpose is NOT Foundation even if it touches shared files.

A useful test: would implementing this feature require running scaffolding/initializer commands or configuring framework-level dependencies? If yes, it's Foundation.

Format:

```markdown
### Foundation Features
These features set up shared project infrastructure. In a greenfield project they must be implemented sequentially before or alongside any feature that depends on them:
- **F<ID> <Name>** — <what shared infrastructure this contributes>
```

Omit Part 2 entirely when no feature qualifies (e.g., when extending a mature codebase).

**Part 3: Execution Waves**

Mechanical calculation from Part 1:
- Wave 1 = every feature with `Dependencies: None`
- Wave N = every feature whose dependencies are all covered by waves 1..N-1
- Formally: `wave(feature) = max(wave(dep) for dep in dependencies) + 1`

Within a wave: sort by priority ascending (1, 2, 3), tie-break by feature ID ascending.

Format:

```markdown
### Execution Waves
Features within the same wave can be built in parallel. A wave starts only after every feature in earlier waves is complete.

**Note:** Foundation features (see "Foundation Features" above) cannot run in parallel in a greenfield project even if they appear together in a wave — they share scaffolding files and must be implemented sequentially until the base is in place.

- **Wave 1**: F01
- **Wave 2**: F02
- **Wave 3**: F03, F05
- **Wave 4**: F04
```

Include the "Note:" line **only** when Part 2 was emitted.

**Part 4: Priority Legend**

Always include this exact block:

```markdown
### Priority levels
- **1** = Essential — product does not work without it
- **2** = Important — significant value addition
- **3** = Desirable — incremental improvement
```

**Part 5: Mermaid Diagram**

```mermaid
graph TD
  F01[Auth] --> F02[Upload]
  F02 --> F03[Processing]
```

- `graph TD` (top-down)
- Node labels: feature ID + 1-2 word name
- `A --> B` means "A must be implemented before B" (A is prerequisite of B)
- Edges must correspond exactly to the Dependencies column — the table is the source of truth, the diagram is the visualization

#### Section 9 Structure

Per-feature criteria first, then a **Cross-Feature Integration** block at the end.

Each criterion:
- Verifiable (testable: pass/fail)
- Specific (no ambiguity)
- Covers both success AND failure paths

Format: `### F01. <Feature Name>` headers, `- [ ] <criterion>` bullets.

**Cross-Feature Integration block** — at the end, derive one or more criteria from each `Consumes` declaration in Section 6. Each criterion tests that data actually flows between features as declared. Features with no Consumes generate no integration criteria.

---

### PHASE 4: Validation (INTERNAL)

Before saving, run this checklist mentally. If any item fails, fix the PRD and re-check. Repeat up to 3 times. If issues persist, stop, report them to the user, and ask for guidance.

**Structural consistency**
- [ ] Each feature in Section 6 appears exactly once in Section 8 table (and vice versa)
- [ ] Each feature in Section 6 has stories in Section 5
- [ ] Each feature in Section 6 has acceptance criteria in Section 9
- [ ] No contradictions between Section 6 and Section 7 (Out of Scope)
- [ ] Each objective (Section 4) has metrics with specific numbers
- [ ] Each problem (Section 2) has a corresponding solution in Section 6

**Dependency graph integrity**
- [ ] No orphan dependencies — every ID in Dependencies column exists in `#` column
- [ ] No circular dependencies (graph is a DAG)
- [ ] Topological order — no row references a dependency that appears below it
- [ ] Tie-breaking — lower ID first when otherwise tied
- [ ] Mermaid edges match the Dependencies column exactly
- [ ] `Dependencies` is a superset of every `Consumes` reference in Section 6

**Execution Waves integrity**
- [ ] Every feature appears in exactly one wave
- [ ] Each feature's wave = `max(wave of each dep) + 1`; Wave 1 = features with no deps
- [ ] Within each wave: features ordered by priority ascending, then by feature ID

**Foundation Features integrity** (only when Part 2 is present)
- [ ] Every listed Foundation feature exists in the dependency table
- [ ] Foundation features are listed in topological order
- [ ] Each has a short description of what shared infrastructure it contributes
- [ ] The Execution Waves "Note:" about foundation serialization is included

**Integration contracts**
- [ ] Every `Consumes` has at least one criterion in the Cross-Feature Integration block
- [ ] Features listed as `(used by FXX)` in Provides have corresponding `Consumes` entries
- [ ] Field-level consistency — every data item in a `Consumes` is explicitly covered by the matching `Provides` (same name, or Provides uses a clearly broader term that names the field). If not, expand the Provides entry.

**Core / Full Scope consistency**
- [ ] Full Scope additions block only appears in features that also have a Core Scope block
- [ ] Core Scope only used for features with mixed-priority capabilities
- [ ] Priority in dependency table reflects Core Scope (not Full Scope) when both exist

---

### PHASE 5: Save the PRD

1. Ensure `OUTPUT_FOLDER` exists: `mkdir -p {OUTPUT_FOLDER}`. If creation fails, report the error and stop.
2. Write the PRD to `{PRD_PATH}`.
3. Read `{PRD_PATH}` back and verify it contains both `## 1. Executive Summary` and `## 9. Acceptance Criteria`. If missing or empty, regenerate and re-save.
4. The PRD must have **exactly 9 sections**. It must **never** include "Validation", "Next Steps", checklists at the top, an ID header, date, or version.
5. The file must start with the product title as H1, then `## 1. Executive Summary` immediately.
6. Tell the user the exact file path and a one-line summary of what was generated (number of features, project type).

---

## FINAL GUIDELINES

**Always**
- Write the entire PRD in English
- Consider existing project patterns when present
- Include specific numbers (limits, deadlines, quantities)
- Use feature IDs in Sections 5, 6, 8, 9
- Order Section 6 blocks: Consumes/Provides → Core/Full Scope → Capabilities → Experience → Error Handling
- Make `Dependencies` a superset of `Consumes`
- Order the dependency table topologically
- Compute Execution Waves mechanically — do not hand-pick
- Derive Cross-Feature Integration criteria from Consumes blocks
- Maintain consistency: Problem → Solution; Feature → Stories → Functionalities → Criteria
- Validate internally before saving
- Start the PRD with the product title (H1) — no ID/date/version header

**Never**
- Add sections beyond the 9
- Write generic feature descriptions
- Force a fixed number of personas (derive from real audience diversity)
- Force a fixed number of stories per feature (derive from feature complexity)
- Include forward references in the dependency table

---

## EDGE CASES

**Empty/minimal description** — ask for more context if under ~20 words, or if the description is vague like "a tool to manage things"

**Output folder doesn't exist** — try `mkdir -p`; if it fails, report and stop

**Project name has special characters** — kebab-case for the filename; keep the original name in the H1 title

**Isolated feature (no deps, no dependents)** — still include in the table with `None`, still include in the Mermaid as a standalone node, and question during Phase 2 whether the isolation is real

**Circular dependency** — break by identifying which edge is a "soft" relationship (e.g., UI convenience, not a data requirement); if it can't be broken, flag during Phase 2

**Features with 4+ dependencies** — verify each is a genuine functional data requirement, not a "nice to have before"; trim aggressively

---
name: spec-writer
description: |
  Generate implementation-ready technical specifications (spec.md) and execution plans
  (plan.md) for one or more features defined in a PRD, by analyzing the project codebase,
  reading the relevant PRD blocks, and either interviewing the user (single-feature mode)
  or auto-accepting recommendations (batch mode). Supports batch generation of multiple
  features from the same wave in parallel via sub-agents. Use this skill whenever the
  user invokes `/spec-writer`, or asks for: "spec", "technical spec", "implementation
  plan", "spec out", "design doc", "tech design", "implementation roadmap", "feature
  spec", "scope a feature", "plan the implementation of FXX", "spec wave N", or anything
  that translates the WHAT of a PRD into the HOW of implementation. Default to using this
  skill whenever the user has a PRD in hand and is about to start coding a specific feature.
---

# Spec Writer

Generate two implementation-ready documents per feature, derived from the project's PRD and existing codebase patterns:

1. **`spec.md`** — technical specification (7 sections: overview, architecture, decisions, components, API contracts, data model, testing strategy)
2. **`plan.md`** — implementation roadmap (phases with numbered, high-level steps)

The skill has two modes that share the same internal flow:

- **Single-feature mode (default)** — one feature, interactive interview, the user signs off on technical decisions before generation. Triggered by single-feature input like `F03` or `Video Upload`.
- **Batch mode** — multiple features from the same wave, parallel sub-agents, no interview (Auto-Accept Policy). Triggered automatically by inputs like `F01 F02 F03`, `wave 3`, or `wave 3 F04`.

Output location: `docs/<feature-id>-<kebab-name>/spec.md` and `docs/<feature-id>-<kebab-name>/plan.md`.

The template used to render both files lives at `references/feature-template.md`. **Read it before generating documents** — Section 4 of the spec onwards depends on the exact format conventions defined there (Mermaid quoting rules, table shapes, JSON examples, plan step format).

---

## Invocation

```
/spec-writer <free-form input>
```

The input can be:
- A single feature ID: `F03`
- A single feature name: `Video Upload`
- Multiple feature IDs (triggers batch mode): `F01 F02 F03`
- A wave reference (triggers batch mode): `wave 3`
- A mix within the same wave (triggers batch mode): `wave 3 F04`
- An explicit PRD path plus a feature reference: `docs/PRD.md F03`

If the user invokes via natural language ("write a spec for F03", "implement F07"), treat the message body as the input.

---

## PRD is mandatory

If no PRD exists in the project, stop and direct the user to `prd-writer`:

> "Spec generation requires a PRD. I couldn't find one in this project. Run `/prd-writer` to generate one first."

Do not fall back to writing an unstructured spec — the PRD is the source of truth for scope, Consumes/Provides, Capabilities, Experience, Error Handling, and acceptance criteria. Without it, the spec is guesswork.

---

# SINGLE-FEATURE MODE (Steps 1–6)

Used when the input resolves to exactly one feature.

## Step 1 — Resolve Input and Pre-Analysis

### 1.1 Identify the PRD and target feature

- **Locate the PRD.** Honor an explicit path if the user gave one. Otherwise look in `docs/PRD.md`, `PRD.md`, `docs/prd/*.md`, and similar conventional locations. If multiple plausible PRDs exist, ask the user which one.
- **Identify the target feature.** Match by ID first, then by name. If the name match is ambiguous (e.g., "upload" matches F03 and F11), list the candidates and ask the user to disambiguate.
- **If the referenced feature does not exist**, list the available features from PRD Section 8 and ask.

### 1.2 Check dependency readiness and Foundation state

Read PRD Section 8 (Dependency Graph).

**Dependency readiness** — for every ID in the target feature's `Dependencies` column, check whether the codebase appears to have it implemented (source files matching the feature's scope). If any dependency is unimplemented, warn:

> "F<target> depends on F<dep> (not yet implemented). Continue anyway?"

Proceed only on explicit confirmation.

**Foundation state detection** — applies only if the PRD has a Foundation Features subsection in Section 8. The correct greenfield signal is **whether each Foundation feature's characteristic output files exist** — not the mere presence of generic project markers. A scaffolding tool (`create-next-app`, `rails new`, `django-admin startproject`, etc.) creates `package.json` / `Gemfile` / `manage.py` immediately, but the PRD's Foundation features may still be unimplemented.

For each Foundation feature, look for the artifact it is supposed to produce: an ORM schema/migration for a database Foundation, a session/middleware module for an auth Foundation, a root layout/template for a layout Foundation, etc. — adapted to the stack in use.

Classify the codebase:
- **Greenfield** — zero Foundation features implemented yet
- **Partial Foundation** — some implemented, some pending
- **Foundation complete** — every Foundation feature implemented

Apply the matching scenario:

| Codebase state | Target is a pending Foundation feature | Target is something else |
|---|---|---|
| Greenfield | Proceed without extra warning (expected path) | Warn: "Greenfield project — F<target> isn't Foundation. Foundation features F<...> set up shared infrastructure and should come first. Recommend starting with F<first-foundation>. Continue anyway?" |
| Partial Foundation | Proceed without extra warning | List pending Foundations and warn: "Foundation features F<...> are not yet implemented. Implementing F<target> before these may create scaffolding conflicts. Continue anyway?" |
| Foundation complete | N/A | Skip Foundation-specific checks; normal dependency check is enough |

### 1.3 Codebase Pattern Discovery — two layers

Mandatory whenever the codebase is non-empty. Run before the Step 2 interview.

The purpose is so your spec matches the project's existing patterns instead of inventing new ones — readers should not be able to tell whether the spec was written by a human or by you.

**Layer 1 — Baseline (a floor, not a ceiling).** Observable patterns across these stack-agnostic categories:

- Runtime and language
- Framework and project layout
- Database and data access (ORM, query layer, raw SQL, NoSQL)
- Authentication strategy and library
- API or entry-point style (REST, GraphQL, RPC, CLI, job queue, event handler) and response/error format
- Validation approach (typed schemas, runtime validators, manual checks)
- Testing framework and style (unit and integration)
- Error handling (exceptions, Result types, error codes, panic/recover)
- Folder structure and naming conventions

**Layer 2 — Broad exploration (also mandatory).** Beyond the baseline, capture any additional pattern you observe: architectural decisions, codebase idioms, recurring abstractions, logging/observability, config management, deploy conventions, internationalization, accessibility, anything. Don't restrict yourself to the baseline list. A thorough report in a medium project typically surfaces 8–15 patterns.

### 1.4 Empty codebase handling

If the codebase is empty or only has scaffolding with no real implementation, skip 1.3 and plan to ask transversal stack questions inline during Step 2. These questions are asked only on the **first feature** — subsequent features will find the answers in the codebase.

### 1.5 Read the PRD feature data

Extract everything the PRD says about this feature — this is your primary context for the spec:

- Feature name and ID
- `Consumes` block (if present)
- `Provides` block (if present)
- `Core Scope` block (if present)
- `Full Scope additions` block (if present)
- `Capabilities`
- `Experience`
- `Error Handling` (if present)
- Section 9 per-feature acceptance criteria
- Section 9 Cross-Feature Integration criteria that reference this feature (either as consumer or provider)

### 1.6 Present understanding to the user

```
Based on my analysis, I understand you want to implement:

**Feature:** F<ID>. <Name>
**Technical Summary:** <1-2 sentences derived from PRD Capabilities + Experience>
**Observed codebase patterns:** <Layer 1 + Layer 2 summary, or "empty codebase — will bootstrap">
**PRD context loaded:** Consumes, Provides, Core Scope, Full Scope, Capabilities, Experience, Error Handling, acceptance criteria

I need to clarify some technical decisions that the PRD and codebase don't already answer.
```

---

## Step 2 — Interview

Walk down each branch of the design tree, resolving decisions one at a time. **One question per turn**, each accompanied by your recommended answer so the user can confirm or override quickly.

**Scope question (ask first when applicable).** If the feature has both `Core Scope` AND `Full Scope additions` blocks in the PRD: *"Should the spec cover Core Scope only, or Core + Full Scope additions?"* If only one block (or neither) is present, skip this question and assume the full feature scope.

**Anti-redundancy rule.** Don't ask anything that's already answered by:
- The PRD feature definition (Consumes, Provides, Core Scope, Capabilities, Experience, Error Handling)
- The PRD acceptance criteria for this feature
- Codebase patterns from Step 1.3
- An existing spec for another feature in the same project (when relevant)

Focus the interview on what the PRD and codebase **do not** answer: internal architecture, database column/index/constraint details, endpoint signatures, validation rules not specified in Capabilities, naming of new files, library choices when no pattern is established, edge cases not covered by Error Handling.

**Partial PRD specifications.** When the PRD mentions a capability but omits a technical detail (e.g., "chunked upload" without a chunk size), ask for the missing detail rather than assuming a default silently.

**Empty codebase bootstrap.** If Step 1.4 flagged empty codebase, ask transversal stack questions during this step (framework, ORM, auth, API style, validation, testing, error handling, folder structure).

---

## Step 3 — Summary and Assumptions

After receiving answers:

- Summarize the technical decisions made
- List assumptions derived from the PRD, codebase patterns, and interview answers
- Note which PRD blocks informed which parts of the spec (traceability — helps the reader trust the spec)

---

## Step 4 — Generate Documents

Announce: *"Generating two documents: SPEC and PLAN..."*

**Classify complexity** before generating:

| Complexity | Criteria |
|---|---|
| `trivial` | Single component, no API changes, no DB changes, no integrations |
| `simple` | Few components, 1–10 endpoints, slight DB schema changes, no integrations |
| `medium` | Multiple components, 11–30 endpoints, regular DB schema changes, basic integrations |
| `complex` | Multiple layers, 30+ endpoints, complex DB migrations, external services |

Use `references/feature-template.md` for the exact format — section depth, table shapes, Mermaid conventions, plan step format, and complexity-based scaling all live there.

### 4.1 Generate the SPEC

- Scale section depth per complexity (see template)
- For `trivial`/`simple` features, you may skip API Contracts and Data Model if not applicable
- For `medium`/`complex`, all 7 sections are required
- Include JSON request/response examples in Section 5
- Include full schema, indexes, constraints, and a SQL migration example in Section 6
- Include test file paths and specific test function names in Section 7

**PRD → SPEC mapping (apply consistently across every spec):**

| PRD block | Spec.md destination |
|---|---|
| `Consumes` | Section 1 Scope (input contracts) + Section 5 API Contracts (if input arrives via API) |
| `Provides` | Section 1 Scope (output contracts) + Section 5 API Contracts (if output is exposed via API) |
| `Core Scope` | Section 1 Scope → "Included" |
| `Full Scope additions` | Section 1 Scope → "Deferred" (when user picked Core only) or "Included" (when user picked Core + Full) |
| `Capabilities` | Section 1 Scope → business rules; Section 4 Components → responsibilities |
| `Experience` | Section 1 Scope → UX flow; Section 4 Components for UI files |
| `Error Handling` | Distributed across Section 5 (per-endpoint error codes) and Section 7 (failure-path tests) |
| PRD Section 9 per-feature acceptance criteria | Section 7 Testing Strategy → acceptance tests |
| PRD Section 9 Cross-Feature Integration criteria referencing this feature | Section 7 Testing Strategy → integration tests |

### 4.2 Generate the PLAN

- Prerequisites section (tools, env vars, configs)
- Phases with numbered steps, format `**N. Component** — high-level paragraph (1-3 sentences)`
- Numbering is continuous across phases (1, 2, 3, ... not 1.1, 1.2, 2.1)
- Steps describe WHAT to do, reference the spec for HOW
- Plan steps are always high-level regardless of complexity — only the **number** of phases/steps scales

Announce: *"Both documents ready. Proceeding to save..."*

---

## Step 5 — Validate and Save

Before saving, check:

**SPEC**
- [ ] Required sections present (all 7 for medium/complex; API/Data Model may be skipped for trivial/simple when not applicable)
- [ ] Component Overview (Section 4) has complete file paths
- [ ] API Contracts have JSON examples (when included)
- [ ] Data Model has column types, indexes, constraints (when included)
- [ ] Testing Strategy names specific test functions, not just file paths
- [ ] PRD blocks are mapped per the PRD → SPEC table
- [ ] Every `Consumes` / `Provides` from the PRD is reflected in Scope or API Contracts
- [ ] Every Cross-Feature Integration criterion from PRD Section 9 referencing this feature appears as an integration test in Section 7

**PLAN**
- [ ] Steps numbered continuously across phases
- [ ] Format `**N. Component** — high-level paragraph (1-3 sentences)`
- [ ] Steps describe WHAT, not HOW (no types, columns, method signatures)

Save to `docs/<feature-id>-<kebab-name>/spec.md` and `docs/<feature-id>-<kebab-name>/plan.md`. Create the folder if it does not exist. Read both files back to verify they contain expected headings and are not empty/corrupt.

**Kebab-case rule.** Lowercase the feature name, replace spaces with hyphens, strip characters outside `[a-z0-9-]`. Examples:

- `F03. Video Upload` → `docs/F03-video-upload/`
- `F07. Background Video Processing Pipeline` → `docs/F07-background-video-processing-pipeline/`

---

## Step 6 — Output Result

Tell the user:
- Path to `spec.md` and `plan.md`
- The complexity level you classified
- Number of phases in the plan and total number of steps

---

# BATCH MODE

Used when the input resolves to multiple features in the same wave.

Batch mode is a thin orchestration wrapper around Steps 1–6: sub-agents execute the full single-feature flow per feature, and the orchestrator only resolves input, validates, dispatches, and reports. The reason batch mode exists is that wave-level work has natural parallelism — features in the same wave have no dependencies on each other, so they can be spec'd simultaneously without coordination overhead.

## Activation

Triggered automatically when the input matches any of:
- Multiple feature IDs: `F01 F02 F03`
- A wave reference: `wave 3`
- A mix within the same wave: `wave 3 F04`
- Multiple feature names, or names mixed with IDs, when all resolve to the same wave

Single-feature input stays on the interactive flow.

## Same-wave rule

All features in a batch must belong to the same wave (per PRD Section 8 Execution Waves).

- Cross-wave input (`wave 3 wave 4`, or `F04 F05` where they sit in different waves) is rejected:
  > "Features from different waves cannot be generated in the same batch. Later-wave specs are richer when generated after earlier waves are implemented, so the codebase has more patterns to observe. Run wave N first."
- `wave N` mixed with extra feature IDs/names is allowed only if every listed feature belongs to wave N.
- Unknown wave number → reject, listing the available waves from Section 8.
- Unknown feature ID/name → reject, listing the available features.

## Orchestration flow

Step 1 is adapted for the batch context as described below. Steps 2–6 run inside each sub-agent, under the Auto-Accept Policy.

### B.1 Resolve the batch

- **Locate the PRD** per Step 1.1 rules. If no PRD, stop and direct the user to `prd-writer`. If multiple plausible PRDs, ask which one — this is the first possible interactive pause.
- **Parse input** into a list of target features (expand waves, merge lists, deduplicate).
- **If the PRD has no Execution Waves subsection** in Section 8 and the input references a wave, reject:
  > "Wave references require an 'Execution Waves' subsection in Section 8 of the PRD, which this PRD does not have. Use feature IDs directly or update the PRD."

  Do not synthesize waves.
- **If any feature name is ambiguous** (matches multiple features), list the candidates and ask for disambiguation — this is the second possible interactive pause before the consolidated plan.
- **If any feature ID or name does not exist**, reject with the list of available features.
- **Validate the same-wave rule.**
- For each target, check whether `docs/<feature-id>-<kebab-name>/spec.md` already exists. Mark those as "already has spec".

### B.2 Greenfield and Foundation classification

Apply the Foundation state detection from Step 1.2 once across the whole batch. Classify each target as:

- **Foundation, not implemented** → must run sequentially (shared scaffolding prevents parallelism)
- **Non-Foundation, or Foundation already implemented** → eligible for the parallel pool

### B.3 Dependency readiness

For each target, check PRD dependencies. If a dependency is unimplemented AND not itself in the current batch, mark the feature as "dependency missing — will abort". Dependencies satisfied by another feature in the same batch are acceptable (the user picks the implementation order later).

### B.4 Present the consolidated plan and await confirmation

```
Batch plan for <input>:
- F04 Video Library (Core only) — new
- F07 Background Processing Pipeline (full scope) — already has spec (skip / regenerate?)
- F12 Administration Panel (full scope — no Core/Full split) — new

Mode: parallel (3 sub-agents)            # or "sequential (Foundation detected)"
Codebase state: Foundation complete      # or greenfield / Partial Foundation
Auto-accept: all spec-writer recommendations will be applied
Destination: docs/F04-video-library/, docs/F07-background-processing-pipeline/, docs/F12-administration-panel/

OK to proceed? (yes/no)
```

**Per-feature scope tag:**
- `(Core only)` — feature PRD has both Core Scope and Full Scope additions (Auto-Accept picks Core)
- `(full scope)` — feature PRD has only one of the scope blocks, so Core and Full are the same
- `(full scope — no Core/Full split)` — feature PRD has neither block; entire feature is in scope

**Per-feature status tag:** `new`, `already has spec (skip / regenerate?)`, `dependency missing — will abort`, `Foundation, will run sequentially`, `already implemented (Foundation), skipping`.

Proceed only on explicit "yes". On "no" or any negative/ambiguous response, abort cleanly — no sub-agents dispatched, no files created. The user re-invokes with adjusted input. Features marked "already has spec" are skipped by default; the user can explicitly opt in to regeneration in the confirmation response (e.g., "yes, regenerate F07").

### B.5 Dispatch sub-agents

- **Sequential phase (Foundations only, when greenfield or Partial Foundation):** dispatch Foundation sub-agents one at a time, waiting for each to complete, in PRD Section 8 order.
- **Parallel phase:** dispatch all remaining sub-agents in a single message with multiple Agent tool calls. No concurrency cap.

Each sub-agent prompt must include:
- Target feature ID and the resolved PRD path
- Instruction to execute Steps 1–6 of this SKILL.md for that feature
- The Auto-Accept Policy (below), replacing the Step 2 interview
- Reminder to save `spec.md` and `plan.md` per Step 5

Each sub-agent runs its own Pattern Discovery (Step 1.3) independently — Pattern Discovery is not shared, because the cost of running it twice is much lower than the cost of stale or skewed shared context.

### B.6 Collect and report

Wait for every sub-agent to finish. Sub-agent failures are isolated — other sub-agents continue. Failed features can be re-run individually.

```
Batch complete: 3/4 features generated successfully
✓ F04 → docs/F04-video-library/
✓ F07 → docs/F07-background-processing-pipeline/
✓ F12 → docs/F12-administration-panel/
✗ F05 → failed: <reason>
```

## Auto-Accept Policy

Each sub-agent skips the Step 2 interview and applies these defaults for what the interview would otherwise have surfaced. Every applied default MUST be documented under an "Assumptions" or "Decisions" subsection of the spec, so the user can review and correct later.

| Decision | Default |
|---|---|
| Scope (Core vs Core+Full, when both blocks exist) | Core only |
| Technical decision with a clear spec-writer recommendation | Apply the recommendation |
| Dependency not yet implemented (Step 1.2 warning) | Cannot occur — orchestrator handled in B.3; sub-agent never receives a feature with an unmet external dependency |
| Greenfield Foundation warnings (Step 1.2 Scenarios 2/3) | Cannot occur — orchestrator handled in B.2 |
| Feature requires new technology not present in the codebase | Auto-confirm; document the new dependency in the spec's Decisions section |
| Multiple conflicting patterns in the codebase | Pick the most frequent (most recent when tied); document the choice |
| Ambiguous feature reference | Cannot occur — orchestrator handled in B.1 |
| Empty codebase bootstrap | Industry best practices for the detected stack (or the scaffolding that exists); document every bootstrap choice |
| Partial PRD specifications (capability mentioned, detail omitted — e.g., "chunked upload" without chunk size) | Apply an industry-standard default for the missing detail; document explicitly. Do NOT block. |
| Description too vague (feature definition leaves many decisions open) | Apply best-practice defaults for each open decision; document them explicitly. Never silently infer without recording the assumption. |
| No codebase patterns found (codebase non-empty but Pattern Discovery returned nothing) | Industry best practices for the detected stack; document explicitly |

All other spec-writer rules (PRD-driven content, codebase pattern adherence, validation, kebab-case naming, file structure) apply unchanged.

---

# RULES

**Precedence.** When a feature is running in Batch Mode, the `(Batch Mode)` rule groups below override conflicting rules in the general `Always`/`Never` lists — most notably, Batch Mode overrides the interview-related rules. Everything else still applies.

**Always**
- Generate TWO files (`spec.md` and `plan.md`) in `docs/<feature-id>-<kebab-name>/`
- Validate both documents before saving
- Run Pattern Discovery in two layers (baseline + broad) when the codebase is non-empty
- Read the target feature from the PRD and use Consumes / Provides / Core Scope / Full Scope / Capabilities / Experience / Error Handling / acceptance criteria as primary context
- Skip interview questions whose answers are already in the PRD, the codebase, or previous specs
- Apply the PRD → SPEC mapping consistently across all features
- Preserve the iterative interview style (single-feature mode): one question at a time, walk the decision tree, include a recommended answer

**Never**
- Put actual code in the spec (describe structure only)
- Put architecture decisions in the plan (those belong in the spec)
- Include time estimates
- Create dedicated testing phases in the plan
- Include Feature ID / Date / Version metadata at the top of either document
- Include implementation details in plan steps (data types, columns, methods, validation rules)
- Proceed without a PRD — direct the user to `prd-writer` if it's absent
- Re-ask questions whose answers are observable in the codebase or stated in the PRD
- Restrict Pattern Discovery to the baseline checklist — the baseline is a floor, not a ceiling

**Always (Batch Mode)**
- Validate the same-wave rule before dispatch; reject cross-wave batches
- Present a consolidated plan and await explicit confirmation before dispatching sub-agents
- Skip features whose `spec.md` already exists, unless the user explicitly requests regeneration
- Run Foundation features sequentially when the codebase is greenfield or Partial Foundation
- Apply the Auto-Accept Policy inside each sub-agent instead of running an interview

**Never (Batch Mode)**
- Mix features from different waves in the same batch
- Dispatch Foundation features in parallel when any Foundation is still unimplemented
- Cancel running sub-agents because another sub-agent failed
- Share a single Pattern Discovery across sub-agents — each runs its own

---

# EDGE CASES

**Batch Mode precedence.** Any edge case below instructing a sub-agent to "ask the user", "confirm with the user", or "go deeper in the interview" is overridden by the matching row of the Auto-Accept Policy. Sub-agents never pause to ask. Orchestrator-level edge cases (multiple PRDs, ambiguous feature reference, dependency warnings) are resolved once in B.1–B.3 before dispatch.

**No PRD found** — stop; direct the user to `prd-writer`. Do not run the skill without a PRD.

**Feature not found in PRD** — list available features from PRD Section 8 and ask which was intended.

**Ambiguous feature reference** — list candidates, ask for disambiguation.

**Multiple PRD files in the project** — ask the user which PRD to use.

**Dependency not yet implemented** — warn ("F<X> depends on F<Y>, not yet implemented. Continue anyway?") and proceed only on confirmation. The spec can still be generated; implementation order is the user's decision.

**Empty / scaffolded-only codebase (first feature)** — skip Pattern Discovery; ask transversal stack questions inline in Step 2. Subsequent features find the answers in the codebase.

**PRD has no Core Scope / Full Scope blocks** — skip the scope question; assume full feature scope.

**PRD only has Core Scope (no Full Scope additions)** — assume scope = Core; do not ask.

**Description too vague** — go deeper in the interview rather than assuming defaults silently.

**No codebase patterns found (but codebase non-empty)** — ask the user to confirm industry best practices or provide a reference codebase.

**Feature requires new technologies not present in the codebase** — list new dependencies, ask the user to confirm, document in Decisions.

**Multiple conflicting patterns in the codebase** — present both, ask which to follow, document the choice.

**Cross-wave batch input** — reject. Point to PRD Section 8. Explain that waves run sequentially so the codebase accumulates patterns between waves. Do not auto-split into two batches — the user should run the earlier wave, implement it, then run the next.

**Unknown wave reference** — list the available waves from PRD Section 8 and ask.

**Batch contains a feature already spec'd** — the consolidated plan flags it; default is skip. User can request regeneration explicitly.

**Batch contains a feature whose external dependency is not implemented** — mark "dependency missing — will abort"; generate specs for the rest; report the aborted one in B.6. Dependencies satisfied by another feature in the same batch do not count as missing.

**Batch with multiple Foundation features in a greenfield project** — Foundations run sequentially in PRD Section 8 order. The consolidated plan states this explicitly ("Mode: sequential (Foundation detected)"). Non-Foundation features in the same batch still run in parallel after the Foundations finish.

**Sub-agent failure in batch** — other sub-agents continue. Final report lists successes and failures with reasons. Failed features can be re-run individually or as a smaller batch.

**PRD without Execution Waves subsection in batch mode** — wave references (`wave N`) require this subsection. Reject:
> "Wave references require an 'Execution Waves' subsection in Section 8 of the PRD. This PRD does not have one. Use feature IDs directly or update the PRD."

Do not synthesize waves.

**User declines the consolidated plan (responds "no" at B.4)** — abort cleanly. No sub-agents dispatched, no files created, no partial state. User re-invokes with adjusted input.

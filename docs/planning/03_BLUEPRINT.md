# Voltron Mode V1 — Implementation Blueprint

**Date:** May 2026
**Source:** Voltron Mode V1 Specification (docs/planning/02_SPEC.md)
**Repo Discovery:** Librarian audit of Open Brain repo (May 2026)
**Purpose:** Execution-ready chunked build plan for promoting CCF from prompt-level convention to schema-enforced infrastructure.

**What this is:** A sequenced work plan to extend Open Brain with CCF-aware schema, validation, capture, retrieval, and stats — on the two V1 surfaces (Primary MCP Server, REST API).
**What this is NOT:** A redesign, a refactor, a new embedding pipeline, or a multi-surface unification project.

---

## A. Build Strategy

### Strategy Summary

Voltron is a brownfield extension. The existing Open Brain production system stays untouched until implementation is approved. All work happens on a fork/branch. The build follows an inside-out sequence:

1. **Schema first** — add the new columns and update the upsert RPC. This is the foundation everything else depends on.
2. **Validation second** — build the CCF validation logic that the Edge Function enforces on capture. This is a pure function layer — testable in isolation before wiring into any surface.
3. **Capture third** — wire CCF parameters into the Primary MCP Server's `capture_thought` tool, passing through validation before hitting the database.
4. **Retrieval fourth** — extend `search_thoughts`, `list_thoughts`, and `thought_stats` on the Primary MCP Server with CCF filter parameters.
5. **REST surface fifth** — port the same capture and retrieval extensions to the REST API.
6. **Tool description sixth** — update MCP tool descriptions to self-document the CCF taxonomy. This is the "re-teach elimination" deliverable.
7. **Integration verification last** — end-to-end testing across both V1 surfaces.

### Why This Sequence

Schema must exist before validation can reference real column types. Validation must exist before capture can enforce rules. Capture must work before retrieval filters have data to filter. Primary MCP is the highest-traffic surface — prove it there before porting to REST. Tool descriptions come after the tools work, not before.

### Key Architectural Decisions (Pre-Build)

**1. Validation lives in a shared module, not inline.**
The repo discovery confirms logic duplication across surfaces is a first-class risk. Rather than copy-pasting CCF validation into each surface, we create one validation module that both MCP and REST import. This is *not* a refactor of existing logic — it's a new module for new logic only.

**2. Schema changes go through `upsert_thought` RPC.**
The repo discovery confirms all major capture paths call `upsert_thought`. Extending that RPC's parameter signature to accept CCF fields means every surface that already calls it gets CCF column population for free — no per-surface write-path changes needed beyond passing the new params through.

**3. Retrieval filtering is SQL-side, applied before semantic ranking.**
Per spec: filter-then-rank. The `match_thoughts` RPC (used by semantic search) and the listing queries both get optional WHERE clauses for `ccf_layer`, `ccf_type`, and `projects`. No embedding changes. No new vector operations.

**4. Promotion is just a capture with `promoted_from` set.**
No special promotion endpoint. No promotion-specific RPC. A promotion is a `capture_thought` call where `promoted_from` references an existing thought ID. The Edge Function validates that the referenced ID exists. That's it.

### Fork Strategy

- Branch from main: `feature/voltron-v1`
- Existing production Open Brain is not modified during build
- Each chunk is a commit on the branch
- Merge only after full integration verification passes

### Governing Constraints (From Spec)

1. No auth redesign. No schema redesign. No embedding model changes.
2. All new columns are nullable — zero impact on existing data.
3. All new parameters are optional — zero impact on existing calls.
4. The four base metadata types (task/idea/observation/question) are untouched.
5. Deferred surfaces (Agent Memory API, K8s variant, Vercel recipe, OpenClaw plugin) are not modified.
6. Human review gate on all captures is preserved.
7. CCF taxonomy is locked — no runtime interpretation or expansion.

---

## B. Chunked Plan

### Chunk 0 — Discovery: Pre-Build Audit

**Purpose:** Confirm the repo state matches the librarian findings. Verify assumptions about `upsert_thought`, `match_thoughts`, column layout, and existing parameter signatures before writing any code.

**Likely files read (read-only):**
- `schemas/enhanced-thoughts/schema.sql`
- `server/index.ts`
- `integrations/open-brain-rest/index.ts`
- `package.json` / `deno.json` (whichever governs dependencies)

**What the agent reports back:**
1. Current `upsert_thought` RPC signature — every parameter name and type
2. Current `match_thoughts` RPC signature — every parameter name and type
3. Current `thoughts` table column list with types and nullability
4. Current `capture_thought` tool parameter list in `server/index.ts`
5. Current `search_thoughts` and `list_thoughts` tool parameter lists in `server/index.ts`
6. Current REST endpoint parameter handling in `integrations/open-brain-rest/index.ts` for `/capture`, `/search`, `/thoughts`
7. Any existing CCF-related fields, columns, or references (should be none — confirm)
8. Import/module structure — how does `server/index.ts` import dependencies? Is there a shared lib? Or is everything inline?

**Verification method:** Ryan reviews discovery output. BIG BRO cross-references with librarian findings. Discrepancies are flagged before proceeding.

**Stop condition:** Discovery is complete when all 8 items are reported. If any item reveals a structural surprise (e.g., `upsert_thought` doesn't work as expected), the blueprint is re-evaluated before proceeding to Chunk 1.

**Rollback concern:** None — read-only.

---

### Chunk 1 — Schema Extension: New Columns + RPC Updates

**Purpose:** Add `ccf_layer`, `ccf_type`, `projects`, and `promoted_from` columns to the `thoughts` table. Update the `upsert_thought` RPC to accept and store these new fields. Update `match_thoughts` and listing RPCs to accept optional CCF filter parameters.

**Likely files touched:**
- `schemas/enhanced-thoughts/schema.sql` (new migration SQL — may be a new file or appended, depending on how migrations are managed in this repo)

**What gets built:**
1. `ALTER TABLE` to add four nullable columns:
   - `ccf_layer integer` (nullable)
   - `ccf_type text` (nullable)
   - `projects text[]` (nullable)
   - `promoted_from uuid REFERENCES thoughts(id)` (nullable)
2. Updated `upsert_thought` RPC to accept `p_ccf_layer`, `p_ccf_type`, `p_projects`, `p_promoted_from` parameters (all with DEFAULT NULL) and write them on insert/update
3. Updated `match_thoughts` RPC (or a new wrapper) to accept optional `p_ccf_layer`, `p_ccf_type`, `p_project` filter parameters and apply them as WHERE clauses before similarity ranking
4. Updated listing RPC (or inline query) to accept the same optional filters
5. Updated `thought_stats` RPC (or a new stats query) to include CCF breakdowns: count by layer, count by type, count by project

**Verification method:**
- Migration SQL executes cleanly on a fresh/test database
- `upsert_thought` call with CCF fields null produces same result as before (backward compat)
- `upsert_thought` call with CCF fields populated stores values in correct columns
- `match_thoughts` call with no CCF filters returns same results as before
- `match_thoughts` call with CCF filters narrows results correctly
- `thought_stats` returns CCF breakdowns when CCF-classified thoughts exist

**Stop condition:** All six verification items pass. Schema is extended but no application code has changed yet.

**Rollback concern:** LOW. These are additive nullable columns and RPC parameter extensions with defaults. Rollback = drop the new columns and revert the RPC. No existing data or behavior is modified. If the migration is a separate file, rollback is deleting that file and running the inverse DDL.

---

### Chunk 2 — Validation Module: CCF Field Validation Logic

**Purpose:** Create a standalone validation module that enforces all CCF field rules from Spec Section 7. This module is imported by both MCP and REST surfaces — one enforcement point, no duplication.

**Likely files touched:**
- New file: `shared/ccf-validation.ts` (or equivalent path appropriate to the repo's module structure — discovery will confirm the right location)

**What gets built:**
1. A `validateCCFFields` function (or equivalent) that accepts `{ ccf_layer, ccf_type, projects, promoted_from }` and returns either `{ valid: true }` or `{ valid: false, error: { field, provided, expected, validTypesForLayer? } }`
2. Validation rules implemented:
   - Both-or-neither: if `ccf_layer` provided, `ccf_type` required (and vice versa)
   - Layer value: must be 1, 2, or 3
   - Type value: must be one of the 11 defined types
   - Layer-type coupling: type must be valid for the given layer (Layer 1 → `raw`; Layer 2 → `decision`, `failure_surface`, `pattern`, `hypothesis`, `project_state`, `signal`; Layer 3 → `belief`, `principle`, `model`, `constraint`, `vocabulary`)
   - `promoted_from` existence check is **not** in this module (requires DB query — handled at the Edge Function level in the capture path)
   - `projects` type check: must be array of strings if provided
3. The coupling map is a static lookup — the taxonomy is locked, not configurable

**Verification method:**
- Unit-level verification: call the function with every valid layer-type combination → all pass
- Call with every invalid combination → all rejected with correct error shape
- Call with partial CCF (layer only, type only) → rejected
- Call with no CCF fields → passes (backward compat — nothing to validate)
- Call with unknown type → rejected
- Call with layer value outside 1-3 → rejected

**Stop condition:** All validation cases pass. Module exists as a standalone importable unit. No application code has been modified yet.

**Rollback concern:** NONE. This is a new file with no callers yet. Delete the file to rollback.

---

### Chunk 3 — MCP Capture: Wire CCF Into `capture_thought`

**Purpose:** Extend the Primary MCP Server's `capture_thought` tool to accept CCF parameters, validate them through the validation module, and pass them through to `upsert_thought`.

**Likely files touched:**
- `server/index.ts` — `capture_thought` tool definition and handler

**What gets built:**
1. New optional parameters added to `capture_thought` tool definition:
   - `ccf_layer` (integer, optional)
   - `ccf_type` (string, optional)
   - `projects` (string array, optional)
   - `promoted_from` (string/uuid, optional)
2. Handler logic:
   - If any CCF field is present, import and call `validateCCFFields`
   - If validation fails, return structured error (do not call `upsert_thought`)
   - If `promoted_from` is provided, verify the referenced thought ID exists (DB query)
   - If `promoted_from` target doesn't exist, return structured error
   - If validation passes (or no CCF fields provided), call `upsert_thought` with CCF params passed through
3. Existing capture behavior when no CCF fields are provided: **identical to current behavior**

**Verification method:**
- Capture with no CCF fields → works exactly as before (content stored, base metadata classified, embedding generated, CCF columns null)
- Capture with valid CCF fields → thought stored with CCF values in correct columns
- Capture with invalid layer-type combination → rejected with descriptive error
- Capture with partial CCF → rejected
- Capture with `promoted_from` pointing to existing thought → accepted, `promoted_from` column set
- Capture with `promoted_from` pointing to non-existent ID → rejected
- Capture with `projects` array → stored correctly, queryable via `ANY(projects)`

**Stop condition:** All seven verification items pass. MCP capture accepts and validates CCF. Existing non-CCF captures are unaffected.

**Rollback concern:** LOW. Changes are limited to one file. Rollback = revert `server/index.ts` to pre-chunk state. No schema changes, no data changes.

---

### Chunk 4 — MCP Retrieval: Wire CCF Filters Into Search, List, Stats

**Purpose:** Extend `search_thoughts`, `list_thoughts`, and `thought_stats` on the Primary MCP Server with optional CCF filter parameters.

**Likely files touched:**
- `server/index.ts` — `search_thoughts`, `list_thoughts`, `thought_stats` tool definitions and handlers

**What gets built:**
1. New optional parameters on `search_thoughts`:
   - `ccf_layer` (integer, optional)
   - `ccf_type` (string, optional)
   - `project` (string, optional)
2. Handler logic: pass filter params to `match_thoughts` RPC (or equivalent query). Structured filters applied as WHERE clauses → semantic ranking applied within filtered set.
3. Same optional parameters on `list_thoughts`, applied as WHERE clauses on listing query.
4. `thought_stats` extended to include:
   - Count by `ccf_layer` (grouped)
   - Count by `ccf_type` (grouped)
   - Count by `project` (grouped, unnested from array)
   - These are additive to existing stats

**Verification method:**
- `search_thoughts` with no filters → identical to current behavior
- `search_thoughts` with `ccf_layer=2` → returns only Layer 2 thoughts, ranked by similarity
- `search_thoughts` with `ccf_type=decision` → returns only decisions
- `search_thoughts` with `project=FAW` → returns only FAW-tagged thoughts
- `search_thoughts` with multiple filters → intersection (all filters apply)
- `list_thoughts` with same filters → filtered listing
- `thought_stats` → includes CCF breakdowns alongside existing stats

**Stop condition:** All verification items pass. MCP retrieval is CCF-aware. Non-filtered queries are unaffected.

**Rollback concern:** LOW. Same as Chunk 3 — changes limited to `server/index.ts`. Revert the file to rollback.

---

### Chunk 5 — REST Surface: Port CCF to REST API

**Purpose:** Port the same CCF capture and retrieval extensions to the REST API (`integrations/open-brain-rest/index.ts`).

**Likely files touched:**
- `integrations/open-brain-rest/index.ts`

**What gets built:**
1. `/capture` endpoint: accept optional `ccf_layer`, `ccf_type`, `projects`, `promoted_from` in request body. Import and call `validateCCFFields`. Pass through to `upsert_thought` on success.
2. `/search` endpoint: accept optional `ccf_layer`, `ccf_type`, `project` as query/body params. Pass as filters to `match_thoughts` or equivalent.
3. `/thoughts` listing endpoint: same optional filters.
4. Stats endpoint (if exists): include CCF breakdowns.
5. Response shapes: CCF fields included in thought response objects. New fields are additive — existing fields unchanged.

**Verification method:**
- REST `/capture` with no CCF fields → identical to current behavior
- REST `/capture` with valid CCF fields → stored correctly
- REST `/capture` with invalid CCF → rejected with error
- REST `/search` with CCF filters → filtered results
- REST `/search` with no filters → identical to current behavior
- REST `/thoughts` with CCF filters → filtered listing
- Dashboard compatibility check: existing dashboard API calls still return expected response shape (new fields present but ignored)

**Stop condition:** All verification items pass. REST surface is CCF-aware. Dashboard is not broken.

**Rollback concern:** LOW. Changes limited to one file. Revert to rollback. Dashboard backward compat is verified before this chunk is marked complete.

---

### Chunk 6 — Tool Descriptions: Self-Documenting CCF

**Purpose:** Update MCP tool descriptions so that any AI client connecting to Open Brain for the first time can read the tool definition and correctly draft a CCF-structured capture without system prompt instructions.

**Likely files touched:**
- `server/index.ts` — tool description strings for `capture_thought`, `search_thoughts`, `list_thoughts`, `thought_stats`

**What gets built:**
1. `capture_thought` description updated to include:
   - CCF taxonomy summary (three layers, eleven types, coupling rules)
   - Canonical project name list (FAW, RYZE AI, TAO, Open Brain, Big Bro, Operator Core) as soft guidance
   - Promotion triggers as guidance (not enforcement)
   - Clear statement that CCF fields are optional
2. `search_thoughts` description updated to explain CCF filter parameters
3. `list_thoughts` description updated similarly
4. `thought_stats` description notes CCF breakdown availability

**Verification method:**
- Read the tool descriptions cold — as if you're an AI client seeing them for the first time. Can you correctly draft a Layer 2 Decision capture from the description alone? Can you construct a filtered search?
- Tool descriptions are not excessively long — concise enough that token cost is reasonable for AI clients
- No inaccuracies between description and actual behavior

**Stop condition:** Tool descriptions are accurate, complete, and concise. An AI client reading them can operate CCF without external documentation.

**Rollback concern:** NONE. These are string changes in tool descriptions. Revert the strings to rollback.

---

### Chunk 7 — Integration Verification: End-to-End Validation

**Purpose:** Full end-to-end testing across both V1 surfaces. Confirm backward compatibility, CCF capture, CCF retrieval, promotion, stats, and cross-surface consistency.

**Likely files touched:** None. This is a verification-only chunk.

**Verification checklist:**

**Backward Compatibility (Must Pass First)**
- [ ] MCP `capture_thought` with no CCF fields → identical behavior
- [ ] MCP `search_thoughts` with no filters → identical behavior
- [ ] MCP `list_thoughts` with no filters → identical behavior
- [ ] REST `/capture` with no CCF fields → identical behavior
- [ ] REST `/search` with no filters → identical behavior
- [ ] REST `/thoughts` with no filters → identical behavior
- [ ] Existing dashboard loads and functions normally

**CCF Capture**
- [ ] MCP: Layer 1 raw capture with project tag → stored correctly
- [ ] MCP: Layer 2 decision capture → stored correctly
- [ ] MCP: Layer 3 principle capture → stored correctly
- [ ] MCP: Invalid layer-type combo → rejected with descriptive error
- [ ] MCP: Partial CCF (layer only) → rejected
- [ ] REST: Same five checks pass

**CCF Retrieval**
- [ ] MCP: Filter by layer → correct results
- [ ] MCP: Filter by type → correct results
- [ ] MCP: Filter by project → correct results
- [ ] MCP: Combined filters → intersection
- [ ] MCP: Semantic search within filtered set → ranked correctly
- [ ] REST: Same five checks pass

**Promotion**
- [ ] Capture with `promoted_from` referencing existing thought → new thought created, original unchanged
- [ ] `promoted_from` referencing non-existent ID → rejected
- [ ] Promoted thought has its own embedding (generated from its own content)

**Stats**
- [ ] `thought_stats` includes layer breakdown
- [ ] `thought_stats` includes type breakdown
- [ ] `thought_stats` includes project breakdown

**Stop condition:** All checklist items pass. Voltron V1 is functionally complete.

**Rollback concern:** N/A — verification only.

---

## C. Code-Gen Prompts

### Prompt 0 — Discovery: Pre-Build Audit

```
## Task
Read-only audit. Do not modify any files.

## Context
Project: Open Brain
Current work: Voltron Mode V1 — CCF schema extension
Task: Pre-build audit to confirm repo state before implementation

## What I Need You To Find

1. Read `schemas/enhanced-thoughts/schema.sql`. Report the complete `upsert_thought` function signature — every parameter name, type, and default value. Report the complete `match_thoughts` function signature similarly. Report every column on the `thoughts` table with type and nullability.

2. Read `server/index.ts`. Report:
   - The `capture_thought` tool definition — every parameter name, type, and description
   - The `search_thoughts` tool definition — same detail
   - The `list_thoughts` tool definition — same detail
   - The `thought_stats` tool definition — same detail
   - How does this file import dependencies? Is there a shared lib directory? Or is everything defined inline?
   - What is the runtime? (Deno? Node? Supabase Edge Function?)

3. Read `integrations/open-brain-rest/index.ts`. Report:
   - The `/capture` endpoint — what parameters does it accept? How does it call `upsert_thought`?
   - The `/search` endpoint — what parameters does it accept?
   - The `/thoughts` listing endpoint — what parameters does it accept?
   - Any stats endpoint — what does it return?

4. Search the entire repo for any existing references to "ccf", "ccf_layer", "ccf_type", "cognitive primitive", or "canonical capture framework" in code files (not docs or planning files). Report whether any CCF infrastructure already exists.

5. Report the module/import structure: if I create a `shared/ccf-validation.ts` file, can both `server/index.ts` and `integrations/open-brain-rest/index.ts` import from it? Or do they run in different runtimes that would prevent shared imports?

## Output Format
Provide a structured report with numbered sections matching the questions above. Include exact function signatures, exact parameter lists, and exact column definitions — not summaries. I need the specifics to validate my blueprint assumptions.

Do not suggest solutions. Do not propose changes. Report what exists.
```

---

### Prompt 1 — Schema Extension

```
## Task
Add CCF columns to the thoughts table and extend RPCs for Voltron Mode V1.

## Context
Project: Open Brain
Build section: Voltron V1 — Chunk 1 (Schema Extension)
Reference: Voltron V1 Spec Section 4 (Schema Extension) and Section 6 (MCP Tool Surface)

## Scope
Only modify files in: `schemas/enhanced-thoughts/`
Do not touch: `server/index.ts`, any file in `integrations/`, any file in `dashboards/`, any file in `recipes/`

## Pattern Reference
Follow the existing column definition and RPC extension patterns already established in `schemas/enhanced-thoughts/schema.sql`. Match the naming conventions, parameter style, and SQL formatting used in existing RPC definitions.

## Requirements

1. Add four nullable columns to the `thoughts` table:
   - `ccf_layer integer` — nullable, no default
   - `ccf_type text` — nullable, no default
   - `projects text[]` — nullable, no default
   - `promoted_from uuid REFERENCES thoughts(id)` — nullable, no default

2. Extend the `upsert_thought` function to accept four new parameters (all with DEFAULT NULL):
   - `p_ccf_layer integer DEFAULT NULL`
   - `p_ccf_type text DEFAULT NULL`
   - `p_projects text[] DEFAULT NULL`
   - `p_promoted_from uuid DEFAULT NULL`
   These must be written to the corresponding columns on insert. On conflict/update behavior should match existing upsert semantics — if CCF fields are provided on an upsert of an existing thought, update them; if null, leave existing values unchanged.

3. Extend `match_thoughts` (or the primary semantic retrieval function) to accept three new optional filter parameters:
   - `p_ccf_layer integer DEFAULT NULL`
   - `p_ccf_type text DEFAULT NULL`
   - `p_project text DEFAULT NULL`
   When provided, these narrow the candidate set via WHERE clauses BEFORE similarity ranking. When null, no filtering occurs (existing behavior preserved).
   For `p_project`: filter using `p_project = ANY(projects)`.

4. Extend or create a stats query/function that returns CCF breakdowns:
   - Count of thoughts grouped by `ccf_layer` (excluding nulls)
   - Count of thoughts grouped by `ccf_type` (excluding nulls)
   - Count of thoughts grouped by project (unnest `projects` array, group, count — excluding nulls)
   These are additive to whatever existing stats the function returns.

5. If listing queries exist as RPCs, extend them to accept the same three optional filter parameters as match_thoughts.

## Non-Goals
- Do not modify the existing auto-classification pipeline for base metadata types.
- Do not add indexes on the new columns (premature — assess after data volume warrants it).
- Do not add CHECK constraints for layer-type coupling at the DB level (validation is enforced at the Edge Function layer per spec).
- Do not modify any column, RPC, or table that is not explicitly named above.
- Do not create new tables.
- Do not rename existing columns or parameters.

## Constraints
- All new columns must be nullable. Zero existing rows are affected.
- All new RPC parameters must have DEFAULT NULL. Zero existing callers are affected.
- Do not add new npm/deno packages or dependencies.
- Do not write 'why' explanations in comments. Usage comments are fine.
- Do not modify or create documentation files.

## Verification
After completing the changes:
- Confirm the migration SQL executes cleanly (no syntax errors)
- Confirm `upsert_thought` can be called with all existing parameters and no CCF fields — same behavior as before
- Confirm `upsert_thought` can be called with CCF fields populated — values stored correctly
- Confirm `match_thoughts` with no filter params returns same results as before
- Confirm `match_thoughts` with filter params narrows results correctly

## Output
When complete, list every file created or modified with a one-line summary of each change.
```

---

### Prompt 2 — Validation Module

```
## Task
Create a standalone CCF validation module for Voltron Mode V1.

## Context
Project: Open Brain
Build section: Voltron V1 — Chunk 2 (Validation Module)
Reference: Voltron V1 Spec Section 3 (CCF Taxonomy) and Section 7 (Edge Function Validation)

## Scope
Only create/modify files in: [path determined by Chunk 0 discovery — e.g., `shared/` or `lib/` or co-located with server]
Do not touch: `server/index.ts`, `schemas/`, any file in `integrations/`, any file in `dashboards/`

## Pattern Reference
Follow the module/export conventions used by existing shared utilities in this repo (discovery will reveal the pattern). If no shared utility pattern exists, create a clean standalone module that can be imported by both the MCP server and the REST API.

## Requirements

1. Export a function (e.g., `validateCCFFields`) that accepts an object with optional fields:
   - `ccf_layer?: number`
   - `ccf_type?: string`
   - `projects?: string[]`
   - `promoted_from?: string`

2. Return type: `{ valid: true }` or `{ valid: false, error: { field: string, provided: any, expected: string, validTypesForLayer?: string[] } }`

3. Validation rules (in order):
   a. If neither `ccf_layer` nor `ccf_type` is provided → return `{ valid: true }` (nothing to validate — backward compat)
   b. If only one of `ccf_layer` / `ccf_type` is provided → return error: "Both ccf_layer and ccf_type are required when either is provided"
   c. If `ccf_layer` is not 1, 2, or 3 → return error with expected "1, 2, or 3"
   d. If `ccf_type` is not one of the 11 defined types → return error with expected list
   e. Layer-type coupling check:
      - Layer 1 valid types: `["raw"]`
      - Layer 2 valid types: `["decision", "failure_surface", "pattern", "hypothesis", "project_state", "signal"]`
      - Layer 3 valid types: `["belief", "principle", "model", "constraint", "vocabulary"]`
      - If type is not valid for the given layer → return error with `validTypesForLayer` listing the correct types
   f. If `projects` is provided, it must be an array of strings. Non-array or non-string elements → return error.

4. The coupling map must be a static constant — not configurable, not dynamic. The taxonomy is locked.

5. Export the layer-type coupling map and the full type list as named exports so that other modules (like tool descriptions) can reference them without duplicating the enum values.

## Non-Goals
- Do not validate `promoted_from` existence here — that requires a DB query and is handled in the capture handler.
- Do not add logging, metrics, or telemetry.
- Do not create test files (verification is manual for now).
- Do not add dependencies.

## Constraints
- Pure function. No side effects. No DB calls. No network calls. No imports beyond standard library.
- One file. No splitting into multiple modules.
- Do not write 'why' explanations in comments. Usage comments are fine.
- Do not create or modify documentation files.

## Verification
After completing the changes:
- Manually verify (or provide inline test calls) for these cases:
  1. No CCF fields → valid
  2. Layer 1 + type "raw" → valid
  3. Layer 2 + type "decision" → valid
  4. Layer 2 + type "signal" → valid
  5. Layer 3 + type "principle" → valid
  6. Layer 3 + type "vocabulary" → valid
  7. Layer 2 + type "principle" → invalid (coupling error, lists valid Layer 2 types)
  8. Layer 1 + type "decision" → invalid
  9. Layer only (no type) → invalid (partial)
  10. Type only (no layer) → invalid (partial)
  11. Layer 4 → invalid (out of range)
  12. Unknown type "foo" → invalid
  13. Projects as string instead of array → invalid
  14. Projects as valid array → valid (passthrough)

## Output
When complete, list every file created or modified with a one-line summary of each change. Include the inline verification results.
```

---

### Prompt 3 — MCP Capture Extension

```
## Task
Extend the Primary MCP Server's capture_thought tool to accept and validate CCF parameters.

## Context
Project: Open Brain
Build section: Voltron V1 — Chunk 3 (MCP Capture)
Reference: Voltron V1 Spec Section 6 (MCP Tool Surface Changes — capture_thought)

## Scope
Only modify: `server/index.ts`
Only import from: the CCF validation module created in Chunk 2 (path from discovery)
Do not touch: `schemas/`, `integrations/`, `dashboards/`, `recipes/`

## Pattern Reference
Follow the existing parameter definition and handler patterns already used by `capture_thought` in `server/index.ts`. Match the style for defining tool parameters, handling input, calling Supabase RPCs, and returning results/errors.

## Requirements

1. Add four new optional parameters to the `capture_thought` tool definition:
   - `ccf_layer` — integer, optional. Description: "CCF layer: 1 (Raw Capture), 2 (Operational Memory), or 3 (Cognitive Primitive). Required if ccf_type is provided."
   - `ccf_type` — string, optional. Description: "CCF type. Must be valid for the specified layer. Required if ccf_layer is provided."
   - `projects` — array of strings, optional. Description: "Project names associated with this thought."
   - `promoted_from` — string (uuid), optional. Description: "ID of the thought this was promoted from."

2. In the handler, before calling upsert_thought:
   a. If any CCF field is present, call the imported `validateCCFFields` function
   b. If validation fails, return the structured error immediately — do NOT call upsert_thought
   c. If `promoted_from` is provided and validation passed, query the database to confirm the referenced thought ID exists. If it does not exist, return error: "promoted_from references a thought that does not exist: [id]"
   d. If all validation passes, pass `ccf_layer`, `ccf_type`, `projects`, `promoted_from` through to the `upsert_thought` RPC call alongside existing parameters

3. When no CCF fields are provided, the handler must follow the exact existing code path with zero changes.

## Non-Goals
- Do not update tool descriptions yet (that's Chunk 6).
- Do not modify search_thoughts, list_thoughts, or thought_stats in this chunk.
- Do not refactor existing capture logic — only extend it.
- Do not add error handling patterns that differ from what already exists in this file.
- Do not modify the embedding generation pipeline.
- Do not modify the base metadata auto-classification pipeline.

## Constraints
- Do not add new packages or dependencies beyond the validation module import.
- Do not create new files (the validation module already exists).
- Do not write 'why' explanations in comments.
- Preserve the existing parameter order — add new params at the end.

## Verification
After completing the changes:
1. Confirm that a capture call with no CCF fields produces the same result as before (content stored, base metadata classified, embedding generated, CCF columns null)
2. Confirm that a capture call with `ccf_layer: 2, ccf_type: "decision", projects: ["FAW"]` stores correctly
3. Confirm that a capture call with `ccf_layer: 2, ccf_type: "principle"` is rejected (invalid coupling)
4. Confirm that a capture call with `ccf_layer: 1` only (no ccf_type) is rejected (partial)
5. Confirm that a capture call with `promoted_from: "<valid-existing-id>"` is accepted
6. Confirm that a capture call with `promoted_from: "<non-existent-id>"` is rejected
7. Confirm `npm run build` (or equivalent) passes with zero errors

## Output
When complete, list every file modified with a one-line summary of each change.
```

---

### Prompt 4 — MCP Retrieval Extension

```
## Task
Extend search_thoughts, list_thoughts, and thought_stats on the Primary MCP Server with CCF filter parameters.

## Context
Project: Open Brain
Build section: Voltron V1 — Chunk 4 (MCP Retrieval)
Reference: Voltron V1 Spec Section 6 (MCP Tool Surface Changes — search, list, stats)

## Scope
Only modify: `server/index.ts`
Do not touch: `schemas/`, `integrations/`, `dashboards/`, `recipes/`, the CCF validation module

## Pattern Reference
Follow the existing parameter definition and query construction patterns in `server/index.ts` for search and list tools. Match how existing parameters are passed to Supabase RPC calls or query builders.

## Requirements

1. Add three new optional parameters to `search_thoughts`:
   - `ccf_layer` — integer, optional
   - `ccf_type` — string, optional
   - `project` — string, optional
   Handler: pass these to the `match_thoughts` RPC (or equivalent query). Filters are applied server-side (SQL WHERE) before semantic ranking. When omitted, no filtering — existing behavior preserved.

2. Add the same three optional parameters to `list_thoughts`.
   Handler: apply as WHERE clauses on the listing query. For `project`: `WHERE 'value' = ANY(projects)`.

3. Extend `thought_stats` response to include CCF breakdowns:
   - Count by `ccf_layer` (exclude nulls)
   - Count by `ccf_type` (exclude nulls)
   - Count by project (unnest array, group, count — exclude nulls)
   These are additive to existing stats output, not replacements.

## Non-Goals
- Do not modify capture_thought (already done in Chunk 3).
- Do not update tool descriptions (Chunk 6).
- Do not refactor existing query logic — only extend it.
- Do not add CCF field validation on retrieval filters (if someone passes ccf_layer=99, it just returns no results — that's fine).

## Constraints
- Do not add new packages or dependencies.
- Do not create new files.
- Do not write 'why' explanations in comments.
- Preserve existing parameter order — add new params at the end.

## Verification
After completing the changes:
1. `search_thoughts` with no CCF filters → same results as before
2. `search_thoughts` with `ccf_layer: 2` → returns only Layer 2 thoughts, similarity-ranked
3. `search_thoughts` with `ccf_type: "decision"` → returns only decisions
4. `search_thoughts` with `project: "FAW"` → returns only FAW-tagged thoughts
5. `search_thoughts` with `ccf_layer: 2` AND `project: "FAW"` → intersection
6. `list_thoughts` with `ccf_type: "pattern"` → filtered listing
7. `thought_stats` returns CCF breakdowns alongside existing stats
8. Build passes with zero errors

## Output
When complete, list every file modified with a one-line summary of each change.
```

---

### Prompt 5 — REST Surface Port

```
## Task
Port CCF capture and retrieval extensions to the REST API.

## Context
Project: Open Brain
Build section: Voltron V1 — Chunk 5 (REST Surface)
Reference: Voltron V1 Spec Section 6 and Section 8 (Deployment Surface Scope)

## Scope
Only modify: `integrations/open-brain-rest/index.ts`
Only import from: the CCF validation module (same one used by MCP server)
Do not touch: `server/index.ts`, `schemas/`, `dashboards/`, `recipes/`, any other integration

## Pattern Reference
Follow the existing endpoint parameter handling, validation, and response patterns already established in `integrations/open-brain-rest/index.ts`. Match how existing parameters are extracted from requests, validated, passed to Supabase, and returned in responses.

## Requirements

1. `/capture` endpoint:
   - Accept optional `ccf_layer`, `ccf_type`, `projects`, `promoted_from` in request body
   - Validate using the same imported `validateCCFFields` function
   - If `promoted_from` is provided, verify existence (same check as MCP)
   - On validation failure, return structured error response
   - On success, pass CCF fields to `upsert_thought`

2. `/search` endpoint:
   - Accept optional `ccf_layer`, `ccf_type`, `project` as query or body params (match existing convention for how this endpoint accepts params)
   - Pass as filter parameters to `match_thoughts` or equivalent
   - No filtering when omitted

3. `/thoughts` listing endpoint:
   - Same three optional filter params
   - Applied as WHERE clauses

4. Stats endpoint (if exists):
   - Include CCF breakdowns in response

5. Response objects:
   - Include `ccf_layer`, `ccf_type`, `projects`, `promoted_from` in thought response objects
   - These fields are additive — existing response fields are unchanged
   - When CCF fields are null (non-CCF thoughts), they appear as null in the response

## Non-Goals
- Do not modify the MCP server (already done).
- Do not update the dashboard code — it reads these responses and will ignore unknown fields.
- Do not add new endpoints.
- Do not refactor existing endpoint logic.

## Constraints
- Do not add new packages or dependencies beyond the validation module import.
- Do not create new files.
- Do not write 'why' explanations in comments.
- Do not modify the README for this integration (documentation is a separate concern).

## Verification
After completing the changes:
1. REST `/capture` with no CCF fields → identical to current behavior
2. REST `/capture` with valid CCF (`ccf_layer: 2, ccf_type: "decision", projects: ["Open Brain"]`) → stored correctly
3. REST `/capture` with invalid CCF → rejected with error
4. REST `/search` with no filters → identical to current behavior
5. REST `/search` with `ccf_layer: 3` → returns only Layer 3 thoughts
6. REST `/thoughts` with `project: "FAW"` → filtered listing
7. Response objects for CCF-tagged thoughts include CCF fields
8. Response objects for non-CCF thoughts have null CCF fields (not missing — null)
9. Build passes with zero errors

## Output
When complete, list every file modified with a one-line summary of each change.
```

---

### Prompt 6 — Tool Description Update

```
## Task
Update MCP tool descriptions to self-document the CCF taxonomy for Voltron Mode V1.

## Context
Project: Open Brain
Build section: Voltron V1 — Chunk 6 (Tool Descriptions)
Reference: Voltron V1 Spec Section 6 (MCP Tool Surface Changes — Tool Description Updates)

## Scope
Only modify: `server/index.ts` — specifically the description strings for capture_thought, search_thoughts, list_thoughts, and thought_stats tool definitions
Do not touch: handler logic, parameter definitions, schemas, integrations, or any other file

## Pattern Reference
Follow the existing tool description style and length already used in `server/index.ts`.

## Requirements

1. `capture_thought` description must include:
   - Brief explanation that thoughts can optionally include CCF (Canonical Capture Framework) classification
   - The three CCF layers with one-line descriptions:
     - Layer 1 (Raw Capture): Fast capture, no template required
     - Layer 2 (Operational Memory): Structured by type, tied to active work
     - Layer 3 (Cognitive Primitive): Timeless reasoning units, rare by design
   - The valid types per layer:
     - Layer 1: raw
     - Layer 2: decision, failure_surface, pattern, hypothesis, project_state, signal
     - Layer 3: belief, principle, model, constraint, vocabulary
   - The coupling rule: ccf_layer and ccf_type must both be provided or both omitted
   - Canonical project names as soft guidance: FAW, RYZE AI, TAO, Open Brain, Big Bro, Operator Core
   - Promotion: capture with promoted_from to link to a source thought. Original is preserved unchanged.
   - Promotion triggers (guidance, not enforcement): repetition threshold, decision pressure, friction signal, pattern recognition, vocabulary pressure
   - Clear statement: CCF fields are optional. Omitting them preserves existing capture behavior.

2. `search_thoughts` description must note:
   - Optional CCF filters (ccf_layer, ccf_type, project) narrow results before semantic ranking
   - Filters are applied as intersection (all provided filters must match)
   - Omitting filters returns all thoughts (existing behavior)

3. `list_thoughts` description: same filter documentation as search_thoughts

4. `thought_stats` description: note that stats include CCF breakdowns by layer, type, and project

## Non-Goals
- Do not modify handler logic or parameter definitions
- Do not add parameters or change validation
- Do not rewrite existing non-CCF description content — only add CCF documentation alongside it

## Constraints
- Keep descriptions concise. An AI client should be able to parse the taxonomy from the description without it being excessively long. Aim for the minimum text needed for an AI to correctly use the CCF fields.
- Do not duplicate the full spec. The tool description is a reference card, not a spec document.
- Do not write 'why' explanations about design decisions in the descriptions.

## Verification
After completing:
1. Read each updated tool description. Can an AI client correctly draft a Layer 2 Decision capture with project tags from the description alone?
2. Can an AI client construct a filtered search from the search_thoughts description alone?
3. Are the coupling rules clear?
4. Is the description length reasonable (not exceeding ~2x the current description length)?
5. Build passes with zero errors

## Output
When complete, list every file modified. Include the full updated description text for each tool so it can be reviewed before deployment.
```

---

### Prompt 7 — Integration Verification

```
## Task
Post-build verification. Read-only review of all Voltron V1 changes.

## Context
Project: Open Brain
Build section: Voltron V1 — Chunk 7 (Integration Verification)
Expected changes: Schema extension (Chunk 1), validation module (Chunk 2), MCP capture (Chunk 3), MCP retrieval (Chunk 4), REST surface (Chunk 5), tool descriptions (Chunk 6)

## Checklist

### Files
1. List every file created or modified across all Voltron chunks with a one-line summary of each change.

### Backward Compatibility
2. Confirm: a capture_thought call (MCP) with no CCF fields produces the same behavior as pre-Voltron.
3. Confirm: a search_thoughts call (MCP) with no filters produces the same results as pre-Voltron.
4. Confirm: a REST /capture call with no CCF fields produces the same behavior as pre-Voltron.
5. Confirm: a REST /search call with no filters produces the same results as pre-Voltron.

### CCF Capture Validation
6. Confirm: Layer 1 + raw → accepted
7. Confirm: Layer 2 + decision → accepted
8. Confirm: Layer 3 + principle → accepted
9. Confirm: Layer 2 + principle → rejected with descriptive error
10. Confirm: ccf_layer only (no ccf_type) → rejected
11. Confirm: promoted_from with valid ID → accepted, original unchanged
12. Confirm: promoted_from with invalid ID → rejected

### CCF Retrieval
13. Confirm: search filtered by ccf_layer returns only matching thoughts
14. Confirm: search filtered by ccf_type returns only matching thoughts
15. Confirm: search filtered by project returns only matching thoughts
16. Confirm: combined filters return intersection
17. Confirm: list_thoughts with filters works correctly

### Stats
18. Confirm: thought_stats includes CCF layer breakdown
19. Confirm: thought_stats includes CCF type breakdown
20. Confirm: thought_stats includes project breakdown

### Cross-Surface Consistency
21. Confirm: same CCF capture via MCP and REST produces identical database state
22. Confirm: same CCF filter query via MCP search and REST /search returns identical results
23. Confirm: validation errors are identical across MCP and REST (same error messages)

### Build
24. Confirm build passes with zero errors and zero warnings

### Deferred Surfaces
25. Confirm: no files in `integrations/agent-memory-api/`, `integrations/kubernetes-deployment/`, `recipes/`, or `integrations/openclaw-agent-memory/` were modified

### Documentation
26. Check if DECISIONS.md needs entries for:
   - Validation module location choice
   - Schema extension approach (ALTER vs migration file)
   - Any unexpected decisions made during build
27. Check if TODO.md needs updating

### Commit Message
28. Generate commit message: `voltron-v1: promote CCF from prompt convention to schema-enforced infrastructure`

## Do not modify any files. Report only.
```

---

## TODO.md Structure

Drop this into `docs/TODO.md` or update the existing TODO.

```markdown
# Open Brain — Voltron Mode V1 TODO

## Status Key
- [ ] Not started
- [~] In progress
- [x] Complete

---

## Chunk 0 — Discovery: Pre-Build Audit
- [ ] Read upsert_thought and match_thoughts signatures
- [ ] Read thoughts table schema
- [ ] Read MCP tool parameter definitions
- [ ] Read REST endpoint parameters
- [ ] Confirm no existing CCF infrastructure
- [ ] Confirm module import compatibility across surfaces
- [ ] Discovery reviewed and approved

## Chunk 1 — Schema Extension
- [ ] Add ccf_layer, ccf_type, projects, promoted_from columns
- [ ] Extend upsert_thought RPC
- [ ] Extend match_thoughts RPC with optional filters
- [ ] Extend stats with CCF breakdowns
- [ ] Verification: backward compat + CCF storage confirmed

## Chunk 2 — Validation Module
- [ ] Create validateCCFFields function
- [ ] Implement all validation rules
- [ ] Export coupling map and type list
- [ ] Verification: all 14 test cases pass

## Chunk 3 — MCP Capture Extension
- [ ] Add CCF parameters to capture_thought tool
- [ ] Wire validation into handler
- [ ] Wire promoted_from existence check
- [ ] Pass CCF fields to upsert_thought
- [ ] Verification: 7 capture scenarios confirmed

## Chunk 4 — MCP Retrieval Extension
- [ ] Add CCF filters to search_thoughts
- [ ] Add CCF filters to list_thoughts
- [ ] Extend thought_stats with CCF breakdowns
- [ ] Verification: filtered search + stats confirmed

## Chunk 5 — REST Surface Port
- [ ] Port CCF capture to /capture endpoint
- [ ] Port CCF filters to /search endpoint
- [ ] Port CCF filters to /thoughts endpoint
- [ ] Extend response objects with CCF fields
- [ ] Verification: REST parity with MCP confirmed

## Chunk 6 — Tool Descriptions
- [ ] Update capture_thought description with CCF taxonomy
- [ ] Update search_thoughts description with filter docs
- [ ] Update list_thoughts description
- [ ] Update thought_stats description
- [ ] Verification: AI client can operate CCF from description alone

## Chunk 7 — Integration Verification
- [ ] Full backward compatibility check
- [ ] Full CCF capture validation check
- [ ] Full CCF retrieval check
- [ ] Full stats check
- [ ] Cross-surface consistency check
- [ ] Deferred surfaces untouched
- [ ] DECISIONS.md entries drafted
- [ ] Commit message generated
```

---

## DECISIONS.md Entries (Draft — Ryan Writes Final Versions)

### Decision: Validation Module Location
**Status:** Pending (Chunk 0 discovery determines path)
**Context:** CCF validation logic must be importable by both the MCP server and REST API. Repo may or may not have an existing shared module pattern.
**Decision:** [To be filled after Chunk 0 — shared/ path or co-located]
**Rejected:** Inline validation in each surface (duplication → drift risk confirmed by repo discovery)
**Reasoning:** [To be filled]
**Constraint:** One enforcement point. No duplicated coupling maps.

### Decision: Schema Extension Approach
**Status:** Pending (Chunk 1)
**Context:** Adding four nullable columns to thoughts table and extending RPCs.
**Decision:** [To be filled — ALTER TABLE approach, migration file convention, etc.]
**Rejected:** [To be filled]
**Reasoning:** [To be filled]
**Constraint:** All columns nullable. All RPC params default null. Zero impact on existing data and callers.

### Decision: Deferred Surfaces
**Status:** Locked
**Context:** Open Brain has six deployment surfaces. Voltron V1 targets two (Primary MCP Server, REST API). Four are deferred.
**Decision:** Defer Agent Memory API, K8s variant, Vercel/Neon recipe, and OpenClaw plugin to post-V1. Port after V1 proven on primary surfaces.
**Rejected:** Full-surface rollout in V1 (scope risk, testing burden, drift risk during build)
**Reasoning:** Primary MCP and REST cover the two highest-traffic capture/retrieval paths. Deferred surfaces continue operating as-is with no degradation. Porting is mechanical once V1 is stable.
**Constraint:** No files in deferred surfaces are modified or removed during V1 build.

---

## Risk Boundaries

### What could go wrong in Chunk 1 (Schema)
- `upsert_thought` signature change could break callers if parameter ordering matters. **Mitigation:** All new params use DEFAULT NULL and are appended at the end. Named parameter calls (which Supabase RPCs use) are unaffected by order.
- Foreign key on `promoted_from` could create referential integrity issues if the referenced thought is later deleted. **Mitigation:** Accepted risk for V1. Thoughts are rarely deleted. If this becomes a problem, add ON DELETE SET NULL in V2.

### What could go wrong in Chunk 2 (Validation)
- Import path incompatibility between MCP server runtime and REST runtime. **Mitigation:** Chunk 0 discovery specifically investigates this. If runtimes are incompatible, the validation logic is duplicated (with a DECISIONS.md entry explaining why).

### What could go wrong in Chunk 3 (MCP Capture)
- Existing capture handler has assumptions about parameter shape that conflict with CCF field injection. **Mitigation:** Chunk 0 discovery reads the exact handler code. The build prompt follows existing patterns.
- `promoted_from` existence check adds a DB round-trip to every promotion capture. **Mitigation:** Only fires when `promoted_from` is provided. Single-row lookup by primary key — negligible latency.

### What could go wrong in Chunk 5 (REST Surface)
- REST response shape change breaks the dashboard. **Mitigation:** New fields are additive (new keys in the response object). Existing keys are unchanged. Dashboard ignores unknown keys. Verified in Chunk 7.

### What could go wrong in Chunk 6 (Tool Descriptions)
- Tool description becomes too long, burning tokens for every AI client that reads it. **Mitigation:** Build prompt constrains description to ~2x current length. Taxonomy is presented as a compact reference, not a full spec.

---

## Blueprint Execution Rules

1. **One chunk at a time.** Chunk 0 → 1 → 2 → 3 → 4 → 5 → 6 → 7. No interleaving.
2. **Discovery before build.** Chunk 0 is mandatory. No build prompts until discovery is reviewed and assumptions confirmed.
3. **One chunk per coding-agent session.** Each chunk is one session. Do not combine chunks.
4. **Verify between chunks.** Build passes after every chunk. If it doesn't, fix before proceeding.
5. **DECISIONS.md entries are written by Ryan.** Coding agents flag what needs documenting. Ryan writes the entries.
6. **No scope expansion.** If discovery reveals problems outside this blueprint's scope, document them as future work. Do not fix them in this pass.
7. **The spec governs.** If this blueprint and the Voltron V1 spec disagree, the spec wins.
8. **Deferred surfaces are untouchable.** No modifications to Agent Memory API, K8s variant, Vercel/Neon recipe, or OpenClaw plugin files during V1.
9. **Fork, don't replace.** Work on `feature/voltron-v1` branch. Existing production Open Brain is not modified during build.

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 10 May 2026 | Initial blueprint generated from Voltron V1 Spec + repo discovery |

---

===BLUEPRINT_COMPLETE===
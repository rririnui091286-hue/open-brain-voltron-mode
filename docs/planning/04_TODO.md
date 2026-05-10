# Voltron Mode V1 — TODO

**Source:** `02_SPEC.md` + `03_BLUEPRINT.md`
**Date:** May 2026
**Scope:** Promote CCF from prompt-level convention to schema-enforced infrastructure on two V1 surfaces (Primary MCP Server, REST API).

## Status Key

- [ ] Not started
- [~] In progress
- [x] Complete
- [GATE] Decision required before proceeding
- [BLOCKED] Waiting on predecessor

---

## Overview

Seven chunks, executed sequentially. No interleaving. Each chunk is one coding-agent session. Build passes after every chunk. The spec governs — if blueprint and spec disagree, spec wins.

**Surfaces in scope:** Primary MCP Server (`server/index.ts`), REST API (`integrations/open-brain-rest/index.ts`)
**Surfaces out of scope:** Agent Memory API, K8s variant, Vercel/Neon recipe, OpenClaw plugin
**Branch:** `feature/voltron-v1` — existing production untouched during build

---

## Chunk 0 — Discovery: Pre-Build Audit

All tasks read-only. No file modifications.

- [ ] 0.1 — Read `schemas/enhanced-thoughts/schema.sql`: report full `upsert_thought` function signature (every param name, type, default)
- [ ] 0.2 — Read `schemas/enhanced-thoughts/schema.sql`: report full `match_thoughts` function signature (every param name, type, default)
- [ ] 0.3 — Read `schemas/enhanced-thoughts/schema.sql`: report every column on `thoughts` table (name, type, nullability)
- [ ] 0.4 — Read `server/index.ts`: report `capture_thought` tool definition (every param name, type, description)
- [ ] 0.5 — Read `server/index.ts`: report `search_thoughts` tool definition (every param name, type, description)
- [ ] 0.6 — Read `server/index.ts`: report `list_thoughts` tool definition (every param name, type, description)
- [ ] 0.7 — Read `server/index.ts`: report `thought_stats` tool definition (every param name, type, description)
- [ ] 0.8 — Read `server/index.ts`: report runtime environment (Deno / Node / Supabase Edge Function) and import/module structure
- [ ] 0.9 — Read `integrations/open-brain-rest/index.ts`: report `/capture` endpoint params and how it calls `upsert_thought`
- [ ] 0.10 — Read `integrations/open-brain-rest/index.ts`: report `/search` endpoint params
- [ ] 0.11 — Read `integrations/open-brain-rest/index.ts`: report `/thoughts` listing endpoint params
- [ ] 0.12 — Read `integrations/open-brain-rest/index.ts`: report stats endpoint output (if exists)
- [ ] 0.13 — Search entire repo for existing CCF references (`ccf`, `ccf_layer`, `ccf_type`, `cognitive primitive`, `canonical capture framework`) in code files — confirm none exist
- [ ] 0.14 — Determine: can `server/index.ts` and `integrations/open-brain-rest/index.ts` both import from a shared module? Or different runtimes?
- [ ] 0.15 — Ryan + BIG BRO review discovery output against blueprint assumptions

### Chunk 0 Completion Gate

- [ ] All 15 discovery items reported
- [ ] No structural surprises that invalidate blueprint assumptions
- [ ] If surprises found: blueprint re-evaluated before proceeding

---

## Decision Gates

These decisions must be locked before their dependent chunks begin.

### [GATE] DG-1 — Validation Module Location (Before Chunk 2)

**Depends on:** 0.14 (shared import compatibility)
**Decision:** Where does `validateCCFFields` live?
- If shared imports work across both surfaces → `shared/ccf-validation.ts` (or equivalent)
- If runtimes are incompatible → duplicate with DECISIONS.md entry explaining why
**Locked by:** Ryan, after reviewing 0.14 findings
- [ ] Decision made and recorded

### [GATE] DG-2 — Schema Extension Approach (Before Chunk 1)

**Depends on:** 0.1, 0.2, 0.3 (current schema state)
**Decision:** How are the new columns added?
- New migration file vs. appended to existing schema file
- Convention must match whatever pattern the repo already uses
**Locked by:** Ryan, after reviewing schema discovery
- [ ] Decision made and recorded

### [GATE] DG-3 — Stats Implementation Approach (Before Chunk 1)

**Depends on:** 0.7 (current stats implementation)
**Decision:** Are CCF breakdowns added to the existing stats RPC, or implemented as a separate query?
**Locked by:** Ryan + BIG BRO, based on current stats structure
- [ ] Decision made and recorded

---

## Chunk 1 — Schema Extension

**Prerequisite:** Chunk 0 complete. DG-2 and DG-3 locked.
**Scope:** `schemas/enhanced-thoughts/` only. No application code.

### Discovery (Confirmed in Chunk 0)

- [ ] 1.0 — Confirm `upsert_thought` uses named parameters (not positional) — safe to append new params

### Implementation

- [ ] 1.1 — Add `ccf_layer integer` column to `thoughts` table (nullable, no default)
- [ ] 1.2 — Add `ccf_type text` column to `thoughts` table (nullable, no default)
- [ ] 1.3 — Add `projects text[]` column to `thoughts` table (nullable, no default)
- [ ] 1.4 — Add `promoted_from uuid REFERENCES thoughts(id)` column to `thoughts` table (nullable, no default)
- [ ] 1.5 — Extend `upsert_thought` RPC: add `p_ccf_layer integer DEFAULT NULL` parameter
- [ ] 1.6 — Extend `upsert_thought` RPC: add `p_ccf_type text DEFAULT NULL` parameter
- [ ] 1.7 — Extend `upsert_thought` RPC: add `p_projects text[] DEFAULT NULL` parameter
- [ ] 1.8 — Extend `upsert_thought` RPC: add `p_promoted_from uuid DEFAULT NULL` parameter
- [ ] 1.9 — Wire new params into INSERT clause of `upsert_thought`
- [ ] 1.10 — Wire new params into ON CONFLICT/UPDATE clause: if CCF fields provided, update them; if null, leave existing values unchanged
- [ ] 1.11 — Extend `match_thoughts` RPC: add `p_ccf_layer integer DEFAULT NULL` filter param
- [ ] 1.12 — Extend `match_thoughts` RPC: add `p_ccf_type text DEFAULT NULL` filter param
- [ ] 1.13 — Extend `match_thoughts` RPC: add `p_project text DEFAULT NULL` filter param
- [ ] 1.14 — Wire filter params as WHERE clauses in `match_thoughts` BEFORE similarity ranking
- [ ] 1.15 — Implement project filter using `p_project = ANY(projects)`
- [ ] 1.16 — Extend or create stats query: count by `ccf_layer` (exclude nulls)
- [ ] 1.17 — Extend or create stats query: count by `ccf_type` (exclude nulls)
- [ ] 1.18 — Extend or create stats query: count by project (unnest array, group, count, exclude nulls)
- [ ] 1.19 — Extend listing RPCs with same three optional filter params (if listing RPCs exist)

### Verification

- [ ] 1.V1 — Migration SQL executes cleanly on fresh/test database
- [ ] 1.V2 — `upsert_thought` with no CCF fields → same behavior as before
- [ ] 1.V3 — `upsert_thought` with CCF fields populated → values stored in correct columns
- [ ] 1.V4 — `match_thoughts` with no filter params → same results as before
- [ ] 1.V5 — `match_thoughts` with filter params → narrows results correctly
- [ ] 1.V6 — Stats query returns CCF breakdowns when CCF-classified thoughts exist

### Chunk 1 Completion Gate

- [ ] All six verification items pass
- [ ] Schema is extended but no application code changed
- [ ] Rollback path confirmed (drop columns, revert RPC)

---

## Chunk 2 — Validation Module

**Prerequisite:** Chunk 1 complete. DG-1 locked.
**Scope:** New file only (path from DG-1). No existing files modified.

### Implementation

- [ ] 2.1 — Create validation module file at location determined by DG-1
- [ ] 2.2 — Implement `validateCCFFields` function accepting `{ ccf_layer?, ccf_type?, projects?, promoted_from? }`
- [ ] 2.3 — Implement return type: `{ valid: true }` or `{ valid: false, error: { field, provided, expected, validTypesForLayer? } }`
- [ ] 2.4 — Rule: no CCF fields provided → return `{ valid: true }`
- [ ] 2.5 — Rule: partial CCF (only one of layer/type) → return error
- [ ] 2.6 — Rule: `ccf_layer` not 1, 2, or 3 → return error
- [ ] 2.7 — Rule: `ccf_type` not one of 11 defined types → return error
- [ ] 2.8 — Rule: layer-type coupling — Layer 1 valid types: `["raw"]`
- [ ] 2.9 — Rule: layer-type coupling — Layer 2 valid types: `["decision", "failure_surface", "pattern", "hypothesis", "project_state", "signal"]`
- [ ] 2.10 — Rule: layer-type coupling — Layer 3 valid types: `["belief", "principle", "model", "constraint", "vocabulary"]`
- [ ] 2.11 — Rule: invalid layer-type combo → return error with `validTypesForLayer`
- [ ] 2.12 — Rule: `projects` must be array of strings if provided → return error if not
- [ ] 2.13 — Define coupling map as static constant (not configurable)
- [ ] 2.14 — Export coupling map and full type list as named exports

### Verification

- [ ] 2.V1 — No CCF fields → valid
- [ ] 2.V2 — Layer 1 + `raw` → valid
- [ ] 2.V3 — Layer 2 + `decision` → valid
- [ ] 2.V4 — Layer 2 + `signal` → valid
- [ ] 2.V5 — Layer 3 + `principle` → valid
- [ ] 2.V6 — Layer 3 + `vocabulary` → valid
- [ ] 2.V7 — Layer 2 + `principle` → invalid (coupling error, lists valid Layer 2 types)
- [ ] 2.V8 — Layer 1 + `decision` → invalid
- [ ] 2.V9 — Layer only, no type → invalid (partial)
- [ ] 2.V10 — Type only, no layer → invalid (partial)
- [ ] 2.V11 — Layer 4 → invalid (out of range)
- [ ] 2.V12 — Unknown type `foo` → invalid
- [ ] 2.V13 — Projects as string instead of array → invalid
- [ ] 2.V14 — Projects as valid array → valid

### Chunk 2 Completion Gate

- [ ] All 14 verification cases pass
- [ ] Module exists as standalone importable unit
- [ ] No existing files modified
- [ ] Rollback path: delete the file

---

## Chunk 3 — MCP Capture Extension

**Prerequisite:** Chunk 2 complete.
**Scope:** `server/index.ts` only. Import validation module.

### Implementation

- [ ] 3.1 — Add `ccf_layer` optional integer parameter to `capture_thought` tool definition
- [ ] 3.2 — Add `ccf_type` optional string parameter to `capture_thought` tool definition
- [ ] 3.3 — Add `projects` optional string array parameter to `capture_thought` tool definition
- [ ] 3.4 — Add `promoted_from` optional string/uuid parameter to `capture_thought` tool definition
- [ ] 3.5 — Import `validateCCFFields` from validation module
- [ ] 3.6 — Handler: if any CCF field present, call `validateCCFFields`
- [ ] 3.7 — Handler: if validation fails, return structured error (do NOT call `upsert_thought`)
- [ ] 3.8 — Handler: if `promoted_from` provided and validation passed, query DB to confirm referenced thought ID exists
- [ ] 3.9 — Handler: if `promoted_from` target doesn't exist, return error with the ID
- [ ] 3.10 — Handler: if all validation passes, pass CCF params to `upsert_thought` RPC call
- [ ] 3.11 — Confirm: when no CCF fields provided, handler follows exact existing code path

### Verification

- [ ] 3.V1 — Capture with no CCF fields → identical behavior (content stored, base metadata classified, embedding generated, CCF columns null)
- [ ] 3.V2 — Capture with `ccf_layer: 2, ccf_type: "decision", projects: ["FAW"]` → stored correctly
- [ ] 3.V3 — Capture with `ccf_layer: 2, ccf_type: "principle"` → rejected (invalid coupling)
- [ ] 3.V4 — Capture with `ccf_layer: 1` only → rejected (partial)
- [ ] 3.V5 — Capture with `promoted_from: "<valid-existing-id>"` → accepted, column set
- [ ] 3.V6 — Capture with `promoted_from: "<non-existent-id>"` → rejected
- [ ] 3.V7 — Build passes with zero errors

### Chunk 3 Completion Gate

- [ ] All 7 verification items pass
- [ ] MCP capture accepts and validates CCF
- [ ] Non-CCF captures unaffected

---

## Chunk 4 — MCP Retrieval Extension

**Prerequisite:** Chunk 3 complete.
**Scope:** `server/index.ts` only. No new files.

### Implementation

- [ ] 4.1 — Add `ccf_layer` optional integer filter param to `search_thoughts` tool definition
- [ ] 4.2 — Add `ccf_type` optional string filter param to `search_thoughts` tool definition
- [ ] 4.3 — Add `project` optional string filter param to `search_thoughts` tool definition
- [ ] 4.4 — Wire search filters to `match_thoughts` RPC as WHERE clauses (filter-then-rank)
- [ ] 4.5 — Add same three optional filter params to `list_thoughts` tool definition
- [ ] 4.6 — Wire list filters as WHERE clauses on listing query
- [ ] 4.7 — Extend `thought_stats` response: add count by `ccf_layer` (exclude nulls)
- [ ] 4.8 — Extend `thought_stats` response: add count by `ccf_type` (exclude nulls)
- [ ] 4.9 — Extend `thought_stats` response: add count by project (unnest, group, count, exclude nulls)

### Verification

- [ ] 4.V1 — `search_thoughts` with no CCF filters → identical to current behavior
- [ ] 4.V2 — `search_thoughts` with `ccf_layer: 2` → returns only Layer 2 thoughts, similarity-ranked
- [ ] 4.V3 — `search_thoughts` with `ccf_type: "decision"` → returns only decisions
- [ ] 4.V4 — `search_thoughts` with `project: "FAW"` → returns only FAW-tagged thoughts
- [ ] 4.V5 — `search_thoughts` with `ccf_layer: 2` AND `project: "FAW"` → intersection
- [ ] 4.V6 — `list_thoughts` with `ccf_type: "pattern"` → filtered listing
- [ ] 4.V7 — `thought_stats` returns CCF breakdowns alongside existing stats
- [ ] 4.V8 — Build passes with zero errors

### Chunk 4 Completion Gate

- [ ] All 8 verification items pass
- [ ] Non-filtered queries unaffected

---

## Chunk 5 — REST Surface Port

**Prerequisite:** Chunk 4 complete.
**Scope:** `integrations/open-brain-rest/index.ts` only. Import validation module.

### Implementation

- [ ] 5.1 — `/capture` endpoint: accept optional `ccf_layer`, `ccf_type`, `projects`, `promoted_from` in request body
- [ ] 5.2 — `/capture` endpoint: import and call `validateCCFFields` on CCF fields
- [ ] 5.3 — `/capture` endpoint: if `promoted_from` provided, verify existence (same check as MCP)
- [ ] 5.4 — `/capture` endpoint: on validation failure, return structured error
- [ ] 5.5 — `/capture` endpoint: on success, pass CCF fields to `upsert_thought`
- [ ] 5.6 — `/search` endpoint: accept optional `ccf_layer`, `ccf_type`, `project` params
- [ ] 5.7 — `/search` endpoint: pass filters to `match_thoughts` or equivalent query
- [ ] 5.8 — `/thoughts` listing endpoint: accept same three optional filter params
- [ ] 5.9 — `/thoughts` listing endpoint: apply as WHERE clauses
- [ ] 5.10 — Stats endpoint: include CCF breakdowns (if stats endpoint exists)
- [ ] 5.11 — Response objects: include `ccf_layer`, `ccf_type`, `projects`, `promoted_from` fields (null for non-CCF thoughts)

### Verification

- [ ] 5.V1 — REST `/capture` with no CCF fields → identical to current behavior
- [ ] 5.V2 — REST `/capture` with valid CCF → stored correctly
- [ ] 5.V3 — REST `/capture` with invalid CCF → rejected with error
- [ ] 5.V4 — REST `/search` with no filters → identical to current behavior
- [ ] 5.V5 — REST `/search` with `ccf_layer: 3` → returns only Layer 3 thoughts
- [ ] 5.V6 — REST `/thoughts` with `project: "FAW"` → filtered listing
- [ ] 5.V7 — Response objects for CCF-tagged thoughts include CCF fields
- [ ] 5.V8 — Response objects for non-CCF thoughts have null CCF fields (not missing)
- [ ] 5.V9 — Build passes with zero errors

### Chunk 5 Completion Gate

- [ ] All 9 verification items pass
- [ ] REST parity with MCP confirmed
- [ ] Dashboard not broken (additive response fields only)

---

## Chunk 6 — Tool Descriptions

**Prerequisite:** Chunk 5 complete.
**Scope:** `server/index.ts` — description strings only. No handler or parameter logic changes.

### Implementation

- [ ] 6.1 — Update `capture_thought` description: CCF layers (three layers, one-line each)
- [ ] 6.2 — Update `capture_thought` description: valid types per layer (coupling rules)
- [ ] 6.3 — Update `capture_thought` description: both-or-neither rule for ccf_layer/ccf_type
- [ ] 6.4 — Update `capture_thought` description: canonical project names as soft guidance
- [ ] 6.5 — Update `capture_thought` description: promotion via `promoted_from` field
- [ ] 6.6 — Update `capture_thought` description: promotion triggers as guidance (not enforcement)
- [ ] 6.7 — Update `capture_thought` description: CCF fields are optional (backward compat statement)
- [ ] 6.8 — Update `search_thoughts` description: CCF filter params, filter-then-rank behavior, intersection logic
- [ ] 6.9 — Update `list_thoughts` description: same filter documentation
- [ ] 6.10 — Update `thought_stats` description: CCF breakdown availability

### Verification

- [ ] 6.V1 — Can an AI client correctly draft a Layer 2 Decision capture with project tags from the `capture_thought` description alone?
- [ ] 6.V2 — Can an AI client construct a filtered search from the `search_thoughts` description alone?
- [ ] 6.V3 — Are coupling rules clear in the description?
- [ ] 6.V4 — Description length is reasonable (not exceeding ~2x current length)
- [ ] 6.V5 — Build passes with zero errors

### Chunk 6 Completion Gate

- [ ] All 5 verification items pass
- [ ] Tool descriptions are accurate, complete, and concise
- [ ] No handler logic or parameter definitions modified

---

## Chunk 7 — Integration Verification

**Prerequisite:** Chunk 6 complete.
**Scope:** Read-only. No file modifications.

### Backward Compatibility (Must Pass First)

- [ ] 7.1 — MCP `capture_thought` with no CCF fields → identical behavior
- [ ] 7.2 — MCP `search_thoughts` with no filters → identical behavior
- [ ] 7.3 — MCP `list_thoughts` with no filters → identical behavior
- [ ] 7.4 — REST `/capture` with no CCF fields → identical behavior
- [ ] 7.5 — REST `/search` with no filters → identical behavior
- [ ] 7.6 — REST `/thoughts` with no filters → identical behavior
- [ ] 7.7 — Existing dashboard loads and functions normally

### CCF Capture Validation

- [ ] 7.8 — MCP: Layer 1 raw capture with project tag → stored correctly
- [ ] 7.9 — MCP: Layer 2 decision capture → stored correctly
- [ ] 7.10 — MCP: Layer 3 principle capture → stored correctly
- [ ] 7.11 — MCP: Invalid layer-type combo → rejected with descriptive error
- [ ] 7.12 — MCP: Partial CCF (layer only) → rejected
- [ ] 7.13 — REST: Layer 1 raw capture → stored correctly
- [ ] 7.14 — REST: Invalid layer-type combo → rejected
- [ ] 7.15 — REST: Partial CCF → rejected

### CCF Retrieval

- [ ] 7.16 — MCP: filter by layer → correct results
- [ ] 7.17 — MCP: filter by type → correct results
- [ ] 7.18 — MCP: filter by project → correct results
- [ ] 7.19 — MCP: combined filters → intersection
- [ ] 7.20 — MCP: semantic search within filtered set → ranked correctly
- [ ] 7.21 — REST: filter by layer → correct results
- [ ] 7.22 — REST: filter by type → correct results
- [ ] 7.23 — REST: filter by project → correct results
- [ ] 7.24 — REST: combined filters → intersection

### Promotion

- [ ] 7.25 — Capture with `promoted_from` referencing existing thought → new thought created, original unchanged
- [ ] 7.26 — `promoted_from` referencing non-existent ID → rejected
- [ ] 7.27 — Promoted thought has its own embedding (generated from its own content)

### Stats

- [ ] 7.28 — `thought_stats` includes layer breakdown
- [ ] 7.29 — `thought_stats` includes type breakdown
- [ ] 7.30 — `thought_stats` includes project breakdown

### Cross-Surface Consistency

- [ ] 7.31 — Same CCF capture via MCP and REST produces identical database state
- [ ] 7.32 — Same CCF filter query via MCP and REST returns identical results
- [ ] 7.33 — Validation errors are identical across MCP and REST (same messages)

### Build & Scope Containment

- [ ] 7.34 — Build passes with zero errors and zero warnings
- [ ] 7.35 — No files modified in `integrations/agent-memory-api/`
- [ ] 7.36 — No files modified in `integrations/kubernetes-deployment/`
- [ ] 7.37 — No files modified in `recipes/`
- [ ] 7.38 — No files modified in `integrations/openclaw-agent-memory/`

### Documentation

- [ ] 7.39 — DECISIONS.md: entry drafted for validation module location
- [ ] 7.40 — DECISIONS.md: entry drafted for schema extension approach
- [ ] 7.41 — DECISIONS.md: entry drafted for deferred surfaces (pre-written — confirm still accurate)
- [ ] 7.42 — TODO.md updated to reflect completed work
- [ ] 7.43 — Commit message generated: `voltron-v1: promote CCF from prompt convention to schema-enforced infrastructure`

---

## Milestones

| Milestone | What It Proves | Chunks Required |
|-----------|---------------|-----------------|
| **M1 — Schema Ready** | CCF columns exist, RPCs accept CCF params, database can store and filter CCF data | 0, 1 |
| **M2 — Validation Isolated** | CCF field rules are enforced by a testable pure function, shared across surfaces | 2 |
| **M3 — MCP CCF-Aware** | Primary surface captures and retrieves with CCF structure | 3, 4 |
| **M4 — REST Parity** | Both V1 surfaces have identical CCF capability | 5 |
| **M5 — Self-Documenting** | Any MCP-connected AI can operate CCF from tool descriptions alone — no system prompt re-teaching | 6 |
| **M6 — Voltron V1 Complete** | Full integration verified, backward compat confirmed, ready for merge | 7 |

---

## Verification Summary

Verification runs after every chunk. Build must pass before proceeding to next chunk.

| Chunk | Verification Count | Critical Check |
|-------|--------------------|----------------|
| 0 | 15 discovery items | No structural surprises |
| 1 | 6 items | Backward compat: existing calls unchanged |
| 2 | 14 cases | All valid/invalid combos covered |
| 3 | 7 items | Non-CCF capture path identical |
| 4 | 8 items | Non-filtered queries identical |
| 5 | 9 items | REST parity with MCP |
| 6 | 5 items | AI client can self-serve from descriptions |
| 7 | 43 items | Full integration, backward compat, scope containment |

**Total atomic verification items:** 107

---

## Deferred / Backlog

These are explicitly out of scope for Voltron V1. Documented here to prevent scope creep.

### Deferred Surfaces (Port After V1 Proven)

- [ ] Port CCF to Agent Memory API (`integrations/agent-memory-api/index.ts`)
- [ ] Port CCF to Kubernetes MCP variant (`integrations/kubernetes-deployment/index.ts`)
- [ ] Port CCF to Vercel/Neon recipe (`recipes/vercel-neon-telegram/`)
- [ ] Port CCF to OpenClaw plugin (`integrations/openclaw-agent-memory/`)

### Deferred Features (Separate Specs Required)

- [ ] Linked primitives (`linked_ids` field) — assess need after structured primitives exist
- [ ] RYZE Brain dashboard UI updates for CCF browsing/filtering
- [ ] Automated promotion detection — revisit if operational patterns emerge
- [ ] CCF taxonomy changes — new spec required if gaps found
- [ ] Cross-surface contract governance / logic centralization

### Post-V1 Activities (After Merge)

- [ ] Backfill strategy decision: manual, AI-assisted, or batch script
- [ ] Backfill execution: classify 625+ existing thoughts with CCF metadata
- [ ] Backfill quality gate: Ryan reviews all classifications before write
- [ ] Index assessment: evaluate whether `ccf_layer`, `ccf_type`, or `projects` columns need indexes based on query volume

### Risks Accepted for V1

- `promoted_from` foreign key: no `ON DELETE SET NULL` — thoughts rarely deleted. Add in V2 if needed.
- Deferred surfaces drift further — accepted, porting is mechanical post-V1.
- Tool description token cost — constrained to ~2x current length. Reassess if AI clients report issues.

---

===TODO_COMPLETE===
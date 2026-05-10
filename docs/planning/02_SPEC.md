# Voltron Mode V1 — Developer-Ready Specification

**Date:** May 2026
**Author:** Ryan Ririnui (via BIG BRO specification interview)
**Status:** Specification complete. Ready for blueprint generation.
**Scope:** Brownfield extension to Open Brain. No replacement. No redesign.

---

## 1. Problem Definition

### What Exists Today

Open Brain is a semantic memory system with 625+ captured thoughts. It stores thought content as text, generates vector embeddings for semantic retrieval, and auto-classifies each thought into one of four base metadata types: task, idea, observation, question. It exposes capture and retrieval via MCP tools, a REST API, an agent memory API, and several secondary deployment surfaces.

### What Also Exists — But Only in Prompts

The Canonical Capture Framework (CCF) is a structured knowledge classification system Ryan designed and locked in March 2026. It defines three layers of cognitive classification (Raw Capture, Operational Memory, Cognitive Primitives), eleven subtypes across those layers, promotion triggers for moving thoughts between layers, and project association. It is a sophisticated ontology for how Ryan thinks, learns, and makes decisions.

### The Problem

The CCF exists entirely outside Open Brain's infrastructure. It lives in system prompt instructions, in formatting conventions inside thought content strings, and in Ryan's head. Open Brain's schema, MCP tools, Edge Functions, and retrieval logic have no awareness of CCF structure.

This creates three compounding failures:

**1. Capture friction.** Every AI client must be re-taught the CCF framework via system prompt instructions before it can draft a properly structured thought. Ryan must verbally invoke the framework on every capture. The MCP tool definition provides no guidance — agents don't know what a "Layer 2 Decision" is unless told in-context.

**2. Retrieval blindness.** The primary value loss. When Ryan queries Open Brain — "what decisions have I made about FAW?" or "what questions did I ask this week?" — the system cannot answer structurally. All thoughts are text blobs with one of four generic metadata tags. A Layer 2 Decision and a Layer 1 raw observation both come back as "observation" if that's what the auto-classifier picked. Semantic search finds *similar* text, but cannot filter by cognitive classification, layer, type, or project. The CCF intelligence that makes the data valuable is invisible to the retrieval protocol.

**3. Framework drift risk.** With no infrastructure enforcement, CCF compliance depends entirely on Ryan's diligence in every session. As thought volume grows and more AI clients connect, the framework will degrade — inconsistent captures, misclassified layers, lost structure. The system gets noisier, not smarter.

### What Voltron Mode Solves

Voltron Mode promotes the CCF from a prompt-level convention into a schema-level, protocol-enforced classification system. After Voltron:

- The MCP tool definition tells any connected AI exactly what CCF fields exist and what valid values are. No system prompt re-teaching required.
- Captured thoughts carry structured CCF metadata in dedicated database columns — not buried in text content.
- Retrieval can filter by CCF layer, CCF type, and project *before* semantic ranking — turning fuzzy similarity search into precise, structured queries at zero additional embedding cost.
- The Edge Function validates CCF field combinations server-side, enforcing ontology integrity regardless of which client is capturing.

---

## 2. Design Principles

These are hard constraints. Every implementation decision must stay inside them.

1. **Extension over replacement.** Voltron adds to Open Brain. It does not replace, rewrite, or remove existing behavior.
2. **Backward compatibility is mandatory.** Every existing capture and retrieval path must work identically when CCF fields are not provided. Zero breaking changes to current workflows.
3. **Base metadata is preserved.** The four existing metadata types (task, idea, observation, question) remain. CCF classification is an additional dimension, not a replacement. A thought has *both* a base type and CCF metadata.
4. **Structured filtering is SQL, not embeddings.** CCF-based retrieval uses database column filters (WHERE clauses). No new embedding models. No increased API costs. Semantic search remains available and is applied *after* structural filtering when both are used.
5. **Validation at the server, not the client.** The Edge Function enforces CCF field validity. Clients pass fields; the server validates. One enforcement point for all surfaces.
6. **The taxonomy is locked.** The CCF layer and type enumeration defined in this spec is the v1 taxonomy. Changes to the taxonomy are a future spec, not a future interpretation of this one.
7. **Capture approval is human-gated.** The draft-then-review-then-push workflow does not change. No auto-capture. No bypass. Ryan reviews every thought before it is stored.
8. **Fork, don't replace.** Implementation branches from the existing Open Brain repo. The existing capture pipeline remains live and functional throughout development.

---

## 3. CCF Taxonomy — Locked for V1

### Base Metadata (Existing — Preserved)

| Type | Description |
|------|-------------|
| task | Something to be completed |
| idea | A creative or strategic thought |
| observation | Something noticed or recorded |
| question | Something to be investigated or answered |

Every thought continues to receive one of these four base types via the existing auto-classification pipeline. This does not change.

### CCF Layer (New — Required When CCF Fields Are Provided)

| Layer | Name | Description |
|-------|------|-------------|
| 1 | Raw Capture | Fast, narrative, no template. Low friction capture. Speed over structure. |
| 2 | Operational Memory | Situational constructs tied to active work. Structured by type. |
| 3 | Cognitive Primitive | Timeless reasoning units. Rare by design. Created only under cognitive pressure. |

### CCF Type (New — Constrained by Layer)

**Layer 1 types:**

| Type | Description |
|------|-------------|
| raw | Unstructured capture. No subtype classification. |

**Layer 2 types:**

| Type | Description |
|------|-------------|
| decision | What was chosen, what was rejected, and why |
| failure_surface | An assumption that broke — what was believed, what disproved it, the cost, the new constraint |
| pattern | The same dynamic appearing 2+ times across contexts |
| hypothesis | An untested idea with a defined test and signal |
| project_state | Where a venture actually stands — status, leverage point, risk |
| signal | An external input worth preserving — source, claim, agreement, gap, implication |

**Layer 3 types:**

| Type | Description |
|------|-------------|
| belief | How the world works. Confidence-rated. |
| principle | A rule Ryan operates by. Includes tradeoff and applicability. |
| model | How something works — mechanism and applicability. |
| constraint | A limitation Ryan operates under. Includes origin. |
| vocabulary | A word invented or redefined — with full definition, emotional register, and activation context. |

### Layer-Type Coupling Rule

Layer and type are coupled. The system enforces:

- Layer 1 → type must be `raw`
- Layer 2 → type must be one of: `decision`, `failure_surface`, `pattern`, `hypothesis`, `project_state`, `signal`
- Layer 3 → type must be one of: `belief`, `principle`, `model`, `constraint`, `vocabulary`

Invalid combinations (e.g., Layer 2 + `principle`) are rejected at the Edge Function with a descriptive error. This is enforced server-side, not client-side.

---

## 4. Schema Extension

### New Columns on Existing Thoughts Table

These columns are added to the existing `thoughts` table. All are nullable to preserve backward compatibility — existing thoughts and non-CCF captures continue to work with these fields as null.

| Column | Type | Nullable | Description |
|--------|------|----------|-------------|
| `ccf_layer` | integer | yes | CCF layer: 1, 2, or 3 |
| `ccf_type` | text | yes | CCF type from the locked taxonomy. Validated against layer. |
| `projects` | text[] | yes | Array of project names associated with this thought. |
| `promoted_from` | uuid | yes | Foreign key to the thought this was promoted from. Null if not a promotion. |

### Column Behavior Rules

- If `ccf_layer` is provided, `ccf_type` must also be provided (and vice versa). Partial CCF metadata is rejected.
- If neither `ccf_layer` nor `ccf_type` is provided, the thought is stored exactly as today — base metadata only. Full backward compatibility.
- `projects` is independent of CCF fields. A thought can have project tags without CCF classification, and vice versa.
- `promoted_from` is set only when a thought is created via the promotion workflow. It references an existing thought's ID.
- The `promoted_from` target thought is never modified by the promotion. The original stays as-is.

### Project Association

- `projects` is a Postgres text array (`text[]`).
- Multi-project tagging is supported. A single thought can belong to multiple projects.
- Project names are soft-enumerated: the MCP tool description lists canonical project names (FAW, RYZE AI, TAO, Open Brain, Big Bro, Operator Core) as guidance for AI clients. The database does not enforce the enum — new project names are accepted.
- Filtering uses Postgres array containment: `WHERE 'FAW' = ANY(projects)`.

---

## 5. Promotion Model

### How Promotion Works

Promotion moves a thought from a lower CCF layer to a higher one. A Layer 1 raw capture can be promoted to a Layer 2 or Layer 3 thought. A Layer 2 thought can be promoted to Layer 3.

### Promotion Creates a New Record

Promotion does **not** update the original thought in place. It creates a new thought at the higher layer with:

- New content (refined, restructured for the target layer's template)
- New `ccf_layer` and `ccf_type` appropriate to the target layer
- `promoted_from` set to the UUID of the originating thought
- Its own base metadata classification (task/idea/observation/question)
- Its own embedding generated on the new content

The original thought remains untouched — same content, same layer, same type, same embedding. It is preserved as provenance.

### Promotion Triggers (Reference — Not Enforced by System)

The CCF defines five promotion triggers. These are heuristics for Ryan and AI clients to recognize when promotion is appropriate. They are **not** enforced by the system — promotion is always a deliberate human-approved action.

1. **Repetition threshold** — the same reasoning has appeared 2–3 times across different contexts
2. **Decision pressure** — Ryan needs a rule and doesn't have one yet
3. **Friction signal** — Ryan is looping or rethinking the same issue
4. **Pattern recognition moment** — a connection emerges across projects or contexts
5. **Vocabulary pressure** — a concept demands its own word that doesn't exist yet

These triggers are included in the MCP tool description as guidance for AI clients drafting promotion suggestions.

---

## 6. MCP Tool Surface Changes

### `capture_thought` — Extended Parameters

Existing parameters remain unchanged. New optional parameters are added:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `content` | string | yes | *Existing.* The thought content. |
| `ccf_layer` | integer | no | CCF layer: 1, 2, or 3. If provided, `ccf_type` is also required. |
| `ccf_type` | string | no | CCF type from locked taxonomy. Must be valid for the specified layer. |
| `projects` | string[] | no | Array of project names. |
| `promoted_from` | string (uuid) | no | ID of the thought this was promoted from. |

**Behavior when CCF fields are omitted:** Capture works exactly as today. Content is stored, base metadata is auto-classified, embedding is generated. CCF columns are null.

**Behavior when CCF fields are provided:** Edge Function validates layer-type coupling. If valid, stores CCF metadata in structured columns alongside base metadata. If invalid, rejects with descriptive error.

### `search_thoughts` — Extended Filters

Existing search behavior remains unchanged. New optional filter parameters are added:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `query` | string | yes | *Existing.* Semantic search query. |
| `ccf_layer` | integer | no | Filter results to this CCF layer. |
| `ccf_type` | string | no | Filter results to this CCF type. |
| `project` | string | no | Filter results to thoughts tagged with this project. |

**Filter application order:** Structured filters (layer, type, project) narrow the candidate set via SQL WHERE clauses. Semantic ranking is then applied within the filtered set. This is filter-then-rank, not rank-then-filter.

**Behavior when filters are omitted:** Search works exactly as today — full semantic search across all thoughts.

### `list_thoughts` — Extended Filters

Same optional filter parameters as `search_thoughts` (`ccf_layer`, `ccf_type`, `project`). Applied as SQL WHERE clauses on the listing query.

### `thought_stats` — CCF Awareness

Stats should include CCF breakdowns when CCF-classified thoughts exist:

- Count by `ccf_layer`
- Count by `ccf_type`
- Count by `project`

These are additive to existing stats, not replacements.

### Tool Description Updates

The MCP tool descriptions (the text AI clients read when they discover the tools) must include:

- The CCF taxonomy — layers, types, and the coupling rules
- The canonical project name list (soft enum)
- The promotion triggers as guidance (not enforcement)
- Clear statement that CCF fields are optional and that omitting them preserves existing behavior

This is the mechanism by which Voltron eliminates the "re-teach every client" problem. The tool description *is* the framework documentation. Any MCP-connected AI reads it automatically.

---

## 7. Edge Function Validation

### Validation Rules

The Edge Function enforces the following on every `capture_thought` call that includes CCF fields:

1. **Both or neither.** If `ccf_layer` is provided, `ccf_type` must also be provided. If `ccf_type` is provided, `ccf_layer` must also be provided. Partial CCF metadata is rejected.

2. **Layer value validation.** `ccf_layer` must be 1, 2, or 3. Any other value is rejected.

3. **Type value validation.** `ccf_type` must be one of the eleven defined types. Unknown types are rejected.

4. **Layer-type coupling validation.** The provided `ccf_type` must be valid for the provided `ccf_layer` per the coupling rules in Section 3. Invalid combinations are rejected with a descriptive error naming the valid types for the given layer.

5. **Promoted_from validation.** If `promoted_from` is provided, the referenced thought ID must exist. If it does not exist, the capture is rejected.

6. **Projects validation.** `projects` values are accepted as-is (soft enum). No validation beyond type checking (must be an array of strings).

### Error Response Format

Validation errors return a structured error with:
- Which field failed validation
- What was provided
- What was expected
- For layer-type coupling errors: the list of valid types for the provided layer

### Non-CCF Captures

When no CCF fields are provided, the Edge Function follows the existing capture pipeline with zero changes. Validation rules only activate when at least one CCF field is present.

---

## 8. Deployment Surface Scope

### V1 Surfaces (In Scope)

| Surface | File Reference | Changes |
|---------|---------------|---------|
| Primary MCP Server | `server/index.ts` | Tool parameter additions, validation logic, query filter additions |
| REST API | `integrations/open-brain-rest/index.ts` | Endpoint parameter additions, query filter additions |

### Deferred Surfaces (Out of V1 Scope)

| Surface | File Reference | Status |
|---------|---------------|--------|
| Agent Memory API | `integrations/agent-memory-api/index.ts` | Deferred — port after v1 proven |
| Kubernetes MCP variant | `integrations/kubernetes-deployment/index.ts` | Deferred |
| Vercel/Neon recipe | `recipes/vercel-neon-telegram/` | Deferred |
| OpenClaw plugin | `integrations/openclaw-agent-memory/` | Deferred |

No files in deferred surfaces are modified or removed. They continue operating as-is.

---

## 9. Backward Compatibility Contract

This section defines what "backward compatible" means concretely.

### Capture Compatibility

- A `capture_thought` call with no CCF fields produces exactly the same result as today: content stored, base metadata auto-classified, embedding generated, CCF columns null.
- Existing integrations, scripts, or clients that call `capture_thought` without CCF fields require zero changes.

### Retrieval Compatibility

- A `search_thoughts` call with no CCF filter parameters returns exactly the same results as today: full semantic search, all thoughts, similarity-ranked.
- A `list_thoughts` call with no CCF filter parameters returns exactly the same results as today.
- Existing queries are not affected by the presence of CCF columns on thoughts that have them.

### Schema Compatibility

- No existing columns are modified, renamed, or removed.
- No existing RPC functions are modified in signature or behavior.
- New columns are nullable and have no defaults that affect existing data.

### Dashboard Compatibility

- The RYZE Brain dashboard reads from the REST API. Since REST responses are extended (new fields added) but not modified (existing fields unchanged), the dashboard continues to work. New CCF fields appear in responses but are ignored by the current UI until the dashboard is updated separately.

---

## 10. Backfill Requirement

625+ existing thoughts were captured before Voltron. Their CCF columns will be null.

### Backfill Scope

Retrospective classification of existing thoughts against the CCF taxonomy. Each thought receives `ccf_layer`, `ccf_type`, and `projects` values where determinable.

### Backfill Constraints

- Backfill is a **post-v1 activity.** The schema and tools must be working before backfill begins.
- Backfill does not modify thought `content` — only CCF metadata columns.
- Backfill does not regenerate embeddings — the content hasn't changed.
- Backfill strategy (manual, AI-assisted, batch script) is a **blueprint-level decision**, not a spec-level decision.
- Some thoughts may not cleanly map to a CCF type. These remain with null CCF fields. Not every thought needs classification.

### Backfill Quality Gate

Ryan reviews backfill classifications before they are written. The human-in-the-loop gate applies to backfill the same way it applies to new captures.

---

## 11. Deferred to V2

The following features are explicitly out of scope for Voltron V1. They are documented here to prevent scope creep and to provide a starting point for future specification.

| Feature | Reason for Deferral |
|---------|-------------------|
| **Linked primitives** (`linked_ids` field) | Cannot validate usefulness until structured primitives exist to link to. Build v1, use it, assess whether linking is needed. |
| **Secondary deployment surfaces** | Port after v1 proven on primary surfaces. Mechanical work, not design work. |
| **RYZE Brain UI updates** | Dashboard works without changes. UI enhancements for CCF browsing/filtering are a separate deliverable. |
| **Automated promotion detection** | Promotion triggers are heuristics for humans and AI clients, not system automation. Revisit if operational patterns emerge. |
| **CCF taxonomy changes** | Taxonomy is locked. If operational use reveals gaps, that's a new spec. |
| **Cross-surface contract governance** | The repo has duplicated logic across surfaces. Centralizing that is an architectural project beyond Voltron's scope. |

---

## 12. Risks and Constraints

### Known Risks

| Risk | Impact | Mitigation |
|------|--------|------------|
| CCF taxonomy proves incomplete after operational use | Need to add types or layers, requiring schema migration | Taxonomy was thoroughly designed via multi-AI synthesis. Adding a new type to an enum-style column is a minor migration. |
| Backfill misclassification pollutes retrieval | Structured queries return incorrectly tagged thoughts | Human review gate on all backfill. Null is acceptable — wrong is not. |
| MCP tool description becomes too long with CCF documentation | Token cost for AI clients reading tool definitions | Keep tool description concise. Full CCF reference can live in repo docs; tool description carries the minimum needed for valid capture. |
| Edge Function validation adds latency to capture | Slower capture experience | Validation is simple enum/coupling checks — microseconds, not milliseconds. No external calls needed. |
| Multiple deployment surfaces drift further | Deferred surfaces fall behind primary surfaces | Accepted risk. Deferred surfaces already have drift. Voltron doesn't make it worse. Porting is mechanical once v1 is stable. |

### Hard Constraints

- No new embedding models or API dependencies
- No changes to the existing auto-classification pipeline (task/idea/observation/question)
- No removal of existing columns, tables, or RPC functions
- No auto-capture — human review gate is preserved
- No in-place updates to existing thoughts during promotion
- Fork-based development — existing production Open Brain is not modified during build

---

## 13. Success Criteria

Voltron V1 is complete when:

1. **Structured capture works.** An AI client can call `capture_thought` with `ccf_layer`, `ccf_type`, and `projects`, and the thought is stored with those values in dedicated columns. Invalid CCF field combinations are rejected with descriptive errors.

2. **Structured retrieval works.** A `search_thoughts` call with `ccf_layer`, `ccf_type`, or `project` filters returns only thoughts matching those filters, ranked by semantic similarity within the filtered set.

3. **Backward compatibility holds.** All existing capture and retrieval calls (without CCF fields) produce identical results to pre-Voltron behavior.

4. **Framework self-documentation works.** An AI client connecting to Open Brain's MCP for the first time can read the tool description and correctly draft a CCF-structured capture without any system prompt instructions about the framework.

5. **Promotion works.** A new thought can be created at a higher layer with a `promoted_from` reference to an existing thought. The original thought is unchanged.

6. **Stats reflect CCF.** `thought_stats` includes breakdowns by CCF layer, type, and project.

---

## 14. Glossary

| Term | Definition |
|------|------------|
| **CCF** | Canonical Capture Framework — Ryan's three-layer knowledge classification system |
| **Base metadata** | The existing four-type auto-classification: task, idea, observation, question |
| **CCF layer** | The cognitive depth classification: Layer 1 (Raw), Layer 2 (Operational Memory), Layer 3 (Cognitive Primitive) |
| **CCF type** | The subtype within a layer (e.g., Decision, Pattern, Principle) |
| **Promotion** | Moving a thought from a lower layer to a higher layer by creating a new record with a backlink |
| **Soft enum** | A list of canonical values provided as guidance in tool descriptions but not enforced at the database level |
| **Layer-type coupling** | The rule that CCF types are constrained to their parent layer and invalid combinations are rejected |
| **Backfill** | Retrospective classification of pre-Voltron thoughts with CCF metadata |
| **Provenance** | The ability to trace a promoted thought back to its origin via the `promoted_from` field |

---

## 15. Spec Boundary

This specification defines **what** Voltron V1 does and **why**. It does not define **how** it is built or **when** each piece is built. Those are blueprint-level and TODO-level deliverables respectively.

The next step is to take this spec to a blueprint session that produces:
- Sequenced workstreams
- Discovery prompts for each workstream
- Build prompts for each implementation step
- Verification checkpoints between workstreams

This spec is the governing document for that blueprint. If the blueprint and this spec disagree, this spec wins.

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 10 May 2026 | Initial specification synthesized from brownfield extension interview |

---

*Specification authored through structured interview. Problem definition, taxonomy, schema decisions, promotion model, MCP surface, validation rules, deployment scope, backward compatibility contract, and deferral list all confirmed by Ryan before synthesis.*
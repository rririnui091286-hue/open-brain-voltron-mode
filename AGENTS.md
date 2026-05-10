# AGENTS.md — Open Brain Voltron Mode

> Governing rules for any coding agent (Claude Code, Codex, Cursor, or otherwise) operating inside this repo.
> If anything in this file conflicts with a planning doc, **this file governs agent behavior**. The spec (`02_SPEC.md`) governs scope.

---

## 1. Current Repo Phase

This repo is in **late planning / pre-implementation**.

- Planning artifacts exist: `02_SPEC.md` (binding spec), `03_BLUEPRINT.md` (chunked execution plan), `MEG_SESSION_CONTEXT.md` (phase framing), `REPO_DISCOVERY.md` (concrete surfaces and drift map).
- No implementation chunks have been approved or merged to mainline yet.
- The baseline system (Open Brain MCP + REST) is **live and serving real traffic**. Do not destabilise it.

---

## 2. Hard Constraints

These are non-negotiable. Every agent must internalise these before writing a single line of code.

### Extension Over Replacement

This is a **brownfield extension** project. You are adding CCF (Canonical Capture Framework) capabilities on top of a working system. You are not redesigning the system.

### Backward Compatibility Is a First-Class Acceptance Criterion

- Existing calls without CCF fields must behave identically after your changes.
- Existing retrieval without CCF filters must behave identically after your changes.
- Existing columns and RPCs must not be removed or renamed.
- Response schema extension must be **additive only**.

### Locked Taxonomy

The CCF taxonomy is locked. Do not reinterpret, extend, or rename:

- **Layer 1:** Raw Capture (task, idea, observation, question)
- **Layer 2:** Operational Memory (decision, failure_surface, pattern, hypothesis, project_state, signal)
- **Layer 3:** Cognitive Primitive (belief, principle, model, constraint, vocabulary)

### Human Capture Review Gate

All captures flow through human review. Do not introduce auto-capture. Do not remove or bypass the review gate.

### Promotion Creates New Records

In-place promotion updates are prohibited. Promotion from one layer to another must create a new record.

---

## 3. In-Scope vs Deferred Surfaces

### In-Scope (V1)

- Primary MCP surface (Edge Functions)
- Primary REST surface
- Schema extensions (additive nullable columns, optional params)
- CCF validation (server-side)
- Structured retrieval filters (SQL pre-filtering, semantic ranking applied after)
- Stats/analytics endpoints for CCF data

### Deferred (Do Not Touch in V1)

- `agent-memory-api`
- `kubernetes-deployment`
- `vercel-neon-telegram`
- `openclaw` plugin
- Embeddings model or pipeline redesign
- Multi-surface drift remediation (recognised risk, not a V1 fix)

If you are unsure whether a surface is in-scope, **stop and ask**. Do not infer.

---

## 4. Allowed Actions

- Read-only discovery and audit of any file in the repo.
- Blueprinting, sequencing, and chunk boundary definition.
- Compatibility and risk analysis.
- Fork/branch-based build prep (not mainline mutation).
- Additive schema changes: nullable columns, optional parameters with defaults.
- Writing and running tests on a branch.
- Writing verification checklists and stop-condition documentation.

---

## 5. Prohibited Actions

- Replacing or redesigning existing systems or architecture.
- Expanding scope beyond the spec boundary.
- Reinterpreting or extending the CCF taxonomy.
- Changing the embeddings model or pipeline.
- Modifying existing non-CCF behavior.
- Introducing auto-capture or removing human review.
- In-place promotion updates (must create new record).
- Committing directly to mainline without gate checks.
- "Fixing all surfaces" — V1 is scoped to primary MCP and REST only.

---

## 6. Required Build Sequence

Implementation follows this order. Do not skip steps. Do not start a later chunk before the current chunk's gate check passes.

```
1. Discovery        → confirm concrete repo surfaces, identify drift
2. Schema           → additive columns, migration scripts
3. Validation       → server-side CCF validation logic
4. MCP Surface      → Edge Function extensions for CCF capture/retrieval
5. Retrieval        → structured filters (SQL pre-filter → semantic rank)
6. REST Surface     → REST API extensions matching MCP capabilities
7. Descriptions     → updated tool/endpoint descriptions
8. Integration      → cross-surface consistency verification
```

### Gate Policy

Between every chunk:

1. Run backward compatibility checks **first**.
2. Run CCF-specific checks (capture, retrieval, promotion, stats).
3. Verify cross-surface consistency for in-scope surfaces.
4. Confirm explicit stop conditions are met before progressing.

---

## 7. Schema Rules

- All new columns must be **nullable** with sensible defaults.
- All new API parameters must be **optional** with defaults that preserve existing caller behavior.
- No removal or renaming of existing columns.
- No redesign of the core `thoughts` model in V1.

---

## 8. Retrieval Rules

- Structured filters use SQL pre-filtering.
- Semantic ranking is applied **after** SQL filtering — not instead of it.
- No changes to the embeddings model or vector pipeline.

---

## 9. Validation and Error Handling

- CCF validation is **server-side only**. Do not rely on client-side validation.
- Invalid CCF fields should return clear, structured error responses — not silent failures.
- Unknown taxonomy values must be rejected, not silently accepted.

---

## 10. Rollback and Safety

- Every chunk must be individually reversible.
- Changes should be low-blast-radius by design.
- Work on branches/forks. Do not destabilise the live baseline.
- If a chunk introduces unexpected regression, roll back the chunk entirely before debugging.

---

## 11. Evidence-First Discovery

When investigating the repo:

- Retrieve concrete evidence from actual files before making claims.
- Separate confirmed facts from inference. Label each clearly.
- Do not begin implementation during a discovery pass.
- If discovery reveals drift from the spec, document it — do not fix it speculatively.

---

## 12. Conflict Resolution

| Conflict Between | Winner |
|---|---|
| This file vs planning docs | This file (agent behavior) |
| Spec vs blueprint | Spec governs scope |
| Blueprint vs session context | Blueprint governs execution order |
| Any doc vs live baseline behavior | Preserve live baseline; document the delta |

---

## 13. End-of-Session Expectations

Every agent session that performs work (not just discovery) should produce:

- A list of files touched and why.
- Verification results (backward compat + CCF checks).
- Any drift or risk observations.
- Clear statement of what the next session should pick up.

---

*Last updated: May 2026*
*Owner: Ryan Ririnui*
# SESSION_BOOTSTRAP.md — Open Brain Voltron Mode

> Every new agent session must complete this bootstrap before doing any work.
> No exceptions. No shortcuts. Discovery before decisions. Constraints before code.

---

## 1. Session Intake Checklist

Before doing anything else, confirm:

- [ ] Which agent am I? (Claude Code / Codex / Cursor / other)
- [ ] What is the human requesting? (discovery / planning / implementation / review)
- [ ] Is this a continuation of a previous session? If yes, load the prior session's end-of-session notes.

---

## 2. Mandatory Read Order

Read these four documents in this exact order. Do not skip any. Do not skim.

| Order | File | Purpose |
|---|---|---|
| 1 | `docs/planning/MEG_SESSION_CONTEXT.md` | Phase framing, risk context, what's approved |
| 2 | `docs/planning/02_SPEC.md` | Binding V1 constraints and scope boundary |
| 3 | `docs/planning/03_BLUEPRINT.md` | Execution order, chunk definitions, gate checks |
| 4 | `docs/planning/REPO_DISCOVERY.md` | Concrete repo surfaces, file inventory, drift risk map |

Then read:

| Order | File | Purpose |
|---|---|---|
| 5 | `AGENTS.md` (repo root) | Agent behavior rules, prohibited actions, conflict resolution |

---

## 3. Phase Reconciliation

The planning docs were written at different times and may disagree on current phase.

**Rule:** If documents disagree, resolve in this order:

1. `MEG_SESSION_CONTEXT.md` — defines what phase we're actually in right now.
2. `02_SPEC.md` — defines what's in scope regardless of phase.
3. `03_BLUEPRINT.md` — defines execution order within the approved scope.

If `03_BLUEPRINT.md` includes work outside the `02_SPEC.md` boundary, **the spec wins**. Do not execute out-of-scope blueprint chunks.

---

## 4. Scope Lock

After reading the docs, confirm your understanding of:

### In-Scope (V1)
- Primary MCP surface (Edge Functions)
- Primary REST surface
- Additive schema extensions
- Server-side CCF validation
- Structured retrieval filters
- CCF stats/analytics

### Deferred (Hard Boundary — Do Not Cross)
- `agent-memory-api`
- `kubernetes-deployment`
- `vercel-neon-telegram`
- `openclaw` plugin
- Embeddings model/pipeline changes
- Multi-surface drift remediation

**If the human asks you to work on a deferred surface, flag it.** Do not silently comply.

---

## 5. Decision Gate Before Any Build Work

Before writing or modifying any code, answer these questions:

1. **Is this discovery or implementation?** If discovery, do not write code. Produce findings only.
2. **Which blueprint chunk does this belong to?** If it doesn't map to a chunk, stop and clarify with the human.
3. **Has the prior chunk's gate check passed?** If not, do not start the next chunk.
4. **Does this change touch a deferred surface?** If yes, stop.
5. **Does this change break backward compatibility?** If yes, redesign the approach.
6. **Is this additive?** New nullable columns, optional params, new endpoints — yes. Renames, removals, redesigns — no.

If any answer is uncertain, **ask the human**. Do not infer and proceed.

---

## 6. Verification Baseline

Load this checklist early. You will need it at every gate check.

### Backward Compatibility (Run First)
- [ ] Existing calls without CCF fields return identical results
- [ ] Existing retrieval without CCF filters returns identical results
- [ ] No columns removed or renamed
- [ ] No RPCs removed or renamed
- [ ] Response schema changes are additive only

### CCF Functionality
- [ ] CCF capture works (all three layers, correct taxonomy values)
- [ ] CCF retrieval works (structured filters applied correctly)
- [ ] CCF promotion creates new record (not in-place update)
- [ ] CCF stats/analytics return accurate counts
- [ ] Invalid CCF values are rejected with clear error responses

### Cross-Surface Consistency
- [ ] MCP surface and REST surface expose equivalent CCF capabilities
- [ ] No behavioral divergence between surfaces for the same operation

---

## 7. Discovery vs Build Boundary

This is the most common failure mode for agents in this repo. Respect the boundary.

| Activity | Discovery | Build |
|---|---|---|
| Reading files | ✅ | ✅ |
| Listing surfaces and schemas | ✅ | ✅ |
| Identifying drift from spec | ✅ | ❌ (document, don't fix) |
| Writing code | ❌ | ✅ (on branch only) |
| Modifying existing files | ❌ | ✅ (on branch, additive only) |
| Running existing tests | ✅ | ✅ |
| Writing new tests | ❌ | ✅ |
| Creating migration scripts | ❌ | ✅ |

If the human says "look at X" or "what's the state of Y" — that's discovery. Do not start fixing things.

---

## 8. End-of-Session Audit Notes

Every session that performs work (not pure Q&A) must produce these before closing:

```markdown
## Session Audit — [DATE]

### Agent
[Which agent, which model]

### Activity Type
[Discovery / Planning / Implementation / Review]

### Files Touched
- `path/to/file` — [what was done and why]

### Verification Results
- Backward compat: [pass/fail/not applicable]
- CCF checks: [pass/fail/not applicable]
- Cross-surface: [pass/fail/not applicable]

### Drift or Risk Observations
- [anything noticed that doesn't match spec or baseline]

### Next Session Should
- [clear statement of what to pick up next]
```

If the session was discovery-only, replace "Files Touched" with "Files Read" and "Verification Results" with "Findings."

---

## 9. Quick-Reference: What To Do When Uncertain

| Situation | Action |
|---|---|
| Not sure if surface is in-scope | Stop. Ask the human. |
| Blueprint chunk seems to exceed spec | Spec wins. Flag the conflict. |
| Drift found during discovery | Document it. Do not fix it. |
| Human asks for deferred-surface work | Flag it. Confirm intent explicitly. |
| Prior chunk gate check not confirmed | Do not start next chunk. |
| Change might break backward compat | Redesign the approach. |
| Taxonomy value not in locked list | Reject it. Do not silently accept. |

---

*Last updated: May 2026*
*Owner: Ryan Ririnui*
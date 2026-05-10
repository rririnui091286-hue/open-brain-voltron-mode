# Voltron Mode V2 — What It Is and What It's Trying to Do

*Synthesized from Open Brain captures — May 2026*

---

## The Problem It Solves

Open Brain currently stores thoughts as **raw text strings**. When a thought is captured, the system auto-extracts four basic metadata types (idea, observation, task, question) and generates an embedding for semantic search. That's it.

The CCF framework — the structured layer/type classification system (Layer 1/2/3, Decision, Pattern, Failure Surface, Principle, etc.) — exists only in two places: Ryan's system prompt instructions, and embedded inside the text content of each thought. It is never stored as structured data.

This creates a fundamental retrieval problem. When an agent queries Open Brain via MCP, it gets back a similarity-ranked blob of text. It cannot ask:
- *"Give me all Layer 2 Decisions about FAW"*
- *"Give me all Layer 3 Principles I operate by"*
- *"Give me every Failure Surface captured in the last 30 days"*

The CCF intelligence that makes Open Brain valuable is invisible to the protocol. Every new AI client has to be re-taught the framework via system prompt instructions. The structure lives in Ryan's head, not in the infrastructure.

---

## The Core Concept

**Push CCF intelligence out of system prompts and into the Open Brain MCP schema itself.**

Instead of Ryan instructing every AI to "use CCF," the CCF framework becomes part of the capture protocol. Any MCP-connected tool that reads the tool definition automatically knows what structured capture looks like — because it's defined in the schema, not in a prompt.

---

## Current Flow vs Voltron Flow

**Current:**
> Ryan tells AI "use CCF" → AI formats thought → calls `capture_thought(content: "formatted string")` → Edge Function stores raw string + auto-metadata

**Voltron:**
> Any AI calls `capture_thought(content, layer: 2, type: "decision", project: "FAW", linked_primitives: ["P-007"])` → Edge Function validates CCF fields, stores as structured columns, generates embedding → retrieval returns typed, filterable, relationship-aware results

The difference: CCF fields become **first-class parameters** on the MCP tool itself, not formatting conventions inside a content string.

---

## What Gets Built

Four components need modification:

1. **Supabase schema extension** — new columns on the thoughts table: `ccf_layer`, `ccf_type`, `project`, `linked_ids` (or a JSONB field). CCF metadata stored as structured data, not buried in text.

2. **Edge Function fork** — the capture endpoint accepts and validates optional CCF fields. Existing capture path stays intact — Voltron is an enhanced path, not a replacement. Fork, don't replace.

3. **MCP tool definition update** — `capture_thought` and `search_thoughts` expose CCF parameters. Agents can pass `layer`, `type`, `project` on capture, and filter by those fields on retrieval.

4. **Backfill pass** — approximately 600 existing thoughts classified retrospectively against the CCF schema.

5. **Retrieval filter update** — `search_thoughts` accepts `layer`, `type`, `project` as filter parameters, not just a semantic query string.

---

## MCP Permission Tiers

| Tier | Access | Tools |
|------|--------|-------|
| Full read/write | Claude chat, Claude Code, Codex | capture + search + filter |
| Read + filtered write | Notion, Obsidian | search + filtered capture |
| Read only | RYZE Brain UI, dashboards | search only |

---

## The Key Unlock

Agents querying Open Brain can now ask structurally precise questions:

- OPERATOR CORE sessions pull **Layer 3 Principles** as structured reasoning frameworks — not proximity matches.
- Build sessions pull **Layer 2 Project States** filtered by project name — instant orientation without reading 20 mixed results.
- Session continuity is solved **at infrastructure level**, not system prompt level.

The CCF framework stops being something Ryan has to explain to every new AI instance. It becomes something the protocol enforces automatically.

---

## Architecture Principle

> **Open Brain as canonical memory spine. Every connected tool is a specialised view on the same structured data. One brain, many lenses, zero duplication.**

---

## Implementation Approach

Brownfield — clone the existing Open Brain repo, branch for new schema. The existing capture pipeline stays live and functional throughout. Voltron Mode adds an enhanced capture path; nothing breaks during the build.

Starting point: pull all Open Brain infrastructure files (Edge Function source, Supabase schema, MCP tool definitions, embedding pipeline) into a local directory and feed to Claude Code or Codex to identify exactly which files need modification.

---

## Status

**Post-FAW-launch. Do not build until FAW's 7-flow deployable threshold is met and live.**

The 7 flows: homeowner submit, job visible to verified contractor, Stripe-gated contractor access, contractor dashboard (web + mobile), new contractor signup end-to-end, UI/UX trust-coherence, landing page revised.

Voltron Mode is ready to build the moment those 7 flows are confirmed working.
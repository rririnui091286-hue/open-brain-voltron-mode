# Decisions

## Purpose

Tracks architecture and implementation decisions that materially affect:
- compatibility
- schema behavior
- retrieval behavior
- deployment surfaces
- workflow sequencing

Only record:
- irreversible decisions
- high-impact tradeoffs
- architecture commitments

Do not record routine implementation details.

## 2026-05-10 — Start Voltron implementation from enhanced-thoughts + primary MCP only

Decision:
Voltron V1 implementation starts with the additive schema extension surface in `open-brain/schemas/enhanced-thoughts/schema.sql` and the primary MCP capture path in `open-brain/server/index.ts`.

Why:
Codex discovery found the safest initial surface is additive nullable schema fields plus the existing `capture_thought` insertion point. This preserves current no-CCF behavior and avoids touching deferred deployment surfaces.

Rejected:
- Modifying Kubernetes, Vercel, OpenClaw, or agent-memory surfaces during the first implementation pass.
- Refactoring baseline metadata/retrieval logic before CCF capture compatibility is proven.
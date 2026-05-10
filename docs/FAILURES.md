# Failures

## Purpose

Tracks:
- broken assumptions
- implementation mistakes
- architectural drift
- failed experiments
- migration pain points
- unexpected repo behavior

Goal:
Prevent repeated mistakes and preserve operational learning.

## 2026-05-10 — Baseline SQL source of truth is unclear

Observation:
Codex discovery found that baseline `thoughts` table DDL and `match_thoughts` are not clearly defined in the primary `schemas/*` path. Evidence appears in docs/setup and deferred runtime surfaces instead.

Risk:
Schema and retrieval changes could drift across deployment surfaces if we assume `enhanced-thoughts/schema.sql` is the full canonical database definition.

Constraint:
Before retrieval or migration work, confirm where the active deployment gets baseline `thoughts` and `match_thoughts` definitions.
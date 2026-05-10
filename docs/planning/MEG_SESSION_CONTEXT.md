# Voltron Planning Context

## Project

Open Brain Voltron Mode

## Current Goal

Design a brownfield extension to Open Brain that promotes the Canonical Capture Framework (CCF) from prompt convention into structured operational memory semantics.

## Existing State

- Open Brain already has:
  - embeddings
  - semantic retrieval
  - MCP interfaces
  - REST APIs
  - agent memory APIs
  - multiple deployment surfaces

- CCF currently exists only:
  - in prompts
  - in captured text
  - in Ryan's operational behavior

## Important Constraints

- Preserve existing Open Brain behavior initially.
- Prefer extension over replacement.
- Avoid schema changes until ontology stabilizes.
- Avoid retrieval rewrites until operational value is proven.
- Keep upstream Open Brain clone untouched during planning.

## Current Theory

Voltron may begin as:
- parser layer,
- interpretation layer,
- operational indexing layer,
NOT necessarily a database rewrite.

## Known Repo Risks

- Metadata defined in multiple layers
- Multiple runtime surfaces
- Potential drift between deployments
- Retrieval contracts not centralized

## Current Planning Stage

Pre-specification architecture discovery.
No implementation approved yet.
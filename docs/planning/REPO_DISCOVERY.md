
• - open-brain/server/index.ts
      - role: Primary Supabase-hosted MCP server surface for Open Brain.
      - architectural observations: End-to-end capture/search lives here
        (capture_thought, search_thoughts, list_thoughts, thought_stats, plus
        ChatGPT-style search/fetch); embedding + metadata extraction are inline
        service calls; write path is upsert_thought then separate embedding
        update on thoughts.
      - constraints: Depends on OPENROUTER_API_KEY, MCP_ACCESS_KEY,
        SUPABASE_SERVICE_ROLE_KEY; metadata type taxonomy is hardcoded in prompt
        text.
      - extension opportunities: Central interception point for CCF normalization
        on MCP-origin capture and query policy annotations on retrieval.
      - risks: Logic duplication with other runtimes (REST/K8s/Vercel recipe) can
        drift; partial-write window exists between upsert and embedding update.
  - open-brain/integrations/open-brain-rest/index.ts
      - role: REST gateway for dashboard and non-agent-memory operational
        surfaces.
      - architectural observations: Contracts for /capture, /search (semantic/
        text), /thoughts, /thought/:id, /duplicates, /connections, /ingest;
        semantic retrieval uses match_thoughts; text retrieval uses
        search_thoughts_text; fallback metadata classifier exists when LLM
        unavailable.
      - constraints: Assumes enhanced schema columns and RPCs; auth model is
        shared access key; filters/sort allow-list is explicit.
      - extension opportunities: Best brownfield extension seam for CCF over REST
        payloads and response shaping, because most app clients already route
        here.
      - risks: Mixed semantics between metadata JSON and structured columns can
        diverge; duplicate scan is local token similarity (non-vector), creating
        ranking inconsistency with semantic search.
  - open-brain/integrations/open-brain-rest/README.md
      - role: Operational contract and required-shape documentation for REST
        deployment.
      - architectural observations: Declares explicit boundary: base thoughts
        surface here, Agent Memory in separate API.
      - constraints: Requires schemas/enhanced-thoughts + schemas/workflow-
        status; embeds compatibility placeholders (ingestion-jobs, reflections).
      - extension opportunities: Contract-level place to document CCF as API
        policy without changing runtime-specific MCP docs first.
      - risks: If code and README drift, downstream dashboards/agents may rely on
        stale endpoint behavior assumptions.
  - open-brain/schemas/enhanced-thoughts/schema.sql
      - role: Core thoughts table enrichment + retrieval/stats/connections/upsert
        RPC definitions.
      - architectural observations: Defines structured columns (type,
        source_type, importance, quality_score, sensitivity_tier), text search
        RPC, stats RPC, connections RPC, and canonical upsert_thought fingerprint
        dedupe behavior.
      - constraints: upsert_thought drives normalization defaults and dedupe
        keying; status defaults depend on type (task,idea -> new).
      - extension opportunities: Strongest schema boundary for introducing CCF
        canonical fields/mapping because all major capture paths call
        upsert_thought.
      - risks: Existing callers pass different metadata payload shapes; changing
        upsert semantics impacts MCP, REST, and agent-memory writeback
        simultaneously.
  - open-brain/schemas/agent-memory/schema.sql
      - role: Sidecar governed-memory schema (not replacing thoughts).
      - architectural observations: Defines operational-memory semantics in DB
        (memory_type, lifecycle_status, provenance_status, review_status), plus
        source refs, artifacts, relations, recall traces/items, audit events.
      - constraints: Trust model enforced at schema level (can_use_as_instruction
        check tied to provenance); requires pre-existing public.thoughts.
      - extension opportunities: Natural schema home for CCF operational-memory
        phases if CCF aligns with governed-memory lifecycle.
      - risks: Semantic overlap between thoughts.type and
        agent_memories.memory_type can create dual taxonomies.
  - open-brain/schemas/agent-memory/README.md
      - role: Governance model and default-policy documentation for sidecar
        memory.
      - architectural observations: Explicitly frames sidecar model and review-
        first trust defaults.
      - constraints: API and runtime behavior assumed to honor schema defaults
        (pending, evidence-first).
      - extension opportunities: Documentation anchor for CCF policy alignment
        with review/provenance lifecycle.
      - risks: If runtime logic bypasses or reinterprets defaults, governance
        intent can silently erode.
  - open-brain/integrations/agent-memory-api/index.ts
      - role: Runtime-neutral agent-memory API (recall/writeback/review/trace).
      - architectural observations: Recall pipeline = embed query ->
        match_thoughts -> join candidate agent_memories -> scope/policy filter ->
        ranking; writeback pipeline maps payload buckets to memory rows, performs
        safety blocking, writes to both thoughts and agent_memories, records
        audit + traces.
      - constraints: Uses fixed ranking weights and scope gates in code; schema
        version aliases accepted (openbrain.agent_memory.* and
        openbrain.openclaw.*).
      - extension opportunities: Direct extension seam for CCF operational-memory
        semantics and lifecycle gating without breaking base REST thought flows.
      - risks: Ranking/filter policy is code-local and not shared with base
        semantic retrieval; cross-surface consistency risk is high.
  - open-brain/integrations/agent-memory-api/README.md
      - role: Contract map for agent-memory endpoints and version aliases.
      - architectural observations: Documents runtime-neutral vs OpenClaw alias
        schema versions and complete endpoint set.
      - constraints: Separates agent-memory API from base REST gateway as an
        architectural boundary.
      - extension opportunities: Clean place to publish CCF contract
        compatibility matrix across runtimes.
      - risks: Dual version namespaces (neutral + alias) increase compatibility
        burden if CCF introduces new versions.
  - open-brain/recipes/openclaw-agent-memory/contracts/recall.schema.json
      - role: Typed recall request contract used by OpenClaw recipe ecosystem.
      - architectural observations: Encodes task types, scope controls, limits,
        sensitivity flags; strict additionalProperties: false.
      - constraints: Strong client validation means additive/shape changes are
        breaking unless versioned.
      - extension opportunities: CCF compatibility can be layered via new schema
        version while preserving current alias.
      - risks: Contract drift vs live API zod schema can produce false-valid/
        false-invalid payloads.
  - open-brain/recipes/openclaw-agent-memory/contracts/writeback.schema.json
      - role: Typed writeback contract for operational-memory capture payloads.
      - architectural observations: Memory payload categories (decisions/outputs/
        lessons/etc.), provenance/retention/visibility are explicit.
      - constraints: Strict schema with required blocks; role enums and
        visibility enums constrain producer runtimes.
      - extension opportunities: High-value anchor for CCF canonical capture
        payload modeling in brownfield mode.
      - risks: Contract category vocabulary may diverge from DB memory_type/
        runtime mapper if evolved independently.
  - open-brain/integrations/openclaw-agent-memory/plugin/src/index.ts
      - role: Tool-registration layer exposing openbrain_* operations to OpenClaw
        runtime.
      - architectural observations: Thin adapter over Agent Memory API client;
        tooling contract includes recall/writeback/usage/review/trace surfaces.
      - constraints: Plugin config/secret resolution and explicit tool list are
        hard requirements.
      - extension opportunities: Runtime-specific compatibility shim point for
        CCF without changing core API immediately.
      - risks: Tool surface can drift from API contract if plugin/client and API
        are versioned separately.
  - open-brain/integrations/openclaw-agent-memory/plugin/openclaw.plugin.json
      - role: Plugin manifest-level MCP/tool contract declaration.
      - architectural observations: Declares authoritative contracts.tools set
        and config schema.
      - constraints: OpenClaw runtime expects declared tools; missing or renamed
        tools break availability.
      - extension opportunities: Controlled place for phased CCF tool exposure
        strategy.
      - risks: Manifest/tool implementation mismatch leads to runtime
        registration failures or hidden tools.
  - open-brain/dashboards/open-brain-dashboard-next/lib/api.ts
      - role: Client-side REST contract consumer for dashboard-next.
      - architectural observations: Encodes practical API contract expectations
        (request params, response shapes, kanban assumptions, search modes).
      - constraints: Hard dependency on REST path and field names; dashboard
        treats IDs as strings and statuses/types as specific enums.
      - extension opportunities: Early compatibility checkpoint for CCF field
        additions/non-breaking response extensions.
      - risks: Any contract changes in REST without mirrored updates here will
        break UX surfaces silently.
  - open-brain/dashboards/open-brain-dashboard-next/lib/types.ts
      - role: Shared TS type boundary for thought, status, and agent-memory UI
        models.
      - architectural observations: Contains canonical frontend enums for thought
        types and kanban statuses; mirrors agent-memory response structs.
      - constraints: UI behavior tied to task/idea workflow and expected status
        progression.
      - extension opportunities: Useful place to evaluate whether CCF semantics
        fit existing UI type system or require parallel models.
      - risks: Type-level drift from backend contracts causes subtle rendering/
        filter bugs before runtime errors.
  - open-brain/integrations/kubernetes-deployment/index.ts
      - role: Self-hosted MCP server variant (Postgres direct, no Supabase
        client).
      - architectural observations: Replicates main MCP tool behavior with
        alternative infrastructure adapters.
      - constraints: Behavior parity is maintained by code duplication, not
        shared module.
      - extension opportunities: Validates which CCF logic belongs in shared
        domain layer vs deployment adapter layer.
      - risks: Highest drift surface; brownfield semantic changes must be ported
        manually across runtimes.
  - open-brain/recipes/vercel-neon-telegram/src/app/api/mcp/route.ts
      - role: Recipe MCP runtime surface for alternate deployment stack.
      - architectural observations: Independently defines capture_thought/
        search_thoughts/list_thoughts contracts and delegates to recipe libs.
      - constraints: Separate runtime + auth/rate-limit + data/ai helpers.
      - extension opportunities: Testbed for CCF compatibility patterns before
        touching primary production surfaces.
      - risks: Contract and behavior divergence from primary MCP server is likely
        over time.
  - open-brain/recipes/vercel-neon-telegram/sql/001-create-thoughts.sql and open-
    brain/recipes/vercel-neon-telegram/sql/002-match-thoughts.sql
      - role: Minimal schema + vector retrieval function for recipe deployment.
      - architectural observations: Declares embedding storage and cosine-match
        retrieval explicitly in SQL.
      - constraints: Simpler than enhanced-thoughts schema; fewer structured
        columns/policies.
      - extension opportunities: Useful lower-bound compatibility target for CCF
        “minimal deployment profile.”
      - risks: Feature skew vs main schema can make CCF semantics non-portable
        unless profile-aware.

  Overall drift/compatibility finding grounded in repo structure:

  - The architecture is intentionally multi-surface (MCP edge, REST edge, agent-
    memory API, K8s variant, Vercel recipe, OpenClaw plugin), but shared behavior
    is mostly duplicated rather than centralized; CCF planning should treat
    contract/version governance and cross-surface parity as first-class risks.

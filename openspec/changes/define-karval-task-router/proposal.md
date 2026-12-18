## Why

Agent operators need model choices that fit the task, comply with grants and policy, and can be explained after dispatch. Per-client rules drift, and receipts often conflate an intended model with execution. Karval Task Router defines a shared decision boundary while each host retains its own dispatch authority.

## What Changes

- Give conductors deterministic recommendations, validated bindings, and explicit dispositions for continuity, conflicts, approvals and outages.
- Give administrators portable policy and revision-bound changes, and give observers scoped evidence from decision through acceptance.
- Deliver starting with a testable foundation, then shared MCP, integrations, policy management, observation, analysis, enforcement, CLI and a stable compatibility contract. See the [roadmap](../../../docs/roadmap.md) and [canonical checklist](tasks.md).

## Capabilities

### New Capabilities

- `task-routing`: Category-only adapter, deterministic resolution and scoped decision APIs.
- `policy-storage`: Revisioned SQLite authority, effective profiles, TOML and semantic validation.
- `mcp-transport`: Authenticated MCP, typed results, discovery, caching and supported protocol eras.
- `access-security`: Scoped callers, data minimization, credential isolation and privacy controls.
- `skill-delivery`: Versioned KTR Skills over MCP and non-activating discovery.
- `host-integration`: Client capability qualification and native dispatch ownership.
- `policy-management`: Structured, reviewed proposal and revision operations.
- `routing-observability`: Correlated evidence, coverage denominator and optional telemetry export.
- `routing-intelligence`: Comparable analytics, provenance-aware replay and separate classifier evaluation.
- `dispatch-enforcement`: Evidence-gated host progression with immediate safe downgrade.
- `public-compatibility`: CLI, public versioned surfaces, conformance, Registry readiness and stable release criteria.

### Modified Capabilities

None. This is a greenfield proposal.

## Impact

Proposed TypeScript package, SQLite data store, SDK and classifier adapters, MCP and CLI contracts, host integrations and operational documentation. The current delivery consists of specifications and documentation. Session creation by KTR, inference proxying, automatic policy tuning, active deployments, public publishing and multi-writer service topology are outside this change's authorization. Optional extras are scoped in the [roadmap](../../../docs/roadmap.md).

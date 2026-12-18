# Roadmap

All milestones are future targets. This page describes exit outcomes; [OpenSpec tasks](../openspec/changes/define-karval-task-router/tasks.md) and [plan](../openspec/changes/define-karval-task-router/plan.md) define work and dependency order. Some technical lanes can qualify independently of milestone numbering.

| Target | Outcome | Exit evidence expected |
| --- | --- | --- |
| v0.1 Foundation | Route a synthetic task under a single revision and explain the result | Deterministic resolver cases, portable policy, database reopen and hard-deny controls |
| v0.2 Shared MCP | Two authorized clients share one service without scope leakage | Modern wire/schema tests, invalid-request controls and distinct scope projections |
| v0.3 Skills and integration | Qualified hosts can use tools, verified skill guidance and their own dispatch; the concrete classifier adapter is qualified separately | Manifest parity, disabled capability cases, client compatibility matrix (3.2) and separate JEV contract proof (3.3) |
| v0.4 Conversational management | Operators can preview typed changes and approve exact revisions | Independent approval, contention and idempotent readback with rollback as successor |
| v0.5 Observability | Explain coverage and requested/admitted/observed/outcome differences | Independent denominator and partial/unknown coverage cases |
| v0.6 Intelligence | Compare policy alternatives and evaluate classifier performance separately | Frozen replay, rate/currency provenance, permitted labeled corpus and missingness |
| v0.7 Enforcement | Enforce on defined host paths and safely reduce scope | Proven effect-boundary coverage, negative controls and opt-in audit/warn/enforce evidence |
| v0.8 Community and CLI | Provide a supported CLI and qualify distribution and conformance | CLI/MCP parity, safe diagnostics, truthful metadata and community channels, and the host matrix from 3.2; Inspector and metadata cannot substitute for it |
| v1.0 Stable compatibility | Publish a stable supported contract when approved | Release-candidate integrity, independent JEV proof from 3.3, qualified enforcement and distribution, compatibility and restore proof, and independent review |

## Optional or conditional

- Optional stdio, legacy protocol support and MRTR/elicitation require feature-specific qualification; tools must remain useful without them. Exclusive declarative authority and local Skills bootstrap, if shipped, are explicit opt-ins.
- OTel export is optional and off by default. Deployment-specific coverage promotion, public registry submission and releases require their own authority and evidence.
- MCP Apps (e.g. a decision or coverage panel), an OpenChamber extension and a separate host plugin can improve presentation or adoption. They are not prerequisites for 1.0, and cannot replace qualification and guard checks at the underlying effect boundary.

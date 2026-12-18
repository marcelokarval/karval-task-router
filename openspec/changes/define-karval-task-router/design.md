## Context

The [approved direction](brainstorm.md) separates classification, decisions, dispatch and observed execution. The planned service is vendor-independent. OpenCode and OpenChamber are integration targets; neither is a prerequisite to run the core. JEV is used only through a classifier boundary. There is no baseline KTR code or migration source.

## Goals / Non-Goals

**Goals:** reproducible decisions; explicit continuity and denial; portable, auditable policy; equivalent access controls on every transport; evidence with a measured coverage boundary; compatibility backed by real client/version tests.

**Non-Goals:** a model gateway, session creation, autonomous dispatch, implicit fallback after unclear admission, proactive tool invocation merely from skill discovery, unrestricted event collection, automatic policy learning or adopting any specific provider as a requirement.

## Decisions

### D1: Pure resolver and narrow classifier seam

Use strict TypeScript on supported Node.js LTS with npm. Transport, policy storage and the external classifier sit outside the pure resolver. A classifier sees only permitted normalized task features and returns a validated category, optional confidence and adapter provenance. Explicit denials, current grants and hard ceilings such as token or cost limits exclude bindings before ranking, including pinned, continued and contingency routes. If the sole usable binding cannot be shown to meet a mandatory ceiling, return a non-actionable result. Soft preferences only rank eligible candidates within the winning rule and cannot change its priority or override mandatory bindings. Equal competing rule priorities are configuration conflicts. See [routing requirements](specs/task-routing/spec.md).

Intersect verified pin, same-assignment/project/scope admission and required role constraints before classifying eligible new work. Missing continuation reference requires input; unverifiable or mismatched admission blocks even within the same project. Neither permits reclassification or dispatch. Before an effect, KTR validates the host-supplied target assignment and exact binding with current constraints and snapshots, and the host binds that validation to the real native dispatch.

Data crosses the classifier boundary only if explicitly allowed for the current trust domain; no free-text prompt enters the wire contract. Treat stale catalog or classifier availability separately from authoritative incompatibility. A route result carries expiry and snapshot versions and always requires current validation at use; validation is neither dispatch nor proof of admission.

### D2: One logical owner and isolated protocol adapters

Use an authenticated internal Streamable HTTP listener for shared deployments. The versioned official MCP SDK v2 adapter translates transport and negotiation without owning business rules. An optional stdio bridge uses the same authority through the internal endpoint, or runs the sole owner in explicitly selected single-client standalone mode. It cannot create a per-project shadow policy store. SDK types stop at the adapter boundary. JSON Schema 2020-12 validates public tool arguments and output; emit safe text only as a compatibility rendering of validated output. Use `server/discover` and per-request metadata for `2026-07-28`; fence any supported legacy `initialize` era behavior inside its own adapter. Negotiated MRTR may collect missing input; independently authenticated approval is still required for protected changes. See the [MCP spec delta](specs/mcp-transport/spec.md) and [documentary sources](../../../docs/references.md).

### D3: SQLite decides; TOML travels

The service serializes writes and reads one consistent effective revision per route. SQLite stores revisions and proposals, active pointers, decisions, structured evidence and idempotency records. Activation atomically verifies and consumes independent approval, checks expected revision and current semantic constraints, inserts the immutable revision and audit receipt, and moves the active pointer. Read back by receipt after uncertainty; no blind repeat. TOML bootstraps an empty store explicitly and otherwise uses the draft/approval path. An optional exclusive declarative mode disables mutation tools, records a digest-backed effective snapshot and never watches or merges another authority. Profiles and project constraints narrow infrastructure grants. See [storage](specs/policy-storage/spec.md) and [management](specs/policy-management/spec.md).

### D4: Evidence across trust boundaries

Resolve, validate and report through authenticated caller roles; authorization includes the resource and data projection. No host session identifier, model output, skill read, callback or form reply is delegated authority. Persist bounded normalized data only. A host dispatch token is outside this design: KTR supplies an expiring decision and hosts apply their own authorization. The [stage authority contract](../../../docs/contracts.md#stage-authority) distinguishes KTR emission, host request/admission/completion, competent runtime observation and independent acceptance. Deny unauthorized reports before they can fill a stage or count toward coverage. The eligible-occurrence inventory is independent of KTR event intake. See [security](specs/access-security/spec.md), [observability](specs/routing-observability/spec.md) and [enforcement](specs/dispatch-enforcement/spec.md).

### D5: Host adoption and evolution

Integrators qualify client build, transport, tool exposure, metadata, results and permissions before claiming support. Publish short optional skill workflows with origin-sensitive byte manifests. Compare policies on frozen normalized inputs and snapshots without JEV; evaluate the classifier on a separate authorized corpus. Keep the versioned MCP contract, policy format, CLI and skill resources separate from implementation internals and publish any supported compatibility commitments with evidence. See [host integration](specs/host-integration/spec.md), [skills](specs/skill-delivery/spec.md), [intelligence](specs/routing-intelligence/spec.md) and [public compatibility](specs/public-compatibility/spec.md).

## Risks / Trade-offs

- Shared service outage affects all consumers in one trust domain. Use explicit `unavailable`, bounded timeout and observable recovery; no unapproved route substitution or cross-domain fallback.
- One SQLite writer simplifies activation ordering at the cost of horizontal write scaling. Qualify realistic concurrency, local filesystem locking, backup and restore before making capacity claims.
- Catalog results age and host execution may differ. Revalidate at dispatch, expose observation coverage and preserve differences; never rely on cache TTL to authorize new effects.
- Validation and native dispatch cross an authority boundary. There is no distributed atomic commit between KTR and a host. Qualification needs a host-owned effect boundary with a defined freshness window and denial on unknown or changed inputs. If a host cannot provide that boundary, it may support guidance or observation without enforcement.
- A complete audit trail conflicts with data minimization. Keep reason codes, revision identifiers and provenance, with retention and missing-history states; avoid retaining prompts or correlatable raw host identifiers.
- Compatibility requires version-specific proof. Unsupported clients retain only explicitly qualified capabilities; newer protocol labels do not imply Skills, elicitation or enforcement support.

## Migration Plan

No current product state to migrate. Deliver the [roadmap](../../../docs/roadmap.md) through disposable synthetic fixtures, local single-writer state, authenticated internal MCP, explicit client opt-in and evidence-based promotion. A downgrade from enforcement leaves service authorization and existing evidence in place. Roll back policy via a new revision; test database restore and compatibility upgrades on isolated copies first. Rolling back a process version does not revert dispatches or policy writes.

## Open Questions

- **Dependency qualification:** the foundation and transport maintainers in tasks 1.1/2.1 must select supported Node LTS and pinned SDK/SQLite versions from package metadata and prove schema/contract parity. Do not land a shim or substitute a different major if parity fails.
- **Host capability proof (3.2):** the integrator needs approved target client builds, native capability receipts and disposable host fixtures. This proof supplies enforcement (7.1) and the distribution compatibility matrix (8.2). A deterministic classifier fixture suffices; a missing JEV contract does not block host qualification.
- **Concrete classifier proof (3.3):** the adapter maintainer separately needs a versioned JEV provider contract, a permitted feature set and an applicable data grant with synthetic or permitted fixtures. This proof gates JEV support and stable release (9.1); it does not gate the host matrix or qualified enforcement. Optional legacy/stdio, elicitation and later add-ons still require positive and disabled evidence before support can be claimed.
- **Deployment gates:** the operator in task 7.1 must supply an independently enumerated dispatch-path inventory, trustworthy capture, explicit scope and promotion approval. Uncovered paths remain outside any enforcement claim. No numeric thresholds are assumed for a deployment.
- **Publication gates:** Inspector and Registry metadata can be checked independently, but 8.2 cannot close its host compatibility claims without the matrix from 3.2. Stable compatibility (9.1) also consumes 3.3, 7.1 and 8.2. Verify ownership, disclosure channels and Registry metadata before any authorized publication; no channel or package is currently claimed live.

# Architecture

This is the target design. See the [OpenSpec design](../openspec/changes/define-karval-task-router/design.md) for scope, constraints and gaps; [ADRs](adr/README.md) explain alternatives.

## Components and ownership

| Component | Owns | Does not own |
| --- | --- | --- |
| Agent host and conductor | Intent normalization at entry, human/host selection and grants, native dispatch, continuation and reconciliation | Policy snapshot or fabricated execution evidence |
| KTR ingress | Protocol negotiation, validation, scope derivation, local authorized interfaces | Classification policy or native dispatch |
| Classifier adapter | Adapter contract, deadline, category, optional confidence, version/provenance | Model selection, authorization, provider failover |
| Resolver and services | Deterministic decisions, exact binding validation, policy and evidence operations | Host admission or observation without evidence |
| SQLite authority | Revision snapshots, decision/evidence records, audit and deduplication | Host runtime state or a credential store |
| Optional telemetry adapter | Bounded projection to an approved sink | Audit authority or proof of dispatch |

## Request lifetime

Authenticate the caller and scope the request. Validate the typed description and derive current grants; never derive them from caller labels. Resolve hard eligibility constraints, including budget ceilings, a verified pin, exact same-assignment admission and role before classification of eligible new work. Use a consistent policy and catalog snapshot and commit a redacted decision receipt before returning a binding. The host validates its actual target before the native effect and separately reports the stages it is authorized to report. At a retry boundary, repeat only a known idempotent KTR operation or reconcile the uncertain action with its authoritative owner.

## Trust boundaries

- **Host → KTR:** token and scope checks gate the operation, object and result fields. Session metadata never grants access. Default runtime credentials cannot import policy or report as another host.
- **KTR → classifier:** bounded feature allowlist, route-specific data grant and separate scoped credentials. The response cannot select a model or carry instructions. No adapter destination comes from caller text.
- **Policy proposal → active revision:** an immutable digest and last-seen revision bind approval. A distinct authenticated approver authorizes the exact operation; the activation transaction validates scope, expiry and current constraints.
- **KTR → host effect:** an operator authorizes real work and the host owns the effect boundary. It validates and dispatches the same assignment, scope and exact binding; a route or callback cannot authorize a substitution. In qualifying enforce mode the host verifies freshness immediately at that boundary and fails closed on uncertainty.
- **Event ingest → analytics/export:** [stage authority](contracts.md#stage-authority) follows the source: internal KTR decision, native host request/admission/completion, competent runtime observation, and independent review acceptance. Authentication alone cannot fill a stage. Check the grant and provenance before writing evidence or contributing to the coverage numerator. Outbound telemetry is a separate opt-in projection.

## Operating boundary

Target one logical service per installation or trust domain, one controlled SQLite writer, and any qualified clients behind authenticated internal HTTP. Only explicitly qualified compatibility configurations may provide stdio or legacy protocol. There is no automatic second writer, shared filesystem across hosts, unauthenticated remote route or implicit failover to an alternate service. See [configuration](configuration.md) for authority modes and [operations](operations.md) for evidence and recovery.

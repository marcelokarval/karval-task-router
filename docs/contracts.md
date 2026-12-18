# Proposed contracts

These are prospective KTR wire semantics. No executable JSON Schema, CLI, or `server.json` is currently shipped. Normative behaviors are in the [OpenSpec deltas](../openspec/changes/define-karval-task-router/proposal.md#new-capabilities); [examples](examples.md) use fictional values.

## MCP boundary

Use versioned object schemas in JSON Schema Draft 2020-12. Validate incoming arguments without coercion, reject extra fields, size-bound paged lists and validate output before releasing it. The future schema bundle uses repository-local, versioned references, with no network schema resolution. Public tool names use snake case; numeric costs avoid binary rounding by using decimal strings with ISO currency and a rate version when estimated. Time values are UTC with explicit offset. Transport protocol version, KTR contract version and policy revision are independent.

For modern calls, the SDK adapter returns MCP's completed result envelope (`resultType: "complete"`) and `structuredContent` conforming to the advertised `outputSchema`. Compatibility `content` serializes the same authorized projection. Invalid JSON-RPC or protocol parameters remain protocol errors; invalid credentials remain transport authorization failures. Recognized routing dispositions are typed results. A tool execution failure such as a failed evidence write uses `isError: true` and safe diagnostics; no exception bodies, private payloads or stack traces are returned. The service reauthorizes at invocation even when a tool was already discovered. A `needs_input` domain result is useful without a capable form UI; negotiated `input_required` for optional MRTR is a different envelope.

## Decisions

`route_task` receives `request_id` (idempotency key in authenticated scope), `assignment_id`, `project_id` (requested scope selector), `profile`, `mode` (`new` or `continuation`), bounded `features`, and verified-reference selectors for pin and required role when applicable. Feature examples are enum-valued `work_kind`, `access`, `data_class` and allowlisted capability requirements. Caller-provided scope, pin text or role claims do not establish grants; the service resolves references through its current trusted source.

For `continuation`, supply `admission_ref` referencing prior verified admission for the same `assignment_id`, project and authenticated scope, with the admitted exact binding. The service returns `needs_input` (`ADMISSION_REFERENCE_REQUIRED`) if that field is absent, or `blocked` (`ADMISSION_UNVERIFIED`) if the supplied reference is invalid, unverifiable or mismatched, including a different assignment in the same project and scope. Disclose no foreign admission details. Neither disposition allows a binding, classifier call, contingency, or dispatch on that request. A matching verified admission with a still-eligible binding returns `preserve` without classification.

A persisted decision contains `contract_version`, `decision_id`, `request_id`, `assignment_id`, `project_id`, `policy_revision`, `catalog_revision`, `capability_revision`, `created_at`, `expires_at`, `status` and `reason_codes`. Optional `classification` contains `category`, `confidence` (omit when unknown), `source` and `source_revision`. Persist only minimized values for the designated retention period. `binding` has `provider`, `model` and `variant` (`null` only for an explicitly variantless catalog entry). It is present precisely when specified below. Caller-visible reason IDs distinguish selection, constraints and evidence; reason text may evolve.

| Status | Binding | Example reason | Host interpretation |
| --- | --- | --- | --- |
| `resolved` | Required | `POLICY_MATCH` | Validate before native dispatch |
| `preserve` | Required | `CONTINUITY_MATCH` | Validate the already admitted binding and continue via the native route |
| `fallback` | Required | `CLASSIFIER_TIMEOUT`, `CONTINGENCY_AUTHORIZED` | Only the explicit, validated contingency for that trigger |
| `needs_input` | Absent | `REQUIRED_FEATURE_MISSING`, `ADMISSION_REFERENCE_REQUIRED` | Request only the missing, allowable field |
| `needs_approval` | Absent | `APPROVAL_REQUIRED` | Require a verified approval source before a fresh route |
| `blocked` | Absent | `BINDING_CONFLICT`, `GRANT_DENIED`, `ADMISSION_UNVERIFIED`, `BUDGET_LIMIT_EXCEEDED` | No usable recommendation |
| `unavailable` | Absent | `CLASSIFIER_UNAVAILABLE`, `SNAPSHOT_UNAVAILABLE`, `BUDGET_LIMIT_UNVERIFIED` | Reconcile availability and request again only under the intended scope |

`explain_decision({decision_id})` reads the recorded decision under current read grants. It can explain a historic outcome without making it actionable. `validate_binding({decision_id, assignment_id, binding})` requires the host's actual target assignment, independently matched against the decision's assignment, project and authenticated scope. Check the exact tuple, current grants and hard constraints, eligible disposition, expiry, and matching current snapshots. Its typed result is `{valid, reason_codes, policy_revision}` when the revision can be established. Missing target is invalid input; a nonmatching target fails validation even with the same project and tuple. The host must bind a successful check to the same native assignment, project, scope and binding before any dispatch. Use a fresh request key after legitimate expiry. If persistence fails or the reply is lost, reconcile using the same scoped key before issuing another operation; no unrecorded decision is actionable.

### Budget eligibility

A hard token or cost ceiling uses the current policy-approved bound, scope and units. Compare every applicable binding, including a mandatory binding or contingency, before ranking. A proven bound equal to the ceiling passes that check; a bound above it is ineligible. When no actionable result remains because the applicable ceiling cannot be verified, return `unavailable` without a binding. When all applicable routes are known to exceed the ceiling, return `blocked` without a binding. A soft cost, rate, latency or token preference orders eligible options within the winning priority; it cannot restore an excluded option or elevate a lower-priority rule. See [operator configuration](configuration.md#policy-authority-and-profiles).

## Tool groups

| Call | Scope and behavior |
| --- | --- |
| `get_status` | Current service/protocol/contract, enabled supported features, health and revisions visible to caller; no credentials or system paths |
| `list_models`, `list_categories` | Scoped catalog and classifier category projections including origin, revision and freshness; pagination never grants another scope |
| `get_policy`, `list_profiles`, `get_effective_policy` | Authorized snapshot, profile catalog or project-narrowed view with revision |
| `route_task`, `explain_decision`, `validate_binding` | [Decision lifecycle](#decisions); runtime-scoped, no native dispatch |
| `report_dispatch`, `report_outcome` | [Event lifecycle](#evidence), checked [authority by stage](#stage-authority), scope and provenance |
| `propose_policy_change`, `validate_policy`, `simulate_policy` | Typed draft, shape/semantic validation, bounded before/after preview, respectively |
| `apply_policy_change`, `rollback_policy` | Independent approval, expected revision, idempotency and scoped readback |
| `list_policy_revisions`, `export_policy`, `import_policy` | Scoped read, canonical TOML projection, import to inert draft, respectively |
| `routing_summary`, `routing_distribution`, `routing_compliance`, `routing_anomalies`, `routing_quality` | Bounded interval and project scope; include observation status, denominator, units and comparable cohort identifiers |
| `compare_policies`, `replay_decisions` | Use identified snapshots and authorized fixtures, no JEV call, no host effects or live decision writes |

List requests use a bounded limit and opaque cursor tied to caller, scope, query and snapshot. Stale cursors return an explicit restart disposition. `get_policy` returns only the authorized projection; viewing a scoped active revision is not permission to administer it.

## Policy mutation

`propose_policy_change` binds typed operations, `expected_revision` and explicit target scope into a proposal ID and canonical digest. `validate_policy` checks that proposal's shape and semantic references; `simulate_policy` takes a proposal ID plus a bounded, authorized fixture-set reference. `import_policy` parses the bounded TOML value and binds the same inert proposal semantics. Prefer editing identified rules/profiles over an arbitrary script or file path.

`apply_policy_change` accepts `proposal_id`, `expected_revision`, `approval_id` and `idempotency_key` in authenticated target scope. `rollback_policy` instead takes `target_revision` and a matching rollback approval for the current expected revision. A trusted approval source binds approver, executing subject, target, operation, digest, expected revision, expiry and unique nonce. The raw approval token is never model data. The service rechecks current authorization before returning an old receipt. For a successful same-key replay, check actor, scope and canonical payload before returning the original revision, even though the active revision has since changed. Reuse with different parameters fails. Retention of idempotency records bounds the replay guarantee; a client with an uncertain expired receipt must reconcile revisions and audit history, not guess it is safe to restart.

## Evidence

A report has `event_id`, `occurrence_id`, `assignment_id`, `decision_id` when known, `stage`, `occurred_at` and allowlisted `provenance`; the server records receipt time and derives source and scope from authentication. Each attempt has a separate occurrence ID. An authorized report without a verified decision link can record the stage it proves; a supplied `decision_id` alone does not prove the link. Outcome records distinguish `completion`, `review_acceptance` and `rework` with `outcome_kind` and retain no content. Authorized disputed reports remain distinct, never silently merged into a known binding.

### Stage authority

| Event | Authorized source and evidence |
| --- | --- |
| `classified`, `resolved` | KTR internal classification/decision emission only; never through a report tool |
| `requested`, `accepted` | `report_dispatch` from the scoped host; the native request and the admission receipt are separate facts |
| `observed` | `report_dispatch` with an authorized, competent runtime source and provenance for the effective binding; host submission, admission or callback alone is insufficient |
| `outcome` / `completion` or `rework` | `report_outcome` from the authorized scoped host with completion or rework evidence |
| `outcome` / `review_acceptance` | `report_outcome` with evidence from the separately authorized independent reviewer; host completion cannot fill acceptance |

Authenticate the reporter, verify authorization for that operation **and** stage/outcome kind in the assignment/occurrence scope, and verify the provenance required for the stage. Trust cannot come from the value of the `stage` or `provenance` field alone. A host relaying evidence cannot substitute its host grant for the required runtime source or review authority. Reject unauthorized reports before storing a stage or counting a coverage match; previously accepted evidence is preserved.

Store aggregates and decisions under explicit scope/retention. Access to historical replay inputs is separate from access to aggregate metrics. The independent denominator uses distinct eligible occurrence IDs under a versioned inventory for a stated period.

For the [coverage numerator](../openspec/changes/define-karval-task-router/specs/routing-observability/spec.md#requirement-independent-coverage-denominator), count an eligible occurrence once only when authorized dispatch evidence for that exact occurrence establishes an unambiguous link to a persisted [KTR decision](#decisions). Verify that the inventory entry, dispatch evidence and decision agree on the assignment, project and authenticated scope. Finding a decision for the same assignment or receiving a `decision_id` without proof of its association to that dispatch is insufficient. Requests or admissions alone, missing, unverified, ambiguous or mismatched references, and rejected reports give no numerator credit and leave the denominator unchanged.

Coverage divides those linked occurrences by the independent total. It does not require an observed binding or agreement with the recommendation. Report observed binding compliance separately: exact matches to the linked recommendation divided by linked occurrences with a verified comparable observation. Show the subset and total together. Complete zero volume has an undefined rate; partial or unknown capture is not zero.

## CLI and release surfaces

Future `ktr` groups: `init` (non-clobbering local config), `serve` (explicit startup), `doctor` (offline default), `status`, `route`, `models`, `policy`, `decisions`, `metrics` and `replay`. Planned exit groups: `0` for a successful read or usable route; `1` for operation/system failure; `2` for usage/validation errors; `3` for a well-formed route without a usable binding. `--json` returns a versioned projection; diagnostics go to stderr. Mutations use the same MCP operation permissions and approval contracts. No CLI command launches agent work.

The current target bundle will include generated and checked schemas, portable TOML examples, skill sources and manifest, and release-conditional `server.json`. For the latter verify the Registry schema identifier, namespace ownership, package/version and actually supported transport; type information about public remotes cannot be inferred from a local setup. Qualification does not authorize package or Registry publishing.

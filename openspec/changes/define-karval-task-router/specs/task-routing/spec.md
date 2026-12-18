## ADDED Requirements

### Requirement: Constraints and classification precedence
The resolver SHALL check grants and hard constraints, then intersect verified pins, admitted continuity and required role bindings in that order. Continuity SHALL require verified admission for the same assignment, project and authenticated scope. Only eligible unbound new tasks can be classified. The JEV adapter SHALL exchange permitted features for category, optional finite confidence in [0,1] and provenance, never a binding or authority.

Rule: BR-ROUTE-PRECEDENCE
Decision: approved

#### Scenario: New task classification stays within the authorized feature set
Scenario ID: AC-ROUTE-NEW
- **WHEN** a new unbound task is eligible and the requested data scope permits the classifier
- **THEN** only allowlisted normalized features go to the adapter, and only its valid category proceeds to policy selection; malformed responses, including model choices or unknown categories, are unusable

#### Scenario: Exact eligible continuation bypasses classification
Scenario ID: AC-ROUTE-PRESERVE
- **WHEN** the continuation references verified admission for the same assignment, project and authenticated scope and the exact binding is still eligible
- **THEN** return `preserve` with that binding and make no classifier call

#### Scenario: Continuation without its admission reference needs input
Scenario ID: AC-ROUTE-CONTINUITY-MISSING
- **WHEN** `mode` is `continuation` and no admission reference accompanies the request
- **THEN** return `needs_input` without a binding; do not classify, select a contingency or enable dispatch

#### Scenario: Continuation cannot reuse admission from another assignment
Scenario ID: AC-ROUTE-CONTINUITY-INVALID
- **WHEN** a supplied admission reference is invalid or unverifiable, belongs to a different project or scope, or names a different assignment even in the same project and scope
- **THEN** return `blocked` without a binding; do not treat the task as new, classify, select a contingency or enable dispatch

#### Scenario: Concrete JEV adapter qualifies independently of host clients
Scenario ID: AC-ROUTE-JEV-ADAPTER
- **WHEN** the selected provider contract and permitted fixtures are qualified independently of host clients
- **THEN** the concrete adapter emits only validated category/optional confidence/provenance, and forwards only allowlisted features on an authorized route
- **AND** on invalid contract output, timeout or missing data grant the adapter cannot supply a binding or broaden selection authority; without qualification no concrete JEV support is claimed

#### Scenario: Conflicting pins and explicit denials prevent selection
Scenario ID: AC-ROUTE-CONFLICT
- **WHEN** verified pin and continuation disagree or the mandatory binding violates a current grant
- **THEN** return `blocked` without a binding or classifier request

### Requirement: Deterministic decision and explicit contingency
`route_task` SHALL select eligible exact bindings deterministically using one policy revision and catalog/capability snapshots and block ambiguity. `explain_decision` SHALL read the durable scoped [receipt](../../../../../docs/contracts.md#decisions). Before host use, `validate_binding` SHALL match the host's target `assignment_id`, exact tuple, project and authenticated scope and recheck grants, constraints, expiry and snapshots.

Rule: BR-ROUTE-RESOLUTION
Decision: approved

#### Scenario: Threshold boundary and stable ordering
Scenario ID: AC-ROUTE-THRESHOLD
- **WHEN** confidence equals the configured threshold and two eligible bindings have an explicit order under the unique winning rule
- **THEN** return `resolved` for the first eligible binding, identically for the same frozen inputs; a tied conflicting winning rule instead blocks and an absent required confidence cannot satisfy the threshold

#### Scenario: Classifier failure tests authorized and absent contingency
Scenario ID: AC-ROUTE-FALLBACK
- **WHEN** the classifier times out
- **THEN** return `fallback` only with an eligible route explicitly authorized for timeout; without one, return `unavailable` unless a known hard exclusion requires `blocked`
- **AND** apply the same trigger-and-grant check to unusable categories and missing eligible normal routes; a known policy exclusion is `blocked`, not an unavailable dependency

#### Scenario: Missing input and missing approval have different dispositions
Scenario ID: AC-ROUTE-BLOCKERS
- **WHEN** a required task feature is missing, or all task features are known but a permitted route requires independently verified approval
- **THEN** return `needs_input` in the first case and `needs_approval` in the second, neither with a binding

#### Scenario: Durable explanation does not substitute for fresh validation
Scenario ID: AC-ROUTE-REVALIDATE
- **WHEN** a decision was saved under an earlier policy revision or the caller now requests a different variant
- **THEN** explanation preserves the original identifiers, revisions, expiry, disposition and reason codes, but validation rejects the stale or nonmatching binding
- **AND** an exact in-window retry under current authorization can recover the original receipt, while failed persistence never yields an actionable binding

#### Scenario: Validating a binding checks the actual host target
Scenario ID: AC-ROUTE-ASSIGNMENT-BINDING
- **WHEN** a host supplies the assignment it will dispatch and the exact tuple from a fresh decision with matching project, scope, grants and snapshots
- **THEN** validation succeeds for that target only; a missing target is invalid input, and a different target fails even in the same project with an identical tuple

### Requirement: Mandatory budget eligibility and soft preferences
All bindings, including mandatory and contingency bindings, SHALL meet applicable hard budget ceilings before ranking. Proof of compliance SHALL use the current policy-approved basis and units. An over-ceiling route is ineligible; an unverified ceiling check cannot produce an actionable binding. Soft preferences SHALL order only eligible candidates within the winning rule and cannot override rule priority or mandatory bindings.

Rule: BR-ROUTE-BUDGET
Decision: approved

#### Scenario: Only candidate is over the hard ceiling
Scenario ID: AC-ROUTE-BUDGET-OVER
- **WHEN** the sole applicable candidate is known to exceed the hard ceiling and no eligible contingency exists
- **THEN** return `blocked` with `BUDGET_LIMIT_EXCEEDED` and no binding

#### Scenario: A more expensive candidate is eligible at the ceiling
Scenario ID: AC-ROUTE-BUDGET-ELIGIBLE
- **WHEN** a cheaper candidate violates a hard constraint, a more expensive candidate meets all constraints at the ceiling under the winning rule, and a lower-priority rule offers a cheaper eligible candidate
- **THEN** select the more expensive eligible candidate under the winning rule; budget preference cannot restore the excluded route or elevate the lower-priority rule
- **AND** when the winning rule has two eligible candidates and configures a soft preference for lower cost, apply it only between those candidates

#### Scenario: A contingency cannot exceed the hard ceiling
Scenario ID: AC-ROUTE-BUDGET-FALLBACK
- **WHEN** a supported contingency trigger fires and its only authorized replacement exceeds the applicable ceiling
- **THEN** return `blocked` with `BUDGET_LIMIT_EXCEEDED` and no binding, never `fallback`

#### Scenario: Budget compliance is unverified
Scenario ID: AC-ROUTE-BUDGET-UNKNOWN
- **WHEN** no otherwise eligible binding can demonstrate compliance with a mandatory ceiling, or the mandatory exact binding cannot demonstrate compliance
- **THEN** return `unavailable` with `BUDGET_LIMIT_UNVERIFIED` and no binding; an unverified candidate stays ineligible even if a separate verified candidate can be selected for unbound work

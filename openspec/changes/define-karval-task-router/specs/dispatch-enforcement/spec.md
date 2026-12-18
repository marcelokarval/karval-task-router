## ADDED Requirements

### Requirement: Progressive, scoped host-side enforcement
Guidance SHALL recommend/explain; Observability SHALL record/compare. Enforcement SHALL be a qualified host pre-effect control with `off`, `audit`, `warn`, `enforce` modes. Promotion SHALL require explicit authority, enumerated paths, independent capture and bypass-resistance proof. Enforced paths SHALL fail closed on denied or unavailable authorization, scope, revision or exact-binding validation, with no silent downgrade.

Rule: BR-ENFORCE-PROMOTION
Decision: approved

#### Scenario: Qualified enforce blocks a binding mismatch before effects
Scenario ID: AC-ENF-BLOCK
- **WHEN** a promoted covered host path attempts an assignment or binding that no longer matches its decision or cannot revalidate
- **THEN** the host prevents its native submission and records the reason, including outages, drift or stale evidence about the owner, exact binding and active permissions

#### Scenario: Warn records or surfaces without claiming a stop
Scenario ID: AC-ENF-WARN
- **WHEN** that same mismatch occurs in `warn`, or in `audit` or `off`
- **THEN** warn surfaces an actionable message and records the observation, audit records without warning, and off adds no KTR pre-dispatch check; existing native guards still apply

#### Scenario: Missing evidence blocks promotion and downgrade is explicit
Scenario ID: AC-ENF-GAP
- **WHEN** an eligible path lacks independent capture, fresh proof or authority, or coverage is lost after promotion
- **THEN** no new enforce scope is activated, existing enforced paths raise a fault and fail closed where assurance is lost, and any authorized reduction is audited without affecting existing receipts

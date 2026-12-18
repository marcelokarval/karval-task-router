## ADDED Requirements

### Requirement: Conversational intent becomes a structured proposal
The chat agent SHALL translate free language into typed operations. `propose_policy_change` and `import_policy` SHALL create inert scoped drafts. `validate_policy` SHALL check shape and policy semantics; `simulate_policy` SHALL preview bounded frozen fixtures without activation or live decision writes. `list_policy_revisions` and `export_policy` SHALL omit credentials and private evidence.

Rule: BR-MGMT-DRAFT
Decision: approved

#### Scenario: A conversational preference previews a diff
Scenario ID: AC-MGMT-PREVIEW
- **WHEN** an authorized proposer turns a cost preference into a typed patch against the active revision
- **THEN** return its canonical digest, diff and validation/simulation results through the separate operations without any activation

#### Scenario: Free text, excess scope and invalid imports cannot activate
Scenario ID: AC-MGMT-REJECT
- **WHEN** a mutation receives bare prose, a caller lacking the grant, or a TOML import violating policy semantics
- **THEN** reject or report validation errors without changing the active revision; no embedded instruction is executed

### Requirement: Atomic authorized activation and rollback
`apply_policy_change` and `rollback_policy` SHALL verify independent approval for exact operation, subject, scope, digest, expected revision and expiry. A single SQLite transaction SHALL revalidate and compare, consume approval, write revision and audit/idempotency receipt, and advance the pointer. Rollback SHALL append a revalidated successor. Authorized same-key replay SHALL reconcile without repeating effects.

Rule: BR-MGMT-COMMIT
Decision: approved

#### Scenario: Armed approval commits and is replayable after reply loss
Scenario ID: AC-MGMT-COMMIT
- **WHEN** a properly approved request commits but its response is lost
- **THEN** the same currently authorized key and payload recover one immutable result, and active-revision readback identifies the committed revision without writing a second one

#### Scenario: Concurrent edits and payload drift do not consume valid unrelated approvals
Scenario ID: AC-MGMT-RACE
- **WHEN** two approved different edits target the same revision or a caller changes the approved digest or scope
- **THEN** at most one advances the pointer; stale or mismatched requests, conflicting key reuse, cross-scope receipts and self-approval by the proposer fail without partial state

#### Scenario: Rollback revalidates and appends a successor
Scenario ID: AC-MGMT-ROLLBACK
- **WHEN** a rollback target has compatible historical content and valid current approval
- **THEN** create a new successor revision referencing the target; if that content now violates constraints, reject without moving or deleting history

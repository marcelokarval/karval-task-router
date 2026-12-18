## ADDED Requirements

### Requirement: Native dispatch remains external
The conductor SHALL own native dispatch, admission, continuation and reconciliation. KTR MUST NOT create sessions, invoke providers for dispatch or retry host operations. Qualified integrations SHALL preserve exact binding and authorization. `ai.opencode/sessionID` is optional opaque scoped correlation. Support claims SHALL identify the actual client build and qualified surface.

Rule: BR-HOST-OWNERSHIP
Decision: approved

#### Scenario: Qualified host dispatch and return remain separate receipts
Scenario ID: AC-HOST-NATIVE
- **WHEN** a qualified host validates a current decision and calls its own explicitly authorized native dispatch route
- **THEN** the host verifies that the validated target assignment, project, scope and exact binding are the ones passed to native dispatch, and reports requested and accepted stages separately
- **AND** a qualifying OpenChamber ownWork callback is matched to the same occurrence; KTR emits no dispatch call and host qualification can use a deterministic classifier fixture without claiming JEV support

#### Scenario: Unknown admission or insufficient host capabilities do not dispatch a substitute
Scenario ID: AC-HOST-UNKNOWN
- **WHEN** a callback is missing, the validated target differs from the native dispatch target, a requested variant cannot be bound, or a client lacks reliable validation support
- **THEN** mark the relevant stage unknown or unavailable, preserve existing receipt, and reconcile native state before any further authorized submission; do not substitute a client or route

#### Scenario: Direct and pooled tool paths preserve scope
Scenario ID: AC-HOST-POOL
- **WHEN** a qualifying OpenCode build exposes both Code Mode and direct tools across workspaces sharing connection settings
- **THEN** equivalent authorized requests return equivalent projections while different workspace grants and optional session correlation stay isolated

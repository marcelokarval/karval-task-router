## ADDED Requirements

### Requirement: Single revision authority and portable profiles
Default operation SHALL use one SQLite policy authority: explicit empty-store bootstrap, consistent revision reads, serialized writes and immutable revisions/receipts. Versioned TOML SHALL round-trip as data without credentials, audit evidence or live activation. Optional declarative mode SHALL use reviewed digest-backed snapshots with mutation disabled and no file watching, dual writes or implicit transitions.

Rule: BR-POLICY-AUTHORITY
Decision: approved

#### Scenario: Existing policy survives restart and an unrelated TOML file
Scenario ID: AC-STORE-RESTART
- **WHEN** the store is reopened under SQLite authority and a different TOML file is present
- **THEN** the last committed active revision and receipts remain authoritative; only a deliberate import can make a draft

#### Scenario: Bootstrap and declarative selection are exclusive
Scenario ID: AC-STORE-MODES
- **WHEN** valid TOML bootstraps an empty store, or both authority modes are requested for the same instance
- **THEN** the first operation creates a single initial revision with an audit record; the conflicting configuration fails closed before serving

### Requirement: Policy compilation and scoped discovery
Policy SHALL define `minimal`, `balanced`, `economy`, `quality` and `local-only`; project overlays SHALL only narrow eligibility and permissions. The compiler SHALL reject unresolved references, invalid variants, cycles and ambiguous or contradictory rules. `get_policy`, `list_profiles` and `get_effective_policy` SHALL expose only authorized projections and revisions.

Rule: BR-POLICY-COMPILE
Decision: approved

#### Scenario: A project narrows an allowed profile
Scenario ID: AC-STORE-NARROW
- **WHEN** a project removes one candidate from an allowed profile without altering the remaining order
- **THEN** the effective policy shows explicit priorities, the ordered subset and base revision, and routing cannot select the removed candidate or add a destination, binding or fallback
- **AND** selecting `local-only` SHALL exclude remote bindings and remote classification even if the installation grants them for another profile

#### Scenario: Compiler rejects ambiguity, cycles and escalation
Scenario ID: AC-STORE-INVALID
- **WHEN** a policy has an equal-priority overlap with different effects, cyclic inheritance/fallback, an unknown model, invalid variant, contradictory mandatory bindings, or a project grants a new provider
- **THEN** report a typed diagnostic per defect and leave the effective revision unchanged

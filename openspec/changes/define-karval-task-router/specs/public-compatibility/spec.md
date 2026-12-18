## ADDED Requirements

### Requirement: CLI parity and inert diagnostics
The CLI SHALL expose `init`, `serve`, `doctor`, `status`, `route`, `models`, `policy`, `decisions`, `metrics` and `replay` with documented text/JSON and exits. It SHALL share MCP authorization and validation, default diagnostics to offline and non-mutating, and protect existing data during `init`. The CLI SHALL NOT dispatch sessions.

Rule: BR-PUBLIC-CLI
Decision: approved

#### Scenario: Structured CLI and MCP results agree under the same snapshot
Scenario ID: AC-PUBLIC-PARITY
- **WHEN** a qualified CLI client calls the scoped routing service with the same identity and normalized inputs as MCP
- **THEN** its JSON preserves the decision fields and recognized dispositions without special privileges or a dispatch side effect

#### Scenario: Offline doctor and init collisions leave state unchanged
Scenario ID: AC-PUBLIC-CLI-SAFE
- **WHEN** a caller runs default offline diagnostics or attempts `init` over an existing configuration
- **THEN** doctor performs no external calls or active writes and init reports the conflict without replacing content

### Requirement: Stable contract and evidence for public claims
The stable release SHALL publish versioned MCP tool/schema, CLI, TOML and skill contracts, support floors and deprecation policy. Release claims SHALL cite deterministic schema/manifest, conformance, client-version, migration, restore and artifact-provenance evidence. A future `server.json` SHALL match the official schema and verified package, transport and ownership. Optional extensions SHALL remain separately qualified.

Rule: BR-PUBLIC-COMPAT
Decision: approved

#### Scenario: Qualified upgrade keeps declared API semantics
Scenario ID: AC-PUBLIC-UPGRADE
- **WHEN** the release candidate is tested with declared previous supported inputs, policy exports, database snapshots and clients
- **THEN** documented compatible surfaces retain their semantics or have an explicit version/deprecation migration, and client claims cite observed evidence

#### Scenario: Missing feature proof or Registry ownership blocks its claim
Scenario ID: AC-PUBLIC-CLAIMS
- **WHEN** Inspector succeeds but a client extension is untested, or Registry metadata cannot be validated against ownership and package evidence
- **THEN** the untested extension remains unqualified, and valid Inspector or Registry metadata cannot replace the required host compatibility evidence; unverified ownership prevents any Registry publication claim
- **AND** JEV support requires its own adapter proof; MCP Apps, the OpenChamber extension and a host plugin remain separate claims, and publication requires explicit authorization and truthful community/security channels

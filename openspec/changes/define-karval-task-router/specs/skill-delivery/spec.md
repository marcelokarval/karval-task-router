## ADDED Requirements

### Requirement: Versioned Skills with a static manifest
When enabled, KTR SHALL declare `resources` and `io.modelcontextprotocol/skills`, implement `skills/list` and `skills/get`, and serve files by `resources/read` per SEP-2640. The four skills SHALL have short instructions and static URI/byte-length/SHA-256 manifests. Retrieval SHALL NOT activate or grant access. Activation SHALL verify origin, integrity and required host approval; a local entry cannot fork the source.

Rule: BR-SKILL-INTEGRITY
Decision: approved

#### Scenario: List, lookup and resource bytes agree
Scenario ID: AC-SKILL-MANIFEST
- **WHEN** a qualified client lists then directly looks up a skill and requests one declared URI
- **THEN** both metadata paths agree on all manifest members and the source bytes match size and digest for routing, policy-management, observability and calibration; no tool executes from reading them

#### Scenario: Unlisted bytes or unsupported clients cannot silently load
Scenario ID: AC-SKILL-DENY
- **WHEN** a file is out of manifest, bytes change after approval, or a supported tools-only client has no Skills extension
- **THEN** the server denies unserved URIs, a qualified host refuses stale content pending refresh and approval, and the tools-only path remains available without activation

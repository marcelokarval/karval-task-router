## ADDED Requirements

### Requirement: Shared modern service with bounded compatibility
One service per trust domain SHALL use authenticated internal Streamable HTTP. An isolated official TypeScript SDK v2 adapter SHALL target MCP `2026-07-28`, including stateless requests, `server/discover` and per-request capabilities. Tool inputs and `structuredContent` outputs SHALL pass JSON Schema 2020-12 validation. Any legacy or stdio adapter SHALL be explicit, separately qualified and bound to the same authority.

Rule: BR-MCP-VERSION
Decision: approved

#### Scenario: Independent modern requests share an authoritative revision
Scenario ID: AC-MCP-DISCOVER
- **WHEN** two authenticated clients discover the service and call scoped tools using the supported protocol without a previous session
- **THEN** both see one authority, supported versions, valid method metadata and schema-valid responses; no transport session ID is minted
- **AND** `get_status`, `list_models` and `list_categories` return only scoped availability, capabilities, provenance and revisions; catalogs do not report execution

#### Scenario: Unsupported protocol and disabled legacy paths are explicit
Scenario ID: AC-MCP-LEGACY
- **WHEN** a client offers an unsupported revision or uses unqualified legacy initialization
- **THEN** return the applicable protocol failure and advertised support without treating authorization, malformed HTTP or downtime as a downgrade trigger; a qualified optional adapter uses the same decision and authorization contract

### Requirement: Isolated discovery caches and optional input collection
Discovery and catalog responses SHALL declare bounded freshness and private scope where applicable. Cache reuse SHALL preserve authority, permissions, project, protocol, capabilities, query and revision identity. Optional MRTR with elicitation SHALL require a qualified capability declaration and expiring, integrity-protected state bound to subject, revision and request. Input SHALL NOT grant policy mutation authority.

Rule: BR-MCP-CACHE-INPUT
Decision: approved

#### Scenario: Scoped cache partitions and changes invalidate stale results
Scenario ID: AC-MCP-CACHE
- **WHEN** two callers differ by project or authorization, or one caller's grant changes before a prior TTL elapses
- **THEN** no private catalog is reused across scopes, and relevant grant, policy, catalog and capability changes invalidate cached projections without waiting for TTL

#### Scenario: Supported form input is correlated without granting authority
Scenario ID: AC-MCP-MRTR
- **WHEN** a supported modern client accepts a non-sensitive missing-field prompt and resubmits its matching state
- **THEN** the request may continue with validated data; unsupported, cancelled, declined, expired or mismatched input yields an explicit disposition without activating policy

## ADDED Requirements

### Requirement: Authorization at the service boundary
KTR SHALL authenticate each request and enforce distinct runtime, observation and admin grants by principal, operation, domain, project, object and field. HTTP SHALL enforce valid Origin when present, constrained listener and Host, and header/body agreement; remote HTTP SHALL use TLS and protocol-aligned OAuth. Stdio SHALL use an explicit local principal. External credentials SHALL remain outside policy, with no token passthrough.

Rule: BR-ACCESS-AUTHORITY
Decision: approved

#### Scenario: Authorized runtime scope yields a scoped projection
Scenario ID: AC-SEC-SCOPED
- **WHEN** an authenticated runtime principal reads one allowed project's route
- **THEN** only that project's authorized decision projection is returned without administrative or secret fields

#### Scenario: Shared connection cannot widen access
Scenario ID: AC-SEC-DENY
- **WHEN** a second project, runtime writer or invalid OAuth audience requests respectively a foreign receipt, admin activation or protected operation
- **THEN** all are denied without leaking object existence across scopes; cached results, host session ID, address, hints, annotations or skill state do not grant access

#### Scenario: Malformed or untrusted HTTP envelope never reaches the service
Scenario ID: AC-SEC-INGRESS
- **WHEN** the request has a disallowed Origin, unexpected Host, invalid token, nonmatching protocol headers or exceeds its configured input or invocation limits
- **THEN** reject it before invoking any domain operation; invalid issuer, audience, expiry or scopes are authorization failures, an over-limit request is explicitly rejected, and a stdio principal never inherits admin by default

### Requirement: Private, bounded input and storage
KTR SHALL reject raw prompts, transcripts, tokens and unknown free-form inputs, allowlist classifier features, and scope and pseudonymize correlation. Evidence, logs, exports and backups SHALL apply explicit retention, size and redaction bounds. Outbound telemetry SHALL default off; classified data SHALL leave a trust domain only under a scoped egress grant naming the adapter and destination.

Rule: BR-ACCESS-PRIVACY
Decision: approved

#### Scenario: Authorized observation uses bounded evidence
Scenario ID: AC-SEC-MINIMIZE
- **WHEN** an authorized request and report carry permitted structured metadata and opaque correlation
- **THEN** persisted and exported views use only their allowlisted projections and no raw correlation, prompt or credential appears in log fields or metric labels

#### Scenario: Privacy violations and aged evidence fail explicitly
Scenario ID: AC-SEC-RETENTION
- **WHEN** a caller supplies a raw prompt or requests expired evidence, or there is no grant for classifier egress
- **THEN** reject the prompt without retaining it, expose authorized expired evidence as unavailable, and do not call the external adapter without its grant

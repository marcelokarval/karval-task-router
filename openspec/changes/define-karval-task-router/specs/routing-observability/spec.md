## ADDED Requirements

### Requirement: Correlated stage evidence and privacy-preserving receipts
KTR SHALL preserve classified, resolved, requested, accepted, observed and outcome stages with timestamps, provenance, event/occurrence IDs and scoped revision correlation. `report_dispatch` SHALL separate request/admission/observation and `report_outcome` SHALL separate completion, independent acceptance and rework. Optional OTel export SHALL be bounded, allowlisted, non-authoritative and nonblocking.

Rule: BR-OBS-STAGES
Decision: approved

#### Scenario: Late verified observation differs from requested binding
Scenario ID: AC-OBS-DIVERGENCE
- **WHEN** a verified binding observation arrives after host acceptance and differs from the requested variant
- **THEN** retain both and surface the mismatch; a callback or admission alone cannot fill the observed stage

#### Scenario: Duplicate and conflicting reports retain their meanings
Scenario ID: AC-OBS-DUPLICATE
- **WHEN** the same scoped event is redelivered, or an event ID is reused with a different body
- **THEN** deduplicate the former, reject the latter and preserve original evidence even if optional telemetry export fails; no missing, disputed or expired observation is converted into a known binding

### Requirement: Authority is verified for each evidence stage
KTR SHALL emit classification and decision evidence internally. Ingest SHALL verify per-stage authority and competent provenance in scope: the host for request, admission and completion/rework; a qualified runtime source for the observed binding; an authorized independent reviewer for acceptance. A report without that stage authority SHALL be rejected before it can fill a stage or contribute to the coverage numerator.

Rule: BR-OBS-STAGE-AUTHORITY
Decision: approved

#### Scenario: Each authorized source fills only its own stage
Scenario ID: AC-OBS-AUTHORIZED-STAGES
- **WHEN** KTR records a classification/decision and an authorized host reports request, admission and completion for the same scoped occurrence
- **THEN** store the respective stages; only an authorized competent runtime observation fills `observed` and only an authorized independent review fills acceptance, with distinct provenance

#### Scenario: An authenticated caller cannot assert another stage
Scenario ID: AC-OBS-WRONG-STAGE
- **WHEN** an authenticated host with only request/admission/completion grants claims an observed binding, review acceptance or an internal KTR event, or a reporter lacks competent provenance for its grant
- **THEN** reject the report before stage or match updates; the claim gives no numerator credit and cannot change the independent denominator or disturb earlier authorized evidence

### Requirement: Independent coverage denominator
Use a bounded window and versioned host path inventory independent of KTR intake. Coverage SHALL count each eligible occurrence once, only with authorized dispatch evidence linking it unambiguously to a persisted KTR decision for the same assignment, project and authenticated scope. Neither observation nor binding equality is required. Report counts, freshness, gaps and exclusions. An unknown denominator bars positive compliance or enforcement claims.

Rule: BR-OBS-DENOMINATOR
Decision: approved

#### Scenario: A path bypassing KTR remains visible
Scenario ID: AC-OBS-COVERAGE
- **WHEN** the independent inventory records ten eligible occurrences, eight have verified links from authorized dispatch evidence to their scoped KTR decisions, the ninth has authentic request and admission evidence but no KTR decision, and the tenth has no evidence beyond its inventory entry
- **THEN** report exactly 8/10 coverage, never 9/10; both remaining occurrences are unmatched. Request or admission alone, an unproven or ambiguous decision reference, or a decision from another assignment, project or scope gives no credit and leaves the denominator intact
- **AND** report observed binding compliance separately as exact matches to the linked recommendations over linked occurrences with verified comparable observations. If six of the eight are comparable and five match, report 5/6 observed binding compliance; the mismatch and the two without comparable observations still count toward coverage

#### Scenario: Missing counter and complete zero window are distinct
Scenario ID: AC-OBS-UNKNOWN
- **WHEN** an inventory is incomplete or capture failed, or a complete capture proves no eligible occurrences
- **THEN** the first case is unknown or partial and cannot qualify enforcement; the second reports measured zero volume with a non-applicable rate

## ADDED Requirements

### Requirement: Analytics with units, provenance and sample boundaries
`routing_summary`, `routing_distribution`, `routing_compliance`, `routing_anomalies` and `routing_quality` SHALL use authorized, bounded comparable cohorts, allowed fields and visible denominators. They SHALL distinguish actual/estimated cost by unit, currency and rate version, and separate completion, acceptance, rework and cost through acceptance without inventing missing values or counterfactual quality.

Rule: BR-INTEL-MEASURE
Decision: approved

#### Scenario: Accepted task with two attempts retains both costs
Scenario ID: AC-INTEL-COST
- **WHEN** one assignment takes two correlated observed attempts before independent acceptance and one cost is estimated
- **THEN** show attempt count and rework, display actual and estimated subtotals in separate provenance buckets, and label incomplete total coverage

#### Scenario: Incomparable samples and missing review stay visible
Scenario ID: AC-INTEL-QUALITY
- **WHEN** samples differ in currency without an approved conversion or no review acceptance was observed
- **THEN** do not merge their monetary figures or infer an acceptance rate from completion; report the missingness and comparable denominator

### Requirement: Replay policy separately from classifying a corpus
`compare_policies` and `replay_decisions` SHALL evaluate the same scoped frozen inputs and constraints under selected policies without JEV, dispatch, live writes or invented evidence. Separate classifier evaluation SHALL pin adapter/version, use synthetic or permissioned labels, measure confidence calibration and disagreement, and never change policy or claim actual quality for hypothetical bindings.

Rule: BR-INTEL-REPLAY
Decision: approved

#### Scenario: Replay on identical frozen inputs is reproducible
Scenario ID: AC-INTEL-REPLAY
- **WHEN** two revisions are replayed against the same scoped historical snapshot set
- **THEN** return differences in eligibility, route/disposition and separately labeled estimates using the same normalized features, categories, constraints and catalog snapshots, with no provider or classifier calls and no live writes

#### Scenario: Expired history and separate corpus evaluation
Scenario ID: AC-INTEL-CORPUS
- **WHEN** replay depends on expired features or a classifier evaluation lacks corpus permission or labels
- **THEN** report exclusions and denominators, never reconstruct a prompt or evaluate an unauthorized corpus, and do not infer causation or counterfactual quality

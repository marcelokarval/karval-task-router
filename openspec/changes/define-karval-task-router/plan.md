# Karval Task Router Implementation Plan

Bridge task contract: 1
Bridge rule contract: 1

**Goal:** Deliver an independently verifiable, host-neutral routing and policy service through a stable 1.0 contract.

**Architecture:** A pure resolver consumes frozen inputs. A single SQLite authority holds scoped policy and evidence, and versioned adapters expose the contract while the host owns native dispatch.

**Tech stack:** strict TypeScript, supported Node.js LTS, npm, SQLite, TOML, official MCP TypeScript SDK v2 and JSON Schema 2020-12.

**Skill mapping and observed invocation:** The native `writing-plans` skill was loaded for this artifact. The native `brainstorming` skill was loaded for [the approved design capture](brainstorm.md).

**Spec:** [proposal](proposal.md), [design](design.md), [capability deltas](proposal.md#new-capabilities), [public contract](../../../docs/contracts.md), [test strategy](../../../docs/testing.md), [canonical checklist](tasks.md).

## Global constraints

- This is a plan. No implementation, observed RED/GREEN or independent review result is asserted. The current repository has no implementation base commit. Future apply requires separate authorization, a valid base and bridge preflight.
- Future owners reserve exactly their declared writes and named resources. Create isolated test databases, unique loopback endpoints and fake principals; never use an operator's actual store, provider, package namespace, tokens or host sessions. Shared paths require serialized owners; reserve before work and release after author writes stop. Coordination owns the checklist and candidate evidence.
- Test commands below are proposed: task 1.1 establishes `npm test -- <test-file>` with a TypeScript-aware test runner. Write the named scenarios first, run the same focused command for RED and GREEN, prove the expected failure rather than a missing dependency, then refactor and run affected integration controls. For every task, freeze relevant paths/bytes and give the reviewer the output, exact test command, observed result and scenario IDs. Keep review identity and results only after review.
- Any change to public schema, authority or proof boundaries outside a microcontract returns to planning. Existing baselines, source snapshots and test fixture inputs are read-only unless explicitly owned. No publication or live mutation is part of any task's proof.

## Review focus

- A different variant or assignment must not pass revalidation, even in the same project; unverified ceilings and nonmatching admission must yield no usable binding (1.2).
- A previously cached catalog must not survive a grant change as authority (2.1).
- A change can commit when its response is lost; replay must not create a second revision (4.1).
- A dropped callback is not proof a host did not dispatch (3.2, 5.1).
- Wrong-stage reports cannot increase coverage; partial coverage cannot promote a guard or become a successful zero-volume claim (5.1, 7.1).

## Task 1.1: Policy and storage foundation

- Depends on: none
- Needs: none
Rule scenario: BR-POLICY-AUTHORITY => AC-STORE-RESTART
Rule scenario: BR-POLICY-AUTHORITY => AC-STORE-MODES
Rule scenario: BR-POLICY-COMPILE => AC-STORE-NARROW
Rule scenario: BR-POLICY-COMPILE => AC-STORE-INVALID
Rule readiness: ready
- Outcome: Deliver `PolicyStore.readEffective(scope): EffectivePolicy`, `compilePolicy(draft, catalog): CompileResult` and transactional migration/bootstrapping, with policy snapshot revision, stable TOML round-trip and diagnostics. Establish strict compiler, runtime and the test entry point.
- Owner/resolver: Foundation maintainer owns store, toolchain qualification and storage portability.
- Inputs: Policy/storage delta; synthetic catalog, constrained project policy and test database; official Node, SDK and SQLite compatibility metadata.
- Produces: policy-store-v1
- Write paths: package.json, package-lock.json, tsconfig.json, src/policy/compiler.ts, src/policy/toml.ts, src/store/policy.ts, src/store/migrations/001-policy.sql, test/policy.test.ts
- Exclusions: src/mcp, src/hosts, server.json
- Shared resources: npm-metadata, sqlite-migrations
- Acceptance: Future RED/GREEN `npm test -- test/policy.test.ts`: assert durable reopen, bootstrap contention, disabled dual authority, strict profile narrowing, parser/semantic errors and non-changing active revision. Verify exports are canonical under parse/export/parse and omit private values.
- Stop: No supported Node LTS and SQLite pairing, missing exclusive store ownership, or ambiguous compiler outcomes.
- Resume: Record a supported pinned pairing and reviewed deterministic fixtures; rerun the focused cases on a fresh isolated store.

## Task 1.2: Route decisions and receipts

- Depends on: 1.1
- Needs: 1.1 => policy-store-v1
Rule scenario: BR-ROUTE-PRECEDENCE => AC-ROUTE-NEW
Rule scenario: BR-ROUTE-PRECEDENCE => AC-ROUTE-PRESERVE
Rule scenario: BR-ROUTE-PRECEDENCE => AC-ROUTE-CONTINUITY-MISSING
Rule scenario: BR-ROUTE-PRECEDENCE => AC-ROUTE-CONTINUITY-INVALID
Rule scenario: BR-ROUTE-PRECEDENCE => AC-ROUTE-CONFLICT
Rule scenario: BR-ROUTE-RESOLUTION => AC-ROUTE-THRESHOLD
Rule scenario: BR-ROUTE-RESOLUTION => AC-ROUTE-FALLBACK
Rule scenario: BR-ROUTE-RESOLUTION => AC-ROUTE-BLOCKERS
Rule scenario: BR-ROUTE-RESOLUTION => AC-ROUTE-REVALIDATE
Rule scenario: BR-ROUTE-RESOLUTION => AC-ROUTE-ASSIGNMENT-BINDING
Rule scenario: BR-ROUTE-BUDGET => AC-ROUTE-BUDGET-OVER
Rule scenario: BR-ROUTE-BUDGET => AC-ROUTE-BUDGET-ELIGIBLE
Rule scenario: BR-ROUTE-BUDGET => AC-ROUTE-BUDGET-FALLBACK
Rule scenario: BR-ROUTE-BUDGET => AC-ROUTE-BUDGET-UNKNOWN
Rule scenario: BR-ACCESS-PRIVACY => AC-SEC-MINIMIZE
Rule scenario: BR-ACCESS-PRIVACY => AC-SEC-RETENTION
Rule readiness: ready
- Outcome: Implement `classify(features): Classification`, `resolve(input, snapshot): Decision`, and application services for route, explanation and validation. Freeze JSON schemas, exact tuple semantics and scoped replayable receipt before MCP exposure.
- Owner/resolver: Routing maintainer owns resolver, privacy projection and classifier interface, using a deterministic fake in this task.
- Inputs: Routing/privacy deltas, decision schema contract, fake clock, allowed and denied egress spies.
- Produces: routing-core-v1
- Write paths: src/routing/classifier.ts, src/routing/resolve.ts, src/routing/service.ts, src/routing/decision-schema.ts, src/security/privacy.ts, src/store/migrations/002-decisions.sql, schemas/v1/decision.json, test/routing.test.ts
- Exclusions: src/adapters/jev.ts, src/mcp, src/hosts
- Shared resources: sqlite-migrations
- Acceptance: Future RED/GREEN `npm test -- test/routing.test.ts`: exercise known over-ceiling candidate and contingency, eligible higher-cost binding at the ceiling within the winning priority, and unprovable ceiling without a binding. Assert preserve only for matched admission; absent is `needs_input`, unverifiable or different assignment (including the same project and scope) is `blocked`, with zero classifier and contingency use. Validate a fresh matching host target; reject a missing/different assignment or changed variant/revision. Retain the threshold, pin conflict, receipt failure, replay, privacy and schema controls.
- Stop: Resolver emits an unapproved binding, stores disallowed data, or the same fixture has nondeterministic selection.
- Resume: Restore a deterministic snapshot/projection contract and prove the negative controls first.

## Task 2.1: Shared MCP and access isolation

- Depends on: 1.2
- Needs: 1.2 => routing-core-v1
Rule scenario: BR-MCP-VERSION => AC-MCP-DISCOVER
Rule scenario: BR-MCP-VERSION => AC-MCP-LEGACY
Rule scenario: BR-MCP-CACHE-INPUT => AC-MCP-CACHE
Rule scenario: BR-MCP-CACHE-INPUT => AC-MCP-MRTR
Rule scenario: BR-ACCESS-AUTHORITY => AC-SEC-SCOPED
Rule scenario: BR-ACCESS-AUTHORITY => AC-SEC-DENY
Rule scenario: BR-ACCESS-AUTHORITY => AC-SEC-INGRESS
Rule readiness: ready
- Outcome: Expose the route and scoped discovery services through a separately versioned SDK adapter, with a shared modern transport and qualified alternatives kept off unless configured.
- Owner/resolver: Transport maintainer owns SDK/auth surface and protocol qualification; independent security reviewer checks the scope boundary.
- Inputs: Modern MCP wire and OAuth docs, host capability stub, synthetic scope grants, short-lived signing/test keys.
- Produces: mcp-service-v1
- Write paths: package.json, package-lock.json, src/mcp/server.ts, src/mcp/legacy.ts, src/mcp/stdio.ts, src/mcp/cache.ts, src/mcp/input.ts, src/security/auth.ts, test/mcp.test.ts
- Exclusions: src/hosts, skills, server.json
- Shared resources: npm-metadata
- Acceptance: Future RED/GREEN `npm test -- test/mcp.test.ts`: test modern discovery and schema validation, header mismatches/Origin and auth, cross-project and expired-cache denial, unsupported revision errors, no legacy or stdio fallback when disabled, MRTR integrity and unsupported/declined input. A selected optional adapter must pass parity separately. Bind fake HTTP servers to assigned ephemeral loopback endpoints.
- Stop: Pinned SDK cannot express the protocol or capability gates, or the chosen transport cannot preserve authorization and structured result parity.
- Resume: Qualify SDK API and disabled behavior with isolated client/server fixtures; escalate if a different protocol or SDK major would be required.

## Task 3.1: Skills manifest and delivery

- Depends on: 2.1
- Needs: 2.1 => mcp-service-v1
Rule scenario: BR-SKILL-INTEGRITY => AC-SKILL-MANIFEST
Rule scenario: BR-SKILL-INTEGRITY => AC-SKILL-DENY
Rule readiness: ready
- Outcome: Serve static routing, policy management, observability and calibration workflows, deriving served byte manifests from one source. Use version-gated feature registration so disabled or unnegotiated capabilities stay absent.
- Owner/resolver: Skills maintainer owns manifest generation and resource lookup.
- Inputs: SEP-2640, Agent Skills shape, example compatible and tools-only clients, UTF-8 newline fixtures.
- Produces: skills-manifest-v1
- Write paths: src/mcp/server.ts, src/mcp/skills.ts, skills/routing/SKILL.md, skills/policy-management/SKILL.md, skills/observability/SKILL.md, skills/calibration/SKILL.md, test/skills.test.ts
- Exclusions: src/hosts, src/routing/resolve.ts
- Shared resources: none
- Acceptance: Future RED/GREEN `npm test -- test/skills.test.ts`: compare list/get metadata and raw bytes, deny unknown URI and changed content in verifier fixture, prove zero calls during lookup and ordinary routing with extension disabled.
- Stop: The manifest cannot bind all packaged files to one origin or verified guidance changes permissions.
- Resume: Constrain addressability to immutable package resources and run both activation and non-activation fixtures.

## Task 3.2: Native host integration and client compatibility matrix

- Depends on: 2.1
- Needs: 2.1 => mcp-service-v1
Rule scenario: BR-HOST-OWNERSHIP => AC-HOST-NATIVE
Rule scenario: BR-HOST-OWNERSHIP => AC-HOST-UNKNOWN
Rule scenario: BR-HOST-OWNERSHIP => AC-HOST-POOL
Rule readiness: blocked
- Outcome: Deliver version-bound host capability receipts and a client/version/feature matrix, with qualified native conductor paths. Separate requested, admitted and returned evidence; carry only the validated assignment and binding to the host-owned effect.
- Owner/resolver: Host integration maintainer obtains approved client build fixtures and owns the matrix.
- Inputs: Public upstream docs, approved OpenCode/OpenChamber builds and disposable hosts, synthetic callbacks and capability probes, deterministic classifier fixture with no JEV dependency.
- Produces: host-contract-v1
- Write paths: src/hosts/client-capabilities.ts, test/host.test.ts, docs/integrations.md, docs/examples.md
- Exclusions: src/routing/resolve.ts, src/adapters/jev.ts, src/mcp/server.ts, server.json
- Shared resources: host-qualification
- Acceptance: Future RED/GREEN `npm test -- test/host.test.ts`: with a deterministic fake classifier, show pool isolation, Code Mode/direct parity, and native ownWork with a correlated callback where exposed. Verify actual native assignment/binding match; a different assignment even within the same project cannot use the result. Retain unsupported capability and uncertain-admission controls. Record observed client versions, feature/transport rows and unavailable cases; the matrix proves host support only.
- Stop: Approved client build or disposable host fixture is unavailable, or exact binding, scope or capabilities cannot be evidenced at the native boundary.
- Resume: Obtain the target host fixtures and corresponding client capability receipts. Keep unsupported surfaces unqualified.

## Task 3.3: Concrete JEV classifier adapter qualification

- Depends on: 1.2
- Needs: 1.2 => routing-core-v1
Rule scenario: BR-ROUTE-PRECEDENCE => AC-ROUTE-JEV-ADAPTER
Rule readiness: blocked
- Outcome: Deliver the category-only JEV adapter with versioned contract and bounded feature/provenance proof, independently of host client builds.
- Owner/resolver: Classifier adapter maintainer obtains the shareable versioned provider contract and applicable data grant.
- Inputs: JEV input/output contract, approved feature allowlist and egress scope, isolated provider-contract test double with permitted synthetic fixtures.
- Produces: jev-adapter-proof-v1
- Write paths: src/adapters/jev.ts, test/jev.test.ts
- Exclusions: src/routing/resolve.ts, src/hosts, docs/integrations.md, docs/examples.md, server.json
- Shared resources: jev-contract-fixtures
- Acceptance: Future RED/GREEN `npm test -- test/jev.test.ts`: show that only allowed features leave the core, accept supported category and optional valid confidence/provenance, reject model selection and malformed responses, handle timeout and deny egress without a grant. Record the qualified provider contract and exact fixture scope; no host claim follows.
- Stop: Provider contract, data grant or approved fixture is unavailable, or the response/egress boundary cannot preserve classifier-only behavior.
- Resume: Obtain versioned contract evidence and explicitly permitted synthetic fixtures, then re-run the contract and negative cases without relying on host qualification.

## Task 4.1: Independently approved revision changes

- Depends on: 2.1
- Needs: 2.1 => mcp-service-v1
Rule scenario: BR-MGMT-DRAFT => AC-MGMT-PREVIEW
Rule scenario: BR-MGMT-DRAFT => AC-MGMT-REJECT
Rule scenario: BR-MGMT-COMMIT => AC-MGMT-COMMIT
Rule scenario: BR-MGMT-COMMIT => AC-MGMT-RACE
Rule scenario: BR-MGMT-COMMIT => AC-MGMT-ROLLBACK
Rule readiness: ready
- Outcome: Implement typed proposal, import, validation, simulation, listing, export, activation and rollback methods with immutable readback and a compare-and-change revision transaction.
- Owner/resolver: Policy administration maintainer owns operation and approval binding; approver is a separate identity outside the chat/tool principal.
- Inputs: Fake grant issuer, two authorized proposers, distinct approver, prior revision fixtures, deterministic canonical hashing rules.
- Produces: policy-admin-v1
- Write paths: src/policy/admin.ts, src/policy/approval.ts, src/mcp/policy-tools.ts, src/mcp/server.ts, src/store/migrations/003-policy-admin.sql, schemas/v1/policy-change.json, test/policy-admin.test.ts
- Exclusions: src/hosts, server.json
- Shared resources: sqlite-migrations
- Acceptance: Future RED/GREEN `npm test -- test/policy-admin.test.ts`: race different approved drafts, drop a successful reply, replay exact key, reuse key with altered bytes, deny proposer self-approval, expire approval, validate TOML import and rollback preserving history. Verify no active write on failed operation or simulation.
- Stop: Approval source is not independent or fault injection leaves the revision/pointer/receipt inconsistent.
- Resume: Demonstrate subject, digest and revision matching with transaction-level negative and reconnect proofs.

## Task 5.1: Evidence and coverage

- Depends on: 2.1
- Needs: 2.1 => mcp-service-v1
Rule scenario: BR-OBS-STAGES => AC-OBS-DIVERGENCE
Rule scenario: BR-OBS-STAGES => AC-OBS-DUPLICATE
Rule scenario: BR-OBS-STAGE-AUTHORITY => AC-OBS-AUTHORIZED-STAGES
Rule scenario: BR-OBS-STAGE-AUTHORITY => AC-OBS-WRONG-STAGE
Rule scenario: BR-OBS-DENOMINATOR => AC-OBS-COVERAGE
Rule scenario: BR-OBS-DENOMINATOR => AC-OBS-UNKNOWN
Rule readiness: ready
- Outcome: Expose `report_dispatch`/`report_outcome` and a scoped evidence projection accepting independent host inventory/capture, with default-local observation and optional OTel interface.
- Owner/resolver: Observation maintainer owns event provenance and coverage; the host integration owner qualifies actual contributors later.
- Inputs: Synthetic stage grants and provenance for KTR, host, runtime observer and independent reviewer; independent inventory/capture fixture; project export and retention criteria.
- Produces: evidence-coverage-v1
- Write paths: src/mcp/report-tools.ts, src/mcp/server.ts, src/evidence/events.ts, src/evidence/coverage.ts, src/evidence/telemetry.ts, src/store/migrations/004-evidence.sql, schemas/v1/evidence.json, test/evidence.test.ts
- Exclusions: src/hosts, src/routing/resolve.ts
- Shared resources: sqlite-migrations
- Acceptance: Future RED/GREEN `npm test -- test/evidence.test.ts`: demonstrate distinct internal classification/decision, host request/admission/completion, runtime observation and independent acceptance. Reject an authenticated host claiming an internal event, provider observation or acceptance, and a reporter lacking competent provenance. Check no stage write or numerator increase even with a matching occurrence ID, and no change to the independent denominator. For `AC-OBS-COVERAGE`, use ten independent eligible occurrences: eight with authorized dispatch evidence uniquely linked to persisted KTR decisions for the same occurrence's assignment, project and authenticated scope, a ninth with authentic request/admission but no KTR decision, and a tenth with no additional evidence. Assert exactly 8/10, never 9/10, and no extra credit for duplicate reports, a bare or unverifiable reference, ambiguous links, or a decision from a different assignment (even in the same project and scope), project or scope. Of the eight linked occurrences, verify that five of six comparable observations match, yielding 5/6 observed binding compliance; the mismatch and the two without comparable observations stay covered. Retain out-of-order, replay/conflict, zero versus missing, timeout, exporter and privacy controls.
- Stop: Numerator and denominator use the same KTR event stream or privacy boundaries cannot be demonstrated.
- Resume: Reconcile the independently injected eligible-occurrence stream and prove failure/retention states.

## Task 6.1: Analytics, replay and calibration

- Depends on: 4.1, 5.1
- Needs: 4.1 => policy-admin-v1
- Needs: 5.1 => evidence-coverage-v1
Rule scenario: BR-INTEL-MEASURE => AC-INTEL-COST
Rule scenario: BR-INTEL-MEASURE => AC-INTEL-QUALITY
Rule scenario: BR-INTEL-REPLAY => AC-INTEL-REPLAY
Rule scenario: BR-INTEL-REPLAY => AC-INTEL-CORPUS
Rule readiness: ready
- Outcome: Return denominator-aware analytics and reproducible comparison/replay over identical frozen inputs; add an explicitly separate labeled corpus evaluator with classifier and snapshot provenance.
- Owner/resolver: Analytics maintainer owns cohort selection, metric definition and fixture permissions.
- Inputs: Synthetic policy revisions, mock classifier, corpus labels and versioned rate snapshots.
- Produces: analytics-replay-v1
- Write paths: src/analytics/metrics.ts, src/analytics/replay.ts, src/analytics/calibration.ts, src/mcp/analytics-tools.ts, src/mcp/server.ts, test/analytics.test.ts
- Exclusions: src/policy/admin.ts, src/adapters/jev.ts
- Shared resources: none
- Acceptance: Future RED/GREEN `npm test -- test/analytics.test.ts`: verify missing rates/labels, currency separation, accepted-after-rework cost, replay with zero provider/classifier calls and separate qualification of permitted classifier inputs.
- Stop: Data rights are missing, a metric ranks incomparable cohorts or policy replay triggers a live call.
- Resume: Establish a permitted bounded cohort, frozen inputs and verifiable cost units or report unavailable.

## Task 7.1: Scoped enforcement qualification

- Depends on: 3.2, 5.1
- Needs: 3.2 => host-contract-v1
- Needs: 5.1 => evidence-coverage-v1
Rule scenario: BR-ENFORCE-PROMOTION => AC-ENF-BLOCK
Rule scenario: BR-ENFORCE-PROMOTION => AC-ENF-WARN
Rule scenario: BR-ENFORCE-PROMOTION => AC-ENF-GAP
Rule readiness: ready
- Outcome: Put an opt-in guard at a covered host's final dispatch boundary and test off, audit, warn and enforce. Establish evidence needed to authorize a specific scope and downgrade it.
- Owner/resolver: Host guard maintainer implements; deployment operator owns actual path inventory, mode approval and rollback.
- Inputs: Qualified host paths from 3.2, grant and coverage fixtures, fake native-action spy, stale capability and outage scenarios. A deterministic classifier suffices for host enforcement proof. Real fleet promotion requires separate authority and fresh independent path evidence.
- Produces: guard-proof-v1
- Write paths: src/hosts/dispatch-guard.ts, test/enforcement.test.ts, docs/operations.md
- Exclusions: src/mcp/server.ts, config/production.toml
- Shared resources: host-qualification
- Acceptance: Future RED/GREEN `npm test -- test/enforcement.test.ts`: prove no effect for a different native target assignment, even at the same project and binding, or at a disallowed, stale or unavailable guard; distinguish warning, bounded audit and off; reject promotion on incomplete independent coverage; fail closed on expiry after promotion. Test alternate entry points and explicit downgrade with intact history.
- Stop: Host cannot enforce at the actual effect boundary, path scope is incomplete, or freshness can be bypassed by a second entry point.
- Resume: Prove full declared path coverage and fail-closed cases in the approved host fixture; restrict the claim to that scope.

## Task 8.1: CLI user experience and service parity

- Depends on: 6.1
- Needs: 6.1 => analytics-replay-v1
Rule scenario: BR-PUBLIC-CLI => AC-PUBLIC-PARITY
Rule scenario: BR-PUBLIC-CLI => AC-PUBLIC-CLI-SAFE
Rule readiness: ready
- Outcome: Deliver the documented CLI command groups, stable machine output and exit dispositions through the same service contract, with explicit offline diagnostics and no dispatch command.
- Owner/resolver: CLI maintainer owns parser, help, JSON and process lifecycle.
- Inputs: CLI contract, mock service and fresh/collision local directory fixtures.
- Produces: cli-parity-v1
- Write paths: package.json, package-lock.json, src/cli/main.ts, src/cli/commands.ts, src/cli/service-client.ts, test/cli.test.ts
- Exclusions: src/routing/resolve.ts, src/store/policy.ts, server.json
- Shared resources: npm-metadata
- Acceptance: Future RED/GREEN `npm test -- test/cli.test.ts`: compare CLI JSON with MCP under the same decision fixture, verify offline doctor makes zero network/write calls, require explicit configuration and init refusal on collision, check errors and denied credentials do not leak.
- Stop: CLI needs an alternate policy write path or its default diagnostics have side effects.
- Resume: Route mutations through the existing authorized service and re-prove offline and JSON parity controls.

## Task 8.2: Distribution and conformance readiness

- Depends on: 3.1, 3.2, 8.1
- Needs: 3.1 => skills-manifest-v1
- Needs: 3.2 => host-contract-v1
- Needs: 8.1 => cli-parity-v1
Rule scenario: BR-PUBLIC-COMPAT => AC-PUBLIC-CLAIMS
Rule readiness: ready
- Outcome: Qualify candidate packaging, documentation, Inspector/conformance and official Registry metadata with sanitized fixtures, without sending a release.
- Owner/resolver: Release maintainer verifies namespace ownership and publication grants for any later publish operation.
- Inputs: Authoritative Registry schema/version and Inspector release, local candidate tarball, verified license and the client/version/feature matrix from 3.2.
- Produces: distribution-proof-v1
- Write paths: server.json, test/distribution.test.ts, SECURITY.md, CONTRIBUTING.md
- Exclusions: .github/workflows, src/routing, src/store
- Shared resources: none
- Acceptance: Future RED/GREEN `npm test -- test/distribution.test.ts`: reject unverified package metadata, protocol or claimed client capabilities. Validate the local package manifest and check metadata offline against the pinned schema. Run qualified Inspector/conformance against disposable local MCP and report cases explicitly.
- Stop: The client matrix is absent, ownership or compatible tooling cannot be proven, or testing requires an unapproved live endpoint or publish. Successful Inspector or metadata checks do not satisfy the host matrix prerequisite.
- Resume: Consume the scoped matrix from 3.2 and use authenticated owner evidence separately from offline validation; leave unavailable features and distribution channels absent or explicitly unqualified.

## Task 9.1: Stable compatibility and upgrade proof

- Depends on: 3.3, 7.1, 8.2
- Needs: 3.3 => jev-adapter-proof-v1
- Needs: 7.1 => guard-proof-v1
- Needs: 8.2 => distribution-proof-v1
Rule scenario: BR-PUBLIC-COMPAT => AC-PUBLIC-UPGRADE
Rule readiness: ready
- Outcome: Prove frozen 1.0 interfaces and qualified upgrade paths with documented client/version results, restore proof and explicit compatibility commitments.
- Owner/resolver: Compatibility maintainer owns release acceptance evidence, with independent reviewer and separately authorized publication owner.
- Inputs: Previous supported candidate artifacts and fixtures (when available), validated current artifacts, qualified host and JEV evidence, and upgrade/rollback scenarios. Neither host/Inspector evidence nor classifier proof can stand in for the other.
- Produces: stable-contract-v1
- Write paths: docs/compatibility.md, CHANGELOG.md, test/compatibility.test.ts
- Exclusions: server.json, src/security, src/store/migrations
- Shared resources: host-qualification
- Acceptance: Future RED/GREEN `npm test -- test/compatibility.test.ts`: compare supported previous wire/CLI inputs, TOML exports, skill digests and database upgrade/restore; fail breaking or falsely claimed cases. Run the integrated suite and independent compatibility/security review on the frozen bytes before making any stable claim.
- Stop: Unsupported regressions, unreconciled evidence or exposure without vetted disclosure and ownership.
- Resume: Requalify the candidate after migration or narrow the supported surface through reviewed documentation and a compatibility decision; never relabel a failure as passing.

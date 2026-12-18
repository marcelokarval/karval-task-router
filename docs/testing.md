# Test and evidence strategy

No product test suite exists yet. The [OpenSpec scenarios](../openspec/changes/define-karval-task-router/proposal.md#new-capabilities) describe expected behavior, and [plan microcontracts](../openspec/changes/define-karval-task-router/plan.md) bind each scenario to a future owner and proof. Keep tests isolated from public or production services.

| Lane | Establish | Failure controls |
| --- | --- | --- |
| Pure routing and policy | Frozen snapshots produce repeatable bindings, reasons and effective scope | Hard ceiling for a sole candidate and contingency, unverified bounds, soft preference inside winning priority, missing/unverifiable admission, cross-assignment reuse in the same project, pin conflicts and stale snapshots |
| SQLite and approval | Durable open/reopen, expected revision, idempotency and history | Dual mode, competing proposals, crash before commit and response loss after commit, approval substitution, stale rollback |
| Wire and access | Schema validity, supported versions, scoped read/write parity and feature negotiation | Invalid tokens/audience, missing headers, Origin rejection, cross-scope cache, forged status metadata, unadvertised forms |
| Skills and hosts | Declared bytes match, qualified client results and native admission are distinguishable; host tests can run with a deterministic classifier fixture | Altered manifest, disabled feature, no activation on read, wrong native assignment, unsupported variant, missing or late native return |
| Evidence and replay | Independent denominator, [stage-authorized evidence](contracts.md#stage-authority), cost provenance and frozen comparisons | Wrong-stage authenticated caller changes neither stage nor numerator, missing inventory, duplicate events, unknown/expired history, currency mismatch, no JEV in policy replay, no live writes |
| Enforcement | Gate blocks before the actual host effect in authorized scope | Missing grants/freshness, unmeasured entry point, service outage, partial coverage and reversible explicit downgrade |
| CLI, distribution and upgrades | Machine output parity, offline diagnostics, compatibility contracts | Init collision, unavailable feature, unverified metadata, breaking upgrade and failed restore |

Use fake keys, fixture repositories, synthetic task descriptors and injected network barriers. Add concurrency tests with multiple SQLite connections and fault boundaries. Qualify the modern HTTP adapter with real loopback request/response evidence; an Inspector call or Registry check cannot qualify a host-specific UI, callback, authentication or optional extension. For each named client, task 3.2 preserves the actual version and wire/host receipt and reports unsupported cases explicitly. Task 3.3 verifies the concrete JEV adapter separately. Neither one can supply the other's evidence.

Do not infer observed quality from an alternate policy recommendation. Keep classifier calibration inputs separate from policy replay, measure sample coverage and mark estimates as estimates. Review must be independent of authorship and bound to the exact candidate bytes.

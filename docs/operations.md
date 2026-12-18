# Proposed operations guide

This is an operator workflow for the future service. It does not establish a deployment, commands, supported platforms or incident response times.

## Verify authority before use

Identify the logical instance, authenticated principal, policy mode, active revision and isolated store. Check scoped discovery, protocol and supported features from two test identities. Compare an authorized route with a denied or cross-project case. For optional legacy/stdio and extensions, test enabled, disabled and unqualified modes separately. A cached catalog or healthy transport does not prove a working classifier or valid binding.

## Change policy and recover

1. Obtain the effective policy and expected revision; prepare a scoped draft. Validate it and simulate on stable synthetic or permitted fixtures. Review the reasons and safety differences, not just the count of selections.
2. Have the independent approval principal approve the exact draft digest, operation, scope and revision. Apply once with an idempotency key. Compare the returned revision, audit receipt and active readback.
3. If the response is uncertain, reconcile the original key and revision; do not create a new key for the same action. A stale revision requires a newly validated draft and approval. Avoid interpreting a failed read as proof that nothing was committed.
4. For policy rollback, select the prior content and request a new approval against the current revision. Verify the resulting successor and retain history. For a database incident, isolate the writer, protect current evidence, and verify an independently authorized restore in an isolated store first. A TOML export is not a database backup.

## Diagnose routing and evidence

For a `blocked` route, read the constraint or admission reason; don't substitute a provider or reinterpret a continuation as new work. For `unavailable`, distinguish an unverified hard ceiling, stale inventory, classifier failure and store failure. An approved contingency must match its trigger and pass the same [budget and eligibility checks](contracts.md#budget-eligibility). For native dispatch uncertainty, reconcile the receipt for the actual assignment in the host; KTR cannot infer that it never started. Read request, admission, completion, observed binding and independent review acceptance separately. An authenticated but [wrong-stage claim](contracts.md#stage-authority) changes neither stored evidence nor coverage credit. Compare costs only for matching windows, currency and provenance; keep billed amounts and estimates distinct.

## Promote or reduce enforcement

Specify eligible entry points and the effect boundary with the host owner. Collect an independent inventory and evidence feed; verify coverage including alternative qualified entry points and overrides. Begin with `off`, compare `audit`, observe `warn`, and use `enforce` only for authorized paths with fresh proof. Check outage, stale decision, unknown variant, other-workspace access and callback loss in a disposable environment. In enforce mode an unavailable or invalid binding blocks the covered effect; an operator-authorized decrease is logged as a scope/mode change and leaves native auth and past receipts intact. Missing coverage is a fault and a reason to reconsider, not permission to switch off enforcement automatically.

## Keep evidence minimal

Retention covers decisions, events, idempotency receipts, exports and backup copies. Keep a tested expiry boundary and a permissioned deletion/restore process. When history is out of retention, show unavailable/partial evidence. Enable OTel only after verifying the sink and projection; optional exporter outages must not change decisions or authoritative audit. See the [security policy](../SECURITY.md) for private issue handling.

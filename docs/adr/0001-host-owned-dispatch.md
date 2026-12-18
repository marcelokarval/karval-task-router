# ADR 0001: Shared decisions, host-owned dispatch

**Status:** Accepted design direction; implementation unverified.

**Context:** Agents must choose model and variant consistently without transferring launch authority to their decision service.

**Decision:** Use a shared deterministic resolver. The JEV adapter supplies a category from minimized features; host-native conductors dispatch and reconcile. Pin, continuation and role constraints are resolved before eligible classification. See [design D1](../../openspec/changes/define-karval-task-router/design.md#d1-pure-resolver-and-narrow-classifier-seam).

**Alternatives:** Per-host rules avoid an RPC but drift and make cross-host auditing difficult. A gateway that chooses and dispatches can observe more provider traffic, but monopolizes provider or session ownership. A single classifier that chooses everything lacks a deterministic policy and grant boundary.

**Consequences:** Hosts need a validation point and a separate native receipt. KTR can explain an intended route, but cannot prove the host launched it. The contract deliberately tolerates explicit unknowns; substituting a dispatcher would require a new authority design.

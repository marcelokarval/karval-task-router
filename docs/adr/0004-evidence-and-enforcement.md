# ADR 0004: Independent evidence before enforcement

**Status:** Accepted design direction; implementation unverified.

**Context:** Comparing recommended and effective bindings is useful only if skipped and unobserved calls stay in view. A bad enforcement assumption can stop authorized work or miss a bypass.

**Decision:** Separate recommendation, admission, observation and acceptance. Measure coverage against the host's independent eligible-occurrence inventory. Promote only qualified host paths, with audit/warn preceding enforce and explicit scoped authorization. See the [enforcement delta](../../openspec/changes/define-karval-task-router/specs/dispatch-enforcement/spec.md).

**Alternatives:** A universal enforced gateway would simplify the coverage claim but take over host dispatch. Enforcing from KTR-received reports alone hides concurrent or uninstrumented paths. Observe-only avoids interruption but cannot prevent a confirmed mismatch.

**Consequences:** An operator can view incomplete evidence without attributing zero cost or 100% compliance. Authority remains scope-by-scope. An enforce outage has explicit service impact rather than silent downgrade. Exported metrics are optional and are not the ledger.

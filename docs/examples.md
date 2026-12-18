# Illustrative exchanges

These are synthetic document examples, not executable configuration or captured responses. `fixture-extract` is a fictional category, not a published JEV category. `example/compact#standard` is a fictional binding. See [MCP contracts](contracts.md) for the fields and dispositions.

## Route a read-only task

An operator asks a host agent to summarize headings from a public guide. The host keeps the prompt and URL; its future `route_task` arguments only describe the permitted work features.

```json
{
  "request_id": "request-52",
  "assignment_id": "task-52",
  "project_id": "sample-project",
  "profile": "economy",
  "mode": "new",
  "features": {
    "work_kind": "extract_text",
    "access": "read_only",
    "data_class": "public"
  }
}
```

Under the sample policy the future tool could return this `structuredContent`:

```json
{
  "contract_version": "1.0",
  "decision_id": "decision-52",
  "request_id": "request-52",
  "assignment_id": "task-52",
  "project_id": "sample-project",
  "policy_revision": "rev-17",
  "catalog_revision": "catalog-4",
  "capability_revision": "capability-2",
  "created_at": "2030-01-01T12:00:00Z",
  "expires_at": "2030-01-01T12:01:00Z",
  "status": "resolved",
  "reason_codes": ["POLICY_MATCH"],
  "classification": {
    "category": "fixture-extract",
    "confidence": 0.9,
    "source": "fixture-classifier",
    "source_revision": "fixture-2"
  },
  "binding": {"provider": "example", "model": "compact", "variant": "standard"}
}
```

Before its native dispatch, the host calls `validate_binding` with its actual target `assignment_id`:

```json
{
  "decision_id": "decision-52",
  "assignment_id": "task-52",
  "binding": {"provider": "example", "model": "compact", "variant": "standard"}
}
```

A successful check applies to `task-52` under its project and scope, not `task-53`, even when both use the same tuple in `sample-project`. If `rev-18` becomes active before dispatch, validation rejects the old decision. The authorized host reports `requested` and `accepted` for the same occurrence and leaves `observed` unknown until a competent authorized runtime source supplies evidence. If a native return is missing, the host reconciles the original occurrence rather than dispatching again.

For a continuation of `task-52` use a new `request_id`, `mode: "continuation"` and the `admission_ref` for its verified prior admission. If the binding still qualifies under current constraints, KTR returns `preserve` without classification. Without the reference it returns `needs_input`; if the reference is unverifiable or belongs to `task-53` in the same project, it returns `blocked`. Neither case yields a binding, classification or a dispatch.

## Policy example

This fragment illustrates a versioned portable draft. Model IDs resolve via the synthetic catalog and the project may only narrow the base candidates. It is not a complete installable policy.

```toml
format_version = 1

[profiles.economy]
candidates = [{ provider = "example", model = "compact", variant = "standard" }]

[[rules]]
id = "fixture-extract-public"
profile = "economy"
category = "fixture-extract"
data_class = "public"
priority = 100
minimum_confidence = 0.70
```

When an operator says “prefer cheaper routes for public extraction,” their chat agent should produce a typed draft targeting the current revision and validate and simulate it. Suppose the digest and approval were for `rev-17`, but `rev-18` activates before the request. `apply_policy_change` must reject it as stale without changing the pointer; an approval for the old revision cannot be copied to the new one.

A soft preference for cheaper routes cannot admit a route that needs more than a hard token ceiling. For a 1,000-token ceiling, a cheaper candidate requiring 1,200 tokens is excluded; the winning rule can still select an otherwise eligible higher-cost candidate with a policy-approved bound of 1,000 tokens. If a timeout's only approved contingency needs 1,200 tokens, the decision is `blocked`, not `fallback`. If the bound cannot be established for the only applicable binding, the decision is `unavailable`. The last two results contain no binding.

## An evidence distinction

In a sample period the host's independent inventory records ten eligible occurrences. Authorized dispatch evidence links eight of them to persisted KTR decisions for their respective assignments, projects and authenticated scopes. The ninth has authentic request and admission evidence but no KTR decision, and the tenth has no evidence beyond its inventory entry. [Coverage](contracts.md#evidence) is exactly 8/10, never 9/10. Six of the eight have verified comparable observations and five match the recommended bindings, so observed binding compliance is 5/6. The mismatch and the two without comparable observations still count toward coverage. If an authenticated caller with only host-stage authority later claims an observation for the tenth occurrence, reject it: no observed stage is filled and coverage stays at 8/10. Host completion also cannot count as independent review acceptance. A replay that chooses a cheaper route for three historical requests may report estimated cost differences under a pinned rate; it cannot say those three outputs would have passed review.

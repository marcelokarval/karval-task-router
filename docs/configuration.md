# Proposed configuration

KTR is not yet deployable. The [contract](contracts.md) defines service semantics; this guide explains what an operator would set and what happens when values disagree.

## Policy authority and profiles

Select one authority for each trust domain. In SQLite mode, bootstrap a fresh store with validated TOML and an authorized initialization. Once an active revision exists, a file next to the database cannot modify it. Use a typed proposal/import, review the diff, simulate, approve independently and apply under an expected revision. Exported TOML contains portable policy only; a successful policy import says nothing about backup or restoration of receipts. In optional exclusive declarative mode use a validated versioned snapshot, disable mutation and make any authority change explicit. Never run both modes against one active store.

| Profile | Intended preference inside allowed choices |
| --- | --- |
| `minimal` | Small curated set and little policy customization |
| `balanced` | Acceptable fit, latency and cost across ordinary work |
| `economy` | Prefer lower estimated cost among fitting routes |
| `quality` | Prefer higher qualified capability inside the grant |
| `local-only` | Only approved local bindings and local classification; no remote classifier or candidate |

Profiles do not supply credentials or add entitlements. A project can remove a candidate, reduce a hard budget ceiling or narrow a data class. It cannot add access, reorder priorities to choose a previously forbidden route or add a fallback. Policy rules declare priority, category/role conditions, candidate order, confidence requirement and an explicitly named contingency trigger when appropriate. A hard ceiling excludes bindings that exceed it or cannot be shown to satisfy it, including contingencies and mandatory bindings. A soft preference orders only eligible bindings inside the winning priority. See [budget eligibility](contracts.md#budget-eligibility) for how the tool distinguishes a route known to exceed a ceiling from an unprovable budget check.

## Transport and secrets

- Define the trust domain, internal listener, authorized origins/hosts, identity source and per-operation scopes before starting a listener. Use an appropriate TLS boundary and OAuth for remote access; local loopback without a credential is not the shared-service default.
- Choose protocol/profile support deliberately. Stdio needs an explicit principal mapping and must target the same authority for shared use. Do not ship a default public listener or a protocol downgrade that bypasses auth.
- Set adapter destinations and allowed feature classes through an operator-owned service configuration. Provide secret references outside TOML and use separate credentials for authentication, classifier and telemetry. Disable external export by default.
- Bound request size, cache freshness, retry windows and retention by data type. Record units and retention, then prove behavior in the [test lanes](testing.md); the design does not assert deployment values.

See [examples](examples.md#policy-example) for a deliberately small policy fragment and [operations](operations.md) for state/readback handling.

# Karval Task Router — design decisions

Planning capture using the native `brainstorming` skill. The project owner approved the direction for the specification-only foundation. This is a new product: no KTR runtime, model inventory, provider contract, or client conformance has been demonstrated.

## What a successful interaction looks like

A conductor asks which model fits a new, authorized task. It receives a reasoned binding under a revision it can inspect. On continuation, the conductor can keep the admitted binding without reclassification. An operator can later compare what was recommended with what the host accepted and what it actually ran. A denied route, uncertain dispatch, or incomplete report stays visible as such.

## Approaches considered

- **Shared decision service (selected):** offers one policy and evidence boundary to multiple clients. An isolated classifier adapter recommends a category; the deterministic resolver chooses only from eligible bindings; the host still dispatches. It adds a service dependency and requires isolation and compatibility tests.
- **In-process rules in each host:** fewer network dependencies, but policy versions and evidence diverge as each host evolves. Local stdio can serve a compatibility role without making each project its own policy authority.
- **Model gateway or integrated dispatcher:** could observe some provider requests directly, but would take over session authority or tie policy to one gateway. Neither is required to recommend, validate, or explain a route.

## Material choices and their contrasts

- **Binding precedence:** an eligible new task may be classified; an exact authorized pin or admitted continuation is checked first. A conflict among mandatory bindings stops the route rather than triggering another classification.
- **Policy authority:** an approved structured change becomes a new SQLite revision, while a TOML import or natural-language instruction can produce a draft only. Rollback also produces a revision.
- **Protocol and client authority:** authenticated internal MCP is the primary boundary. Discovery, resource reads and elicitation do not grant permissions. A supported client may load verified guidance; another client may use the same core tools without it.
- **Evidence:** a native admission receipt proves admission only. Provider/model observation, outcome, and acceptance require their own evidence. A missing callback does not permit a duplicate dispatch.
- **Progression:** guidance and observation deliver value before enforcement. A covered host path can eventually reject a mismatched binding; an unmeasured path cannot be counted as enforced.

Exact package pins and platform floors, compatible legacy client versions, and optional extension support are implementation qualification work. No results or deployment claims are implied here. See the [design](design.md) for boundaries, the [proposal](proposal.md) for scope, and the [public source notes](../../../docs/references.md) for upstream evidence.

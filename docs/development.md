# Development guide

Today, this repository has only documentation and a change proposal. Review [contracts](contracts.md), [design](../openspec/changes/define-karval-task-router/design.md) and [task microcontracts](../openspec/changes/define-karval-task-router/plan.md) before adding runtime code under a later authorized implementation.

## Boundary map for implementation

- The resolver handles typed frozen input and returns typed decision branches. No SDK, wall clock, SQLite or live network calls belong inside the pure resolver. Application services inject time, policy and capability reads, and persist decision results.
- SQLite ownership includes migrations, snapshot reads and transactional writes. Every data access path enforces identity-derived scope at the service layer, including CLI, legacy transports and cache hits.
- HTTP/stdio, modern/legacy envelopes, required request metadata and optional extensions are owned at the adapter boundary. The SDK v2 pin and runtime support must be qualified, with strict TypeScript and npm lockfile chosen once under the foundation tasks.
- Versioned schemas and fixture contracts are the public boundary, not SDK-internal types. Keep documentation discoverable from caller and producer paths. Avoid introducing dependencies on a particular model gateway, OpenChamber, or any hosted vendor.

## Working on a task

Find the applicable scenario and task by ID. Confirm upstream artifact outputs and review exact write reservations before starting. Write focused red tests against the existing behavior or unavailable capability; use a deterministic adapter, fake clock and disposable store. Implement the smallest coherent slice, preserve requested/observed state, and run the same tests plus affected consumers. A candidate containing changed untracked paths must be reviewed as such.

## Verify the specification-only repository

Run from the repository root, with an already available official OpenSpec CLI. The following read-only commands were checked with OpenSpec 2.0.0, in an offline environment with a clean `HOME` and empty `XDG_CONFIG_HOME`, `XDG_DATA_HOME`, `XDG_STATE_HOME` and `XDG_CACHE_HOME`, without a personal bridge:

```sh
openspec --version
openspec validate define-karval-task-router --strict --json --no-interactive
openspec schema which superpowers-bridge --json
openspec status --change define-karval-task-router --json
```

The strict command succeeds on this change and validates its delta format. In the clean, bundle-free environment, `schema which` returns schema not found and `status` returns unknown schema. The checked-in files remain readable: start at the [documentation index](README.md), follow links and anchors from both READMEs, compare the proposal capability names with `specs/*/spec.md` in the change, and match each `Scenario ID` to a `Rule scenario` in the plan and each `Task` heading to the checklist. Review the illustrative JSON/TOML against the proposed fields. These manual checks and strict validation do not run the bridge rules or verify the official DAG.

For schema-aware status, bridge planning and the official DAG, use an already available compatible **`superpowers-bridge` v2** bundle. KTR does not ship or redistribute it. With the CLI and bundle discoverable in your environment, run the same checks above; `schema which` should identify the actual bundle and `status` should resolve the change. Verify the declared bundle version in its `schema.yaml` and its commands in its README before running the guards. For example, with `jq` and Python 3 available:

```sh
change=openspec/changes/define-karval-task-router
bundle=$(openspec schema which superpowers-bridge --json | jq -er '.path // empty')
test -n "$bundle" &&
  python3 -B "$bundle/scripts/bridge_guard.py" planning --change "$change" &&
  python3 -B "$bundle/scripts/task_dag.py" --change "$change" --format ascii
```

Planning checks the marked contracts and reports rule-blocked IDs. The official DAG shows declared dependencies and conflicts; exclude rule-blocked IDs and their dependents from any execution front. A missing bundle leaves those checks unverified. Do not switch schemas to make status pass, or use an apply command as a validation step. Neither validation lane proves product behavior, review acceptance or release readiness.

## Compatibility discipline

Qualify feature claims separately by operating system, node/runtime, SDK, protocol, client and version. Internal API changes should preserve users' documented inputs and dispositions. An incompatible public change needs a version/deprecation and migration decision, with upgrade and restore evidence. See [testing](testing.md), [primary sources](references.md) and [contribution](../CONTRIBUTING.md).

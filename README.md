# Karval Task Router

**Adaptive model routing for AI agents**

[Português (Brasil)](README.pt-BR.md)

**Status: specification only.** This repository contains the design, proposed contracts and implementation plan. There is no installable package, running KTR server, or released version. Intended public repository: `marcelokarval/karval-task-router`.

## Why KTR?

When several agents share a model budget, a good default is rarely a good choice for every task. A quick extraction, an independent review and a continuation have different needs. Without a common policy it is also hard to tell what was recommended, what the host requested and what actually ran.

KTR is designed for agent operators, orchestration authors and teams that need explainable model choices across clients. It combines task classification with rules about permissions, budgets, model capabilities and continuity. One shared service can apply a consistent policy and record evidence without tying the workflow to OpenChamber, OmniRoute or any model provider.

## A future interaction

An operator asks their agent to “summarize the headings in this public guide.” The host turns the request into a bounded description: extract text, read-only, public data, new assignment. KTR classifies the eligible task and uses the `economy` profile to recommend the fictional binding `example/compact#standard` under policy revision `rev-17`. The host validates the binding for that assignment and, if its own policy authorizes it, dispatches the same assignment and binding through its native interface. A later receipt can say “host accepted; actual model not yet observed.” A continuation with verified admission for the same assignment, project and scope preserves the binding if it is still eligible.

See the [illustrative payloads](docs/examples.md) for that interaction and a rejected change. They describe future behavior.

## Architecture at a glance

```text
Agent host ── typed request ──> KTR ── permitted features ──> Classifier adapter
           <── decision ───────┘  └── policy + evidence ────> SQLite
     │
     ├── validates and dispatches through its own native interface
     └── reports admission, observation and outcome separately
```

KTR is planned as a TypeScript/Node.js MCP service, with authenticated internal Streamable HTTP as the primary shared transport. The classifier contributes a category; policy resolves the exact binding. KTR does not create sessions, act as an inference gateway or treat a receipt as proof of execution. Raw prompts and credentials are outside the routing contract; external telemetry is off by default. Enforcement applies only on host paths that prove coverage and are explicitly enabled.

## Planned outcomes

- **v0.1 Foundation → v0.2 Shared MCP:** reproducible routes and revisioned policy become available through a scoped MCP service.
- **v0.3 Skills and integration → v0.4 Conversational management:** supported clients discover verified workflow guidance and operators can preview and independently approve policy changes.
- **v0.5 Observability → v0.6 Intelligence → v0.7 Enforcement:** compare routing with observed execution, replay policy decisions and qualify enforceable dispatch paths.
- **v0.8 Community and CLI → v1.0 Stable compatibility:** make the project easier to evaluate and use, then publish a tested stable contract when ready.

The [roadmap](docs/roadmap.md) defines exit evidence and optional work. These are targets, not releases or dates.

## Read and contribute

- New readers: [documentation index](docs/README.md) and [concepts](docs/concepts.md).
- Operators and integrators: [configuration](docs/configuration.md), [client integrations](docs/integrations.md) and [operations](docs/operations.md).
- Implementers and reviewers: [architecture](docs/architecture.md), [contracts](docs/contracts.md), and [OpenSpec proposal](openspec/changes/define-karval-task-router/proposal.md).
- Contributions: [contribution guide](CONTRIBUTING.md), [code of conduct](CODE_OF_CONDUCT.md) and [changelog](CHANGELOG.md). For sensitive findings, follow the [security policy](SECURITY.md).

## License

[Apache License 2.0](LICENSE).

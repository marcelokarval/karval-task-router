# Working in Karval Task Router

- Read the [README](README.md), [documentation index](docs/README.md) and relevant local docs before changing behavior. The repository is specification-only. Planning artifacts do not grant implementation, publication or external access.
- The active change's [specs](openspec/changes/define-karval-task-router/proposal.md#new-capabilities) define proposed behavior. Its [design](openspec/changes/define-karval-task-router/design.md) explains the rationale; `tasks.md` is the checklist and `plan.md` defines task dependencies and acceptance. Do not add another tracker or claim the delta is already implemented.
- Preserve exact binding and host dispatch ownership, deny unsupported variants or grants explicitly, and distinguish declared, recommended and observed state. Keep KTR independent of a specific client, gateway or model provider.
- Use synthetic examples and repo-relative links. Never record raw prompts, credentials, private IDs, machine paths or deployment details. Keep the two READMEs equivalent when their user-facing content changes.
- Follow [contribution](CONTRIBUTING.md), [development](docs/development.md) and [test guidance](docs/testing.md). Verify docs, contracts and scenarios against the exact candidate. Keep observed proof distinct from a planned test. Use [SECURITY.md](SECURITY.md) for sensitive reports.

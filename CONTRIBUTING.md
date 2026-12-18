# Contributing to Karval Task Router

KTR is specification-only. Useful early contributions include correcting assumptions in the proposed contracts, finding an ambiguous failure case, and supplying sanitized evidence about an upstream capability. Review the [documentation index](docs/README.md) and [code of conduct](CODE_OF_CONDUCT.md) before proposing a change.

## Propose a change

1. Start with a concrete use case and the expected result. For a contract change, name the affected tool or capability, the caller and the outcome that would change. Include a nearby case that should behave differently.
2. Propose the change to the existing [OpenSpec delta](openspec/changes/define-karval-task-router/proposal.md) if it is within the initial design. An editorial fix can go directly to the relevant page. Link to the source of the behavior rather than restating it in several places.
3. Use synthetic evidence. For an upstream compatibility claim, name product, version, OS/host surface, transport and observed operation. Keep upstream documentation distinct from a KTR integration result.
4. In a review, state what changed, which scenario IDs specify it, what was checked, and what still lacks runtime or independent verification. Follow the [specification checks](docs/development.md#verify-the-specification-only-repository) to distinguish portable OpenSpec strict validation from checks requiring bridge v2. For future authorized runtime work, follow [testing](docs/testing.md).

When the public repository and its issue tracker are available, use issues for non-sensitive proposals and pull requests for reviewable diffs. Until then, use the verified channel through which you received the project. Use [private security reporting](SECURITY.md) for sensitive reports. Do not attach transcripts, credentials, real customer identifiers, or service configuration. By submitting a contribution you agree to the terms for contributions in [Apache-2.0](LICENSE), subject to Section 5.

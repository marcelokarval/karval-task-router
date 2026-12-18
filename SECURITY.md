# Security policy

## Supported versions and reporting

This is the specification-only phase. No KTR runtime release is supported. Design concerns involving authorization, approval, isolation, routing data or integration trust boundaries are still welcome.

No public private-reporting channel is live for KTR. If you have verified private contact with the maintainer who shared this repository, use that channel to confirm a secure way to report. When the official repository enables private vulnerability reporting, use its **Security → Report a vulnerability** form. Do not use public issues for sensitive reports or send secrets to an unverified contact.

Include the affected design section or version, expected boundary, observed behavior, impact and reproduction limited to a disposable fixture with dummy principals. Share no private data or credentials. Maintainers should acknowledge receipt privately, confirm scope and a safe next contact, and coordinate remediation and disclosure with the reporter. No response-time or bounty promise applies.

## Proposed trust boundaries

Runtime, observer and administration permissions are separate. The service checks every request against authenticated scope; only independently bound approval authorizes policy activation. The host owns native dispatch. The classifier receives allowlisted features only. For control design and tests, see [architecture](docs/architecture.md#trust-boundaries), [operations](docs/operations.md) and the [security requirements](openspec/changes/define-karval-task-router/specs/access-security/spec.md).

# ADR 0003: MCP compatibility as an adapter boundary

**Status:** Accepted design direction; implementation unverified.

**Context:** Several clients should share one logical service, but supported protocol eras and optional extensions vary.

**Decision:** Target MCP `2026-07-28` and the official TypeScript SDK v2 using per-request negotiation and authenticated internal Streamable HTTP. Isolate SDK and wire details; separately qualify optional legacy or stdio adapters. Expose static Skills manifests only to compatible clients. See [design D2](../../openspec/changes/define-karval-task-router/design.md#d2-one-logical-owner-and-isolated-protocol-adapters).

**Alternatives:** Stdio per workspace is convenient for one user but can produce multiple writers and shadow state. A custom JSON API duplicates discovery and consent mechanisms. An unconditional modern-to-legacy fallback can hide auth, outage or unsupported option failures.

**Consequences:** Transport startup and tool exposure need real versioned tests. Statelessness at the MCP layer does not remove durable domain state. Legacy behavior must preserve policy/auth semantics even when features are unavailable. SDK support and the upstream client matrix are inputs, not integration evidence.

# Proposed client integrations

No client has been qualified against KTR. Upstream documentation shows possible surfaces only. See the [host integration requirements](../openspec/changes/define-karval-task-router/specs/host-integration/spec.md), [decision contract](contracts.md#decisions) and [source notes](references.md).

## Generic MCP client

Plan an authenticated internal MCP connection. Confirm actual protocol, identity, tool catalog and result projection first. Use `server/discover` for modern capability discovery and only advertise optional features actually supported. Learn supported tool schemas from the runtime; do not infer capability from the shared service or an extension matrix. If only tools are qualified, use typed tools without loading a skill or requesting a special form.

For an authorized task, derive minimized features, ask for a route, inspect its reason, and validate the exact binding and actual target `assignment_id`. Bind the successful check to the same native assignment, project, scope and exact binding before dispatch. For a continuation supply the verified admission reference for that assignment; a missing or mismatched reference yields no route to dispatch. Record request/admission/completion using the [host's stage authority](contracts.md#stage-authority) and correlate observations and acceptance from their authorized sources. If admission is uncertain, read the native receipt or session state before another submission. KTR never sends a session-creation call.

## OpenCode

The [official MCP settings](https://opencode.ai/docs/mcp-servers/) document `mcp.servers`, `pool`, `codemode` and protocol selection. Pooling can share a client connection with matching settings; it does not share a project grant or establish the service owner. Qualify a matrix row for remote HTTP and, only if enabled, stdio; record auth and catalogs for both direct tool and Code Mode surfaces. Test client permissions and same-scope structured-result parity. Record requested/default model, native acceptance and observed runtime binding separately. Treat `ai.opencode/sessionID` as optional opaque correlation, never authentication or authorization, and avoid storing its raw value.

## OpenChamber

On a version that exposes suitable native worker controls, the host conductor validates the KTR decision and performs the native ownWork dispatch with the authorized binding. Match a callback to the same assignment and occurrence; a callback cannot establish provider execution or reviewer acceptance by itself. In a qualified sample, prove admission and return separately. The absence of a callback cannot prove non-admission. Exact tool names, variant exposure, transport, and behavior across Web, Desktop and other surfaces require version-specific evidence.

## JEV classifier

OpenChamber's [classification provider documentation](https://docs.openchamber.dev/classification-providers/) describes its own Jev inputs and provider options. KTR uses a separate category-only adapter and a narrower input contract: no prompt or thread excerpts, no provider binding in the response, and no inherited fallback behavior. Qualify the chosen provider contract with permitted synthetic fixtures, record its version and do not presume a category inventory or confidence field from the host's current setup. Host qualification can use a deterministic classifier fixture; it does not establish JEV support. A qualified JEV adapter likewise cannot establish any host or client feature claim.

## Optional workflow guidance

With negotiated Skills support, list or retrieve routing, policy-management, observability and calibration guides by origin and URI. Verify manifest byte length, SHA-256 and frontmatter before host activation. Reading a skill does not activate it or grant access. Local bootstrap, if offered, points to the same verified guidance; avoid duplicate activation if both routes discover the same version. Skills, MRTR, MCP Apps, the OpenChamber extension and a host plugin have separate requirements; a positive tool invocation does not qualify any of those surfaces.

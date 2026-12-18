# ADR 0002: SQLite authority, portable TOML

**Status:** Accepted design direction; implementation unverified.

**Context:** Operators need reversible policy edits, readable interchange and an unambiguous answer under concurrent changes.

**Decision:** Persist revisions, active pointer, approvals and receipts in one SQLite authority. TOML is an explicit bootstrap/import/export document. Optional declarative mode is exclusive and disables live mutations. See [design D3](../../openspec/changes/define-karval-task-router/design.md#d3-sqlite-decides-toml-travels).

**Alternatives:** Watching editable TOML is simple but makes atomic readback and independent approval difficult. Making a server database mandatory adds operational overhead without evidence that one logical writer is insufficient. Simultaneous file and database writes create competing authority.

**Consequences:** A portable policy is not a backup of audit history. Evidence of concurrent activation, restoration and incompatible old revisions is required. Do not claim large multi-writer scale or transparent mode switching.

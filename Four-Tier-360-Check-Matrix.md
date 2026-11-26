# Four-Tier 360-Check Matrix (`e2e-tiers`)

`e2e-tiers` organizes **360 verification checks** across **31 feature groups** and **227 cataloged items** spanning all 9 GUAP Cargo workspaces.

---

## Tier Breakdown

| Tier | Checks | Focus | Verification Coverage |
| :--- | :---: | :--- | :--- |
| **Tier 1** | **155** | **Happy-Path Discovery & Execution** | `cargo check` / `cargo test` per crate, CLI `--help` discovery for all 227 items, `mcp --tools` JSON Schema + annotation checks (`readOnlyHint`, `destructiveHint`), live JSON-RPC `2024-11-05` `tools/call`, and offline CLI JSON fixture assertions. |
| **Tier 2** | **155** | **Negative, Corrupt & Fault Tolerance** | Missing paths (graceful error without panic or clap exit-2 confusion), all 14 corrupt fixtures, zero-byte inputs, invalid `--filter`/`--sort`/`--flag` handling, unprivileged/missing-hardware fallbacks, and malformed JSON-RPC (`-32700`, `-32601`, `-32602`). |
| **Tier 3** | **34** | **Cross-Suite Security & Custody Invariants** | Pairwise CSV RFC-4180 + CWE-1236 formula neutralization probes, SHA-256 + SHA-512 Merkle `CustodyManifest` integrity verification, fail-closed `PolicyMode::ReadOnlyOnly` `-32003` gates across mutating endpoints, and R4 `<keyMaterial>` Wi-Fi redaction proofs. |
| **Tier 4** | **16** | **End-to-End Scenarios & Windows Manifests** | End-to-end scenarios `T4-S01` through `T4-S16`, including multi-workspace forensic correlations (`mail2rust` + `chrome2rust`, `sys2rust` + `fs2rust`) and `ComCtl v6` (`6.0.0.0`) manifest validation across all 8 `*-win32` crates. |

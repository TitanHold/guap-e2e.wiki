# Four-Tier 396-Check Matrix (`e2e-tiers`)

`e2e-tiers` organizes **396 verification checks** (`170 + 170 + 37 + 19`) across **34 feature groups** and **236 discrete items** spanning all **13 public GUAP code workspaces**, using **79 synthetic fixtures** and **56 R4 compliance rules** (`0` violations).

---

## Tier Breakdown

| Tier | Checks | Focus | Verification Coverage |
| :--- | :---: | :--- | :--- |
| **Tier 1** | **170** | **Happy-Path Discovery & Execution** | `cargo check` / `cargo test` per crate, CLI `--help` discovery for all 236 items, `mcp --tools` JSON Schema + annotation checks (`readOnlyHint`, `destructiveHint`), live JSON-RPC `2024-11-05` `tools/call`, and offline CLI JSON fixture assertions. |
| **Tier 2** | **170** | **Negative, Corrupt & Fault Tolerance** | Missing paths (graceful error without panic or clap exit-2 confusion), all 14 corrupt fixtures, zero-byte inputs, invalid `--filter`/`--sort`/`--flag` handling, unprivileged/missing-hardware fallbacks, malformed JSON-RPC (`-32700`, `-32601`, `-32602`), and `TableProvider` / `ActionCommand` schema validation parity. |
| **Tier 3** | **37** | **Cross-Suite Security, Schema & Rollback Invariants** | Pairwise CSV RFC-4180 + CWE-1236 formula neutralization probes, SHA-256 + SHA-512 Merkle `CustodyManifest` integrity verification, fail-closed `PolicyMode::ReadOnlyOnly` `-32003` gates (enforced strictly before `-32602` parameter checks across mutating endpoints and conditional writes), `guap/rollback` contract + `usb-forensics` lockouts, and R4 `<keyMaterial>` Wi-Fi redaction proofs. |
| **Tier 4** | **19** | **End-to-End Scenarios & Windows Manifests** | End-to-end scenarios `T4-S01` through `T4-S19`, including multi-workspace forensic correlations (`mail2rust` + `chrome2rust`, `sys2rust` + `fs2rust`), flagship `guap` offline runbook + custody verify + Merkle-verified portable bundle round-trip (`T4-S17`), `robocopy2rust` (`T4-S18`), `mail2mail` (`T4-S19`), and `ComCtl v6` (`6.0.0.0`) manifest validation across `*-win32` crates. |

---

## Dedicated Schema & Rollback Integration Suites

- **`crates/e2e-tiers/tests/schema_and_rollback.rs`**: Exercises `guap_mcp::validate_against_schema()` subset rules, `-32003` (`POLICY_DENIED`) precedence before `-32602` (`INVALID_PARAMS`) on both `ActionCommand` and `TableProvider` dispatch, `guap/rollback` contract & `restorable` enforcement, and `SuiteWorkbenchHost` / `GuapShellState` undo guards.
- **`crates/e2e-tiers/tests/tiers_live_smoke.rs`**: Verifies direct vs. `guap`-bridged `TableProvider` schema parity, `--offline --tools` contract parity on `supports_offline_flag` suites, downstream conditional-write/runtime error code preservation (`-32003` / `-32602`), and live CLI `stage -> approve -> rollback` round-trips including tampered `.receipt.json` / `.custody.json` rejection.

# R4 Compliance Scanner (`e2e-r4` — 52 Rules)

`e2e-r4` enforces the strict **R4 non-credential, non-hooking, clean-room boundary** across every GUAP production suite before release.

---

## 1. The Five Inspection Surfaces

1. **Filesystem & Manifests (`surface_fs.rs`)**: Audits `Cargo.toml` dependencies and `.rs` files across target GUAP workspaces (excluding `guap-e2e` and `e2e_harness` self-definitions).
2. **Rust AST Taint Analysis (`rust_ast.rs`)**: Uses `syn` to inspect concrete Rust AST symbols, FFI extern blocks, and constant bitflags without fragile regex false positives.
3. **Compiled Binary String Scans (`surface_bin.rs`)**: Inspects built PE executables and DLLs for both `ASCII` and `UTF-16LE` prohibited imports/strings.
4. **Live CLI Probing (`surface_cli_mcp.rs`)**: Probes top-level and subcommand `--help` trees to ensure no prohibited subcommands appear.
5. **Live MCP Schema & Dispatch Probing (`surface_cli_mcp.rs`)**: Verifies `mcp --tools` JSON schemas and runtime responses expose zero credential-dumping or process-injection tools.

---

## 2. Rule Families (52 Rules Total)

- **Credential & Plaintext Secret Prohibitions (`R4-CRED-01..02`, `R4-API-CRED-01..06`)**: Blocks `cred2rust`, password/secret dumping, `CryptUnprotectData`, `VaultEnumerateItems`, `CredEnumerateW`, `LsaRetrievePrivateData`, `WLAN_PROFILE_GET_PLAINTEXT_KEY` (`0x0000_0004`), and unredacted `<keyMaterial>`.
- **Injection & API Hooking Prohibitions (`R4-INJ-01..04`)**: Blocks `CreateRemoteThread`, `NtCreateThreadEx`, `QueueUserAPC`, external-DLL `SetWindowsHookExW`, Detours/minhook/IAT patching, and `RunAsDate`.
- **Retired Legacy Tool Exclusions (`R4-LEGACY-01..39`)**: Verifies zero re-introduction of any of the 39 permanently excluded legacy NirSoft utilities.
- **`R4-BASELINE-CHROME`**: Tracks documented pre-existing classification-only references without permitting regressions.

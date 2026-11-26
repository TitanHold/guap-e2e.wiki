# Workspace Architecture (`guap-e2e`)

`guap-e2e` is organized as a **4-crate Rust workspace** (`edition = "2024"`, MSRV `1.88+`) with `.cargo/config.toml` configured for 16 MiB Windows stack headroom during full workspace test runs.

```mermaid
flowchart LR
    FIX["e2e-fixtures<br/>79 Deterministic Valid & Corrupt Binary Fixtures<br/>(Zero Credentials, Structural & SHA-256 Checks)"]
    TIERS["e2e-tiers<br/>360-Check 4-Tier Runner, MCP stdio Client,<br/>RFC-4180/Merkle Verifiers & mock-guap-suite"]
    R4["e2e-r4<br/>52-Rule Compliance Scanner<br/>(FS, syn AST, PE Strings, CLI & MCP Probes)"]
    RUNNER["e2e-runner (guap-e2e CLI)<br/>Portable Root Resolution, JSON Reports<br/>& TEST_READY.md Gate Writer"]

    TIERS --> FIX
    R4 --> FIX
    RUNNER --> FIX
    RUNNER --> TIERS
    RUNNER --> R4
```

---

## Crate Responsibilities

| Crate | Purpose |
| :--- | :--- |
| **`e2e-fixtures`** | Materializes all 79 synthetic fixtures cleanly into a `TempDir` or `--fixtures-dir` target on demand, ensuring reproducible binary bytes without committing large opaque binaries into git. |
| **`e2e-tiers`** | Implements the 31-group / 227-item catalog (`catalog.rs`), spawns real suite CLIs and JSON-RPC 2.0 `mcp` servers, validates CSV formula neutralization and Merkle custody proofs, and includes `mock-guap-suite` for standalone harness self-tests. |
| **`e2e-r4`** | Runs 52 compliance rules across 5 surfaces (`surface_fs`, `rust_ast`, `surface_bin`, `surface_cli_mcp`), distinguishing live workspaces while documenting pre-existing classification-only `R4-BASELINE-CHROME` exceptions. |
| **`e2e-runner`** | Unified `guap-e2e` CLI entrypoint supporting portable root discovery (`--guap-root`, `$GUAP_ROOT`, `..`), per-workspace scoping (`--target`), reusable builds (`--skip-cargo-build`), JSON output, and `--write-test-ready`. |

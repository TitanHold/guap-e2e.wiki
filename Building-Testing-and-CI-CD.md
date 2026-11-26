# Building, Testing & CI/CD (`guap-e2e`)

## Prerequisites

- **Rust Toolchain**: `1.88+` (`edition = "2024"`).
- **Offline Build Cache**: Sibling workspaces (`../guap-kit`, `../forensics2rust`, etc.) and local Cargo cache for `--offline` execution.
- **Windows Stack Size**: `.cargo/config.toml` sets `16 MiB` stack size for deep `syn` AST and multi-suite runs on Windows MSVC.

---

## Fast Deterministic Harness Tests (No Sibling Workspaces Required)

```powershell
cargo check --offline --workspace --tests
cargo test --offline -p e2e-fixtures -p e2e-runner
cargo test --offline -p e2e-tiers --test tiers_catalog --test tiers_mock_e2e
cargo test --offline -p e2e-r4 -- --skip live_guap_workspace_compliance_scan
```

## Full Cross-Workspace M6 & Live R4 Tests

When checked out alongside all 9 sibling GUAP Cargo repositories:

```powershell
cargo test --offline --workspace
cargo run --offline --bin guap-e2e -- --all --r4-check --write-test-ready TEST_READY.md
```

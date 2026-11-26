# `guap-e2e` Project Wiki

Welcome to the official documentation hub for **`guap-e2e`** — the standalone cross-workspace **4-Tier opaque-box E2E verification harness, deterministic synthetic fixture generator (79 fixtures), and automated 52-rule R4 compliance scanner** for the GUAP `*2rust` suites.

- **Repository:** <https://github.com/adpaolucci/guap-e2e>
- **Ecosystem Hub:** <https://guap.ca>
- **Workspace Scale:** 4 crates covering all 9 sibling GUAP Cargo workspaces (`360/360` M6 checks across 31 feature groups and 227 cataloged items)
- **License:** Apache-2.0

---

## Core Design Goals

1. **Deterministic Opaque-Box Verification:** Generates **79 binary and structured fixtures** (`65` valid + `14` corrupt) on the fly with valid headers and checksums, requiring **zero real user data or credentials**.
2. **Complete Four-Tier Test Coverage (`360` Checks):** Verifies compilation, CLI help discovery, live JSON-RPC `2024-11-05` MCP calls, negative/corrupt graceful handling, CSV formula neutralization, Merkle `CustodyManifest` integrity, fail-closed `ReadOnlyOnly` MCP gates, ComCtl v6 manifests, and multi-suite workflows.
3. **52-Rule R4 Compliance Gate (`e2e-r4`):** Scans source trees, `syn` Rust ASTs, compiled PE binaries (`ASCII` + `UTF-16LE`), CLI surfaces, and MCP schemas to ensure zero credential extraction, process injection/hooking, or retired legacy tool overlap.
4. **Portable Root Discovery:** Auto-detects sibling workspaces (`$GUAP_ROOT` or `..`) and emits structured JSON plus signed `TEST_READY.md` gate reports.

---

## Wiki Directory

- **[Architecture](Architecture)** — 4-crate dependency layout (`e2e-fixtures`, `e2e-tiers`, `e2e-r4`, `e2e-runner`) and mock/live execution paths.
- **[Synthetic Fixtures (79 Catalog)](Synthetic-Fixtures-79-Catalog)** — Complete directory layout covering EVTX, hives, SRUM ESE, Prefetch/LNK/JumpList, browser/media, mail, WPD, PCAP/WLAN, PE/.NET, NTFS/SMART, and 14 corrupt probes.
- **[Four-Tier 360-Check Matrix](Four-Tier-360-Check-Matrix)** — Breakdown of Tier 1 (155), Tier 2 (155), Tier 3 (34), and Tier 4 (16) across 31 feature groups & 227 items.
- **[R4 Compliance Scanner (52 Rules)](R4-Compliance-Scanner-52-Rules)** — The 5 inspection surfaces and 52 prohibition rules (`R4-CRED`, `R4-API-CRED`, `R4-INJ`, `R4-LEGACY-01..39`, `R4-BASELINE-CHROME`).
- **[CLI Reference & `TEST_READY.md` Gate](CLI-Reference-and-TEST-READY-Gate)** — `guap-e2e` CLI options (`--all`, `--tier`, `--r4-check`, `--target`, `--guap-root`, `--json`, `--write-test-ready`).
- **[Building, Testing & CI/CD](Building-Testing-and-CI-CD)** — Offline mock test runs vs. full cross-workspace M6 verification.

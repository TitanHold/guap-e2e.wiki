# `guap-e2e` Project Wiki

> [!WARNING]
> [!WARNING]
> **Status: Active Development — Not Ready for Public Use.** GUAP and `guap-e2e` are currently under active development; APIs, CLI flags, profiles, and packaging formats are subject to change and are not yet ready for production or public use.

Welcome to the official documentation hub for **`guap-e2e`** — the standalone cross-workspace **4-Tier opaque-box E2E verification harness (396 checks), deterministic synthetic fixture generator (79 fixtures), and automated 56-rule R4 compliance scanner (0 violations)** covering all **13 public GUAP code workspaces**.

- **Repository:** <https://github.com/TitanHold/guap-e2e>
- **Ecosystem Hub:** <https://guap.ca/guap-e2e/>
- **Workspace Scale:** 4 crates covering all 13 public GUAP code workspaces (`guap`, `guap-kit`, `guap-e2e`, and all 10 domain suites)
- **License:** Apache-2.0

> **Platform Support:** Windows (`x86_64`) and Linux (`x86_64`). macOS is currently not supported for the time being.

<!-- GUAP-ALPHA-START -->
## v1 Alpha Pre-Release

- **Initial v1 Alpha Release (`2026.12.15-9e16`)**: [GUAP-E2E v1 Alpha (2026.12.15-9e16)](https://github.com/TitanHold/guap-e2e/releases/tag/2026.12.15-9e16) *(Windows `x86_64` and Linux `x86_64`; macOS not currently supported)*.
<!-- GUAP-ALPHA-END -->

---

## Core Design Goals

1. **Deterministic Opaque-Box Verification:** Generates **79 binary and structured fixtures** (`65` valid + `14` corrupt) on the fly with valid headers and checksums, requiring **zero real user data or credentials**.
2. **Complete Four-Tier Test Coverage (`396` Checks):** Verifies compilation, CLI help discovery, live JSON-RPC `2024-11-05` MCP calls, schema validation (`-32003` before `-32602` across `ActionCommand` & `TableProvider`), `guap/rollback` & CLI `stage -> approve -> rollback` tamper rejection, negative/corrupt graceful handling, CSV formula neutralization, Merkle `CustodyManifest` integrity, fail-closed `ReadOnlyOnly` MCP gates, ComCtl v6 manifests, and multi-suite workflows.
3. **56-Rule R4 Compliance Gate (`e2e-r4`):** Scans source and script trees (`.rs`, `.py`, `.ps1`, `.sh`, `.c`, `.h`, `.ts`, `.js`), `syn` Rust ASTs, compiled **PE, ELF, and Mach-O** binaries (`ASCII` + `UTF-16LE`), CLI surfaces, and MCP schemas across all 13 public code workspaces to ensure zero credential extraction, process injection/hooking, or retired legacy tool overlap.
4. **Portable Root Discovery:** Auto-detects sibling workspaces (`$GUAP_ROOT` or `..`), supports generic `--exclude-dir` / `R4_EXCLUDE_DIRS` / `.r4ignore` exclusions, and emits structured JSON plus signed `TEST_READY.md` gate reports.

---

## Wiki Directory

- **[Architecture](Architecture)** — 4-crate dependency layout (`e2e-fixtures`, `e2e-tiers`, `e2e-r4`, `e2e-runner`) and mock/live execution paths.
- **[Synthetic Fixtures (79 Catalog)](Synthetic-Fixtures-79-Catalog)** — Complete directory layout covering EVTX, hives, SRUM ESE, Prefetch/LNK/JumpList, browser/media, mail, WPD, PCAP/WLAN, PE/.NET, NTFS/SMART, and 14 corrupt probes.
- **[Four-Tier 396-Check Matrix](Four-Tier-396-Check-Matrix)** — Breakdown of Tier 1 (`170`), Tier 2 (`170`), Tier 3 (`37`), and Tier 4 (`19`) checks across 34 GUAP feature groups (`236` items).
- **[R4 Compliance Scanner (56 Rules)](R4-Compliance-Scanner)** — The 5 inspection surfaces (PE/ELF/Mach-O, multi-language scripts, AST, CLI/MCP) and 56 prohibition rules (`R4-CRED`, `R4-API-CRED-01..08`, `R4-INJ-01..06`, `R4-LEGACY-01..39`, `R4-BASELINE-CHROME`).
- **[CLI Reference & `TEST_READY.md` Gate](CLI-Reference-and-TEST-READY-Gate)** — `guap-e2e` CLI options (`--all`, `--tier`, `--r4-check`, `--target`, `--exclude-dir`, `--guap-root`, `--json`, `--write-test-ready`).
- **[Building, Testing & CI/CD](Building-Testing-and-CI-CD)** — Offline mock test runs, full cross-workspace M6 verification, CodeQL, and Policy G10 releases.

---

## Roadmap (Planned)

See the [GUAP Ecosystem Roadmap](https://github.com/TitanHold/guap/blob/main/ROADMAP.md) for planned Tier-4 `live-host` & `usb-forensics` verification checks:
- `target_mode` catalog parity across all `329` MCP tools and `10` domain suites.
- JSON-RPC `-32003` refusal enforcement under `--profile usb-forensics`.
- Zero-write evidence integrity checksum verification and `VOLUME_ENCRYPTED` / `HIBERNATION_ACTIVE` / `LIVE_ONLY_SKIPPED` edge-case assertions.

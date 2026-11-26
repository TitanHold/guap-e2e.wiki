# Synthetic Fixtures (`e2e-fixtures` — 79-Fixture Catalog)

Every test fixture is synthesized deterministically in Rust with authentic binary headers, lengths, and checksums while containing **zero real credentials** (`65` positive + `14` negative/corrupt fixtures).

---

## 1. Positive Fixtures (`65` Total)

| Directory | Contents | Highlights |
| :--- | :--- | :--- |
| **`evtx/`** | 9 `.evtx` files | `Security.evtx`, `System.evtx`, WLAN-AutoConfig, Windows Defender, TerminalServices LSM & RCM, PowerShell, TaskScheduler, Kernel-PnP |
| **`hive/`** | 4 Registry hives | Synthesized `regf`/`hbin` hives (`NTUSER.DAT`, `UsrClass.dat`, `SYSTEM`, `SOFTWARE`) |
| **`srum/`** | 2 ESE databases | Valid `0x89ABCDEF` Jet/ESE databases (`SRUDB.dat` with ECC+XOR page encoding and `DataStore.edb`) |
| **`artifacts/`** | Windows execution & PnP artifacts | Uncompressed `SCCA v30` Prefetch, compressed `MAM\x04` Prefetch, `[MS-SHLLINK]` `.lnk`, `CFBF` + `DestList v4` `.automaticDestinations-ms`, `setupapi.dev.log` |
| **`crash/`** | Crash & posture artifacts | 4-stream `MDMP` `memory.dmp`, UTF-16LE `Report.wer`, `CBS.log`, `wmi_posture.json` |
| **`browser/`** | Multi-browser & carved media | EXIF `II*\0` JPEG, `fMP4`/`m4s` media segments, Firefox `cache2`/`places.sqlite`/`cookies.sqlite`/`formhistory.sqlite`/`.jsonlz4`, Safari `Cache.db`/`History.db`/`Bookmarks.plist`, Opera `dcache4.url`/SimpleCache |
| **`mail/`, `wpd/`, `winctl/`, `net/`** | Mail, WPD, control & network | `outlook.NK2`, MS-CFB `sample_attachment.msg`, EML, `wpd_device_tree.json`, 256-byte VESA EDID 1.4 + CEA-861, NirCmd/AdvancedRun/Audio mocks, 13-packet IPv4+L4 checksummed PCAP, 802.11 RadioTap beacon PCAP, WLAN/BLE mock JSON |
| **`sys_fs/`** | PE/.NET & filesystem/data | PE32 DLL with exports & 3-level `.rsrc`, PE32+ `.NET` EXE (`BSJB` `#~`), `usnjrnl_j.bin` (`USN_RECORD_V2`), mod-256 checksummed ATA SMART `.bin`, CSV/TSV/HTML/VCF/JSONL datasets (including CWE-1236 formula probes) |

---

## 2. Negative / Corrupt Fixtures (`corrupt_dir/` — `14` Total)

Deliberately truncated, malformed, or header-corrupted SQLite, `.NK2`, `.jsonlz4`, `.plist`, PE, EDID, PCAP, EXIF, ATA SMART, and `$UsnJrnl` probes ensure every parser fails gracefully without panicking on hostile inputs.

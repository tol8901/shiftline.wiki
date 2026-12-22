# Security, Privacy & IT Review

Shiftline is engineered specifically for **locked-down MSP and enterprise IT workstations** where security review, zero cloud leakage, and auditability matter.

---

## 1. Zero-Network Architecture Guarantees

| Security Control | Implementation in Shiftline |
|---|---|
| **Outbound network traffic** | **Zero.** No sync, no telemetry, no analytics, no crash reporters, no remote fonts/CDNs, no PSA APIs, and no auto-updater. |
| **Content Security Policy (CSP)** | `default-src 'self'; connect-src 'none'; img-src 'self' data:; font-src 'self'; style-src 'self' 'unsafe-inline'; script-src 'self'; object-src 'none'; frame-src 'none'; base-uri 'none'; form-action 'none'` |
| **Native WebView Navigation Lock** | Rust `on_navigation` guard blocks any navigation outside local Tauri origins (`http://tauri.localhost`, `tauri://`, `about:blank`). |
| **Least-Privilege Tauri Surface** | Only `core:default` capability on the `main` window + native file/folder dialogs (`tauri-plugin-dialog`) + single-instance lock (`tauri-plugin-single-instance`). Zero `tauri-plugin-http`, `tauri-plugin-fs`, `tauri-plugin-shell`, or `tauri-plugin-updater`. |
| **Symlink-Safe Atomic Storage** | All `data.json`, config, and backup writes create unique temp files (`OpenOptions::create_new(true)`), reject target symlinks (`fs::symlink_metadata`), and rename atomically (`MoveFileExW` on NTFS / POSIX atomic rename). Directory scans ignore symlinks (`DirEntry::file_type()`). |
| **Unix Owner-Only Permissions** | On macOS and Linux, state, config, pre-restore safety copies, and backup files are written with `0600` (`rw-------`) permissions. |
| **Manual Updates Only** | Shiftline never downloads or self-updates. Clicking the optional **Check for updates ↗** button in Settings simply hands off a hardcoded GitHub Releases URL (`https://github.com/tol8901/shiftline/releases/latest`) to your external OS browser — Shiftline compiles zero HTTP clients. |

---

## 2. Continuous Security & Supply-Chain Assurance (CI-Time Only)

All SAST and dependency security checks run strictly during development and CI — never inside the shipped desktop binary:

- **SonarQube Cloud SAST:** Blocking Quality Gate on every PR, `main` commit, and release tag (`Quality Gate = Passed`, **Security / Reliability / Maintainability = A**, `0` open issues). Public dashboard: **[sonarcloud.io/summary/new_code?id=tol8901_shiftline](https://sonarcloud.io/summary/new_code?id=tol8901_shiftline)**
- **Rust Static & Dependency Audits:** Every PR and pre-release build runs `cargo clippy --all-targets --locked -- -D warnings`, full cross-platform Rust + E2E test suites, and RustSec vulnerability auditing (`cargo audit`), backed by weekly Dependabot security updates.
- **Reproducible Builds & Build Provenance:** Every GitHub Release publishes SLSA **GitHub Artifact Attestations** (verifiable via `gh attestation verify <file> --repo tol8901/shiftline`) and `SHA256SUMS`.
- **Zero Suppressions Policy:** `// NOSONAR`, `#[allow(...)]`, and weakened lint rules are strictly banned in [docs/SECURITY-STANDARDS.md](https://github.com/tol8901/shiftline/blob/main/docs/SECURITY-STANDARDS.md).

---

## 3. Endpoint Footprint (Windows 11, macOS & Linux)

- **Admin privileges required:** **None** on Windows 11 (per-user NSIS installer into `%LOCALAPPDATA%\Programs\Shiftline\`) or macOS (`/Applications/Shiftline.app` or `~/Applications/Shiftline.app`).
- **Windows services, drivers, or scheduled tasks:** **None.**
- **Windows registry footprint:** Standard per-user uninstall entry under `HKCU\Software\Microsoft\Windows\CurrentVersion\Uninstall\` only (zero `HKLM` writes).
- **Uninstall behavior:** Removes program binaries and shortcuts only; preserves your local `data.json`.

### Empirical Zero-Network Verification (for IT Security Teams)
1. Verify build provenance (`gh attestation verify <file> --repo tol8901/shiftline`) and SHA-256 checksum against `SHA256SUMS`.
2. Run **Sysinternals Process Monitor** filtered to `shiftline.exe` and child `msedgewebview2.exe` processes across launch, paste, edit, shift start, backup export/restore, and exit — confirm **0** `TCP Connect`, `UDP Send`, or DNS resolution events.

Full one-page PDF-ready IT summary: **[docs/IT-SECURITY-SHEET.md](https://github.com/tol8901/shiftline/blob/main/docs/IT-SECURITY-SHEET.md)** · **[PRIVACY.md](https://github.com/tol8901/shiftline/blob/main/PRIVACY.md)**

---

## 4. Frequently Asked Questions (FAQ)

### Why does Windows SmartScreen or macOS Gatekeeper warn on first launch?
Shiftline is a new open-source project currently applying for free open-source Windows Authenticode signing via the **SignPath Foundation**. Until signed builds ship, verify any download with `gh attestation verify` and `SHA256SUMS` before bypassing the first-launch warning.

### What if `data.json` gets corrupted (e.g., sudden power loss)?
Shiftline writes via `create_new` temporary files + `fsync` + atomic rename to prevent partial writes. If a file is ever unreadable, Shiftline **never overwrites it** — it preserves the corrupted copy on disk and offers one-click recovery from your last 10 automatic shift-start snapshots.

### How do I report a security vulnerability?
**Never open a public GitHub Issue for security vulnerabilities.** Report privately via **[GitHub Security Advisories](https://github.com/tol8901/shiftline/security/advisories/new)** per **[SECURITY.md](https://github.com/tol8901/shiftline/blob/main/SECURITY.md)**.

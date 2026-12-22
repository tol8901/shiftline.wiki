# Welcome to the Shiftline Wiki

> **Shiftline** is a free, MIT-licensed, **100% local-only** desktop shift notepad for Managed Service Provider (MSP) and IT operations engineers — built for Windows 11, macOS, and Linux.

<p align="center">
  <img alt="Shiftline 5-step Quick Tour animated screencast" src="https://raw.githubusercontent.com/tol8901/shiftline/main/docs/assets/shiftline-quick-tour.gif" width="100%">
</p>

*(All screenshots and animated GIFs in this Wiki use Shiftline's built-in fictional demo data — `Contoso`, `Fabrikam`, `Northwind` — with zero real customer data.)*

---

## Why Shiftline Exists

During a busy shift, your PSA (Autotask, ConnectWise Manage, HaloPSA, ServiceNow, Zendesk, Jira) is the system of record — **not a great personal working list**:

- Generic to-do apps do not group open tickets by **Customer**.
- "Today" lists reset at **midnight**, which breaks late-evening and overnight shifts.
- Connecting third-party apps to PSA APIs or cloud sync creates security and IT approval headaches on corporate endpoints.

**Shiftline solves that single workflow cleanly:** paste plain-text ticket lines from *any* PSA, group by **Customer**, track what you have **checked this shift** (independent of the calendar day), record your **Next action** & follow-ups, and export a clean **Shift handover** — with **zero outbound network connections**.

---

## Explore the Wiki

| Page | What You Will Learn |
|---|---|
| **[Getting Started](Getting-Started)** | Download & install on Windows 11, macOS, or Linux, verify GitHub Attestations & `SHA256SUMS`, load demo data, switch Light/Dark themes, and update safely without losing data. |
| **[Usage Examples](Usage-Examples)** | Step-by-step animated GIF walkthroughs and screenshots for pasting & reconciling PSA grids, customer grouping, statuses, follow-ups, shift handover, and custom regex patterns. |
| **[Backup and Restore](Backup-and-Restore)** | Animated guide to opt-in local backups — Encrypted `.slbak` (`Argon2id` + `XChaCha20-Poly1305`) vs. Unencrypted `.json`, Recovery Keys, OS keyring caching, scheduled backups, and cross-OS migration. |
| **[Keyboard Shortcuts](Keyboard-Shortcuts)** | Complete Windows/Linux (`Ctrl`) and macOS (`⌘`) keyboard-first cheat sheet plus fast shift-start and handover routines. |
| **[Security, Privacy & IT Review](Security-Privacy-and-IT-Review)** | Architecture details for corporate IT approval: zero-network guarantees, CSP, local filesystem/registry footprint, Process Monitor verification, and FAQ. |

---

## Quick Links

- **Latest Release (`v0.5.1`):** [Download for Windows 11, macOS & Linux](https://github.com/tol8901/shiftline/releases/latest)
- **Repository:** [tol8901/shiftline](https://github.com/tol8901/shiftline) (MIT License)
- **Community & Questions:** [GitHub Discussions](https://github.com/tol8901/shiftline/discussions)
- **Report a Bug or Anonymized PSA Paste Format:** [GitHub Issues](https://github.com/tol8901/shiftline/issues/new/choose)
- **Report a Security Vulnerability Privately:** [GitHub Security Advisories](https://github.com/tol8901/shiftline/security/advisories/new)

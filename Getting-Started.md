# Getting Started with Shiftline

Install Shiftline in under a minute, verify the download cryptographically, explore the built-in synthetic demo data, and configure your theme and shift schedule.

---

## 1. Download & Install

Browse all binaries and checksums on the **[Latest GitHub Release](https://github.com/tol8901/shiftline/releases/latest)**:

| Platform | Package | Install Instructions | Admin Rights Needed? |
|---|---|---|---|
| **Windows 11 (x64)** | `Shiftline_0.5.1_x64-setup.exe` | Run the per-user NSIS installer (installs to `%LOCALAPPDATA%\Programs\Shiftline\`). Or download standalone portable `shiftline.exe`. | **No** (per-user install, zero UAC prompt) |
| **macOS 12+ (Apple Silicon & Intel)** | `Shiftline_0.5.1_universal.dmg` | Open the `.dmg` and drag `Shiftline.app` into `/Applications` or `~/Applications`. | **No** |
| **Linux — Ubuntu 22.04/24.04 & Debian 12+** | `Shiftline_0.5.1_amd64.deb` | `sudo apt install ./Shiftline_0.5.1_amd64.deb` | Standard `apt` install |
| **Linux — RHEL 10 / Rocky 10 / Alma 10 / Fedora 40+** | `Shiftline-0.5.1-1.x86_64.rpm` | `sudo dnf install ./Shiftline-0.5.1-1.x86_64.rpm` *(requires WebKitGTK 4.1)* | Standard `dnf` install |

> **First-Launch Note (Unsigned Builds):**
> - **Windows 11:** SmartScreen may warn on first run while open-source code signing (SignPath Foundation) is in progress. Click **More info → Run anyway** after verifying the attestation/checksum below.
> - **macOS:** If Gatekeeper warns that the developer cannot be verified, right-click `Shiftline.app` → **Open**, or run:
>   ```bash
>   xattr -dr com.apple.quarantine /Applications/Shiftline.app
>   ```

---

## 2. Verify Your Download (Recommended for IT & Security)

Every Shiftline release publishes **GitHub Artifact Attestations** (SLSA build provenance) and **`SHA256SUMS`**:

```bash
# Verify GitHub Actions build provenance (requires GitHub CLI `gh`)
gh attestation verify <downloaded-file> --repo tol8901/shiftline
```

Compare file checksums against `SHA256SUMS` from the same release:

```powershell
# Windows (PowerShell)
Get-FileHash .\Shiftline_0.5.1_x64-setup.exe -Algorithm SHA256
```

```bash
# Linux
sha256sum -c SHA256SUMS --ignore-missing

# macOS
shasum -a 256 -c SHA256SUMS --ignore-missing
```

---

## 3. Your First 60 Seconds in Shiftline

1. **Try with built-in demo data first:** On a fresh install, click **Load demo data** (or open **Settings → Load demo data**) to populate fictional customers (`Contoso`, `Fabrikam`, `Northwind`) and practice without touching real tickets.
2. **Choose your theme:** Shiftline follows your OS Dark/Light mode automatically, or you can lock **Dark** or **Light** in **Settings → Theme**.

| Dark Theme | Light Theme |
|---|---|
| ![Shiftline Dark Theme](https://raw.githubusercontent.com/tol8901/shiftline/main/docs/assets/shiftline-dark.png) | ![Shiftline Light Theme](https://raw.githubusercontent.com/tol8901/shiftline/main/docs/assets/shiftline-light.png) |

3. **Set your usual shift start time:** Open **Settings → Usual shift start time** so Shiftline gently reminds you to click **Start shift** when a new workday starts — while never auto-resetting at midnight.
4. **Paste your real open tickets:** Copy rows from your PSA, press **`Ctrl+V`** (`⌘V` on macOS), and preview before importing. See **[Usage Examples](Usage-Examples)** for animated step-by-step walkthroughs.

---

## 4. Where Your Data Lives & How to Update Safely

All application data stays strictly local on your machine:

| OS | Local Data Directory |
|---|---|
| **Windows 11** | `%LOCALAPPDATA%\Shiftline\data.json` |
| **macOS** | `~/Library/Application Support/Shiftline/data.json` |
| **Linux** | `$XDG_DATA_HOME/Shiftline/data.json` (`~/.local/share/Shiftline/data.json`) |

### Updating Shiftline (100% Manual & Safe)
- Shiftline **never auto-updates** and never checks the network in the background.
- **Check manually:** Open **Settings → Check for updates ↗** (hands off the GitHub Releases URL to your external system browser while Shiftline itself stays 100% offline), or click **Watch → Custom → Releases** on the [GitHub repository](https://github.com/tol8901/shiftline) to receive release notifications.
- **Zero data loss on upgrade:** Running a newer installer (or replacing portable `shiftline.exe`) updates only the binary and **preserves your local `data.json` and settings untouched**.

---

**Next:** **[Usage Examples & Animated Walkthroughs →](Usage-Examples)**

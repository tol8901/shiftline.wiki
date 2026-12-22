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

> **Why do Windows and macOS show a security warning?** Shiftline is a free, independent open-source project without a paid commercial code-signing certificate yet. Because the installers are currently unsigned, Windows Defender SmartScreen and macOS Gatekeeper display an *"unrecognized / unverified developer"* warning on first launch. Verify the download with `gh attestation verify` or `SHA256SUMS` (Section 2 below) before bypassing the OS warning.

### Step-by-Step Installation — Windows 11 (x64)

#### Option A — Per-User Installer (`Shiftline_0.5.1_x64-setup.exe`, recommended, no admin rights)
1. Download `Shiftline_0.5.1_x64-setup.exe` from the [Latest GitHub Release](https://github.com/tol8901/shiftline/releases/latest).
2. **If Edge or Chrome blocks the download** (*"isn't commonly downloaded"*): click **`...` (More actions)** next to the download → **Keep** → **Show more** → **Keep anyway**.
3. Double-click `Shiftline_0.5.1_x64-setup.exe`.
4. When **Windows Defender SmartScreen** displays **"Windows protected your PC"**:

   - Click **`More info`** (under the warning text).
   - Confirm the App name is `Shiftline_0.5.1_x64-setup.exe`, then click **`Run anyway`**.

5. Complete the short setup wizard — installs per-user under `%LOCALAPPDATA%\Programs\Shiftline\` with zero admin prompt.
6. Launch **Shiftline** from the Start menu. *(If SmartScreen prompts once on first launch, click **`More info`** → **`Run anyway`**.)*

#### Option B — Portable Executable (`shiftline.exe`, zero installation)
1. Download `shiftline.exe` and move it to a local folder (e.g., `C:\Tools\Shiftline\`).
2. Right-click `shiftline.exe` → **Properties** → check **`Unblock`** at the bottom of the **General** tab → **Apply** → **OK** (or run `Unblock-File .\shiftline.exe` in PowerShell).
3. Double-click `shiftline.exe` to run *(if SmartScreen still prompts, click **`More info`** → **`Run anyway`**)*.

### Step-by-Step Installation — macOS (Apple Silicon & Intel, macOS 12–15 Sequoia+)

1. Download `Shiftline_0.5.1_universal.dmg` from the [Latest GitHub Release](https://github.com/tol8901/shiftline/releases/latest).
2. Double-click the `.dmg` to mount it, drag **`Shiftline.app`** into **`Applications`**, and eject the disk image.
3. Open **Shiftline** once from **Applications**. When macOS Gatekeeper warns that Apple cannot verify the developer, click **`Done`** / **`OK`** (do **not** click *Move to Trash*).
4. Allow Shiftline using **either** System Settings **or** Terminal:

   - **GUI Method (macOS 15 Sequoia+ and macOS 13–14):**
     1. Open **System Settings** → **Privacy & Security**.
     2. Scroll down to **Security** — look for *"Shiftline was blocked to protect your Mac"*.
     3. Click **`Open Anyway`**, authenticate with Touch ID or your password, and click **`Open`**.

     *(On macOS 12–14, right-clicking `Shiftline.app` in Finder → **Open** → **Open** also works.)*

   - **Terminal Method (fastest — works on all macOS versions, including if macOS reports the app *"is damaged"*):**

     ```bash
     xattr -cr /Applications/Shiftline.app
     open /Applications/Shiftline.app
     ```

5. Subsequent launches open normally without prompts.

### Step-by-Step Installation — Linux (Ubuntu / Debian `.deb`)

1. Download `Shiftline_0.5.1_amd64.deb` (Ubuntu 22.04 / 24.04 LTS, Debian 12+, x86_64).
2. Open a terminal in your Downloads folder and run:
   ```bash
   sudo apt update
   sudo apt install ./Shiftline_0.5.1_amd64.deb
   ```
   *(Keep `./` in front so `apt` installs the local package and resolves WebKitGTK 4.1 & GTK3 automatically.)*
3. Launch **Shiftline** from your application launcher or run `shiftline` in a terminal. *(Optional: `sudo apt install libnotify-bin` for desktop follow-up notifications.)*

### Step-by-Step Installation — Linux (RHEL / Rocky / AlmaLinux / Fedora `.rpm`)

1. Download `Shiftline-0.5.1-1.x86_64.rpm` (RHEL 10, Rocky 10, Alma 10, Fedora 40+, x86_64, requires WebKitGTK 4.1).
2. Open a terminal in your Downloads folder and run:
   ```bash
   sudo dnf install ./Shiftline-0.5.1-1.x86_64.rpm
   ```
   *(If your distro policy rejects unsigned local RPMs, verify `SHA256SUMS` / `gh attestation verify` first, then run `sudo dnf install --nogpgcheck ./Shiftline-0.5.1-1.x86_64.rpm`.)*
3. Launch **Shiftline** from your application launcher or run `shiftline` in a terminal. *(Optional: ensure `libnotify` is installed for desktop notifications.)*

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

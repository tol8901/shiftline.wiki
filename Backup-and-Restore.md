# Local Backup, Encryption & Restore

Shiftline keeps live working data (`data.json`) strictly inside your local, non-roaming application data directory. **Backup & Restore** is completely **opt-in (`Off` by default)**, operates 100% locally on your filesystem, and never calls any cloud API.

![Local Backup & Restore animated walkthrough](https://raw.githubusercontent.com/tol8901/shiftline/main/docs/assets/usage-backup-and-restore.gif)

---

## 1. Two Backup Layers in Shiftline

| Layer | Purpose | Default State | Storage Location |
|---|---|---|---|
| **Automatic Shift-Start Snapshots** | Local crash-recovery safety net created when you click **Start shift** (keeps last 10 snapshots) | Always on (local app data only) | `%LOCALAPPDATA%\Shiftline\backups\` (or macOS/Linux equivalent) |
| **Portable Backup & Restore (Manual or Scheduled)** | Move your workspace between machines (Windows ↔ macOS ↔ Linux) or archive to a folder of your choice | **Off by default (opt-in)** | User-chosen directory (`.slbak` encrypted or `.json` unencrypted) |

---

## 2. Encrypted (`.slbak`) vs. Unencrypted (`.json`)

Open **Settings → Local Data & Backups → Export backup…** to export a portable snapshot:

![Export Backup dialog with Encrypted .slbak and generated Recovery Key](https://raw.githubusercontent.com/tol8901/shiftline/main/docs/assets/usage-backup-modal.png)

| Mode | File Extension | Security & Integrity | Recommended For |
|---|---|---|---|
| **Encrypted *(Recommended default)*** | `.slbak` | Pure-Rust **`Argon2id`** key derivation + **`XChaCha20-Poly1305`** authenticated encryption; fresh random salt & nonce per backup; **zero** customer names, ticket numbers, or notes in filenames or headers | Cloud-synced folders (OneDrive, Dropbox, Google Drive, iCloud), USB drives, shared folders, and cross-OS migration |
| **Unencrypted** | `.json` | Plain readable JSON wrapped with a **`SHA-256`** integrity checksum + explicit plaintext warning | Already-encrypted local drives or manual text inspection |

### Passphrase vs. Generated Recovery Key
- **Passphrase:** Type and confirm your own strong passphrase.
- **Recovery Key:** Click **Generate Recovery Key** for a high-entropy, easy-to-type key (`SHFT-XXXX-XXXX-XXXX-XXXX`, 80 bits of OS CSPRNG entropy).
- **Important:** Store your passphrase or Recovery Key in your password manager (1Password, Bitwarden, KeePass, etc.). Because Shiftline is 100% offline with zero servers or backdoors, **a lost secret cannot be recovered**.

---

## 3. Scheduled Local Backups & OS Keyring Caching

Inside **Settings → Scheduled Portable Backups**, you can optionally enable automated local backups:

1. **Choose Format:** Encrypted (`.slbak`, recommended) or Unencrypted (`.json`, requires acknowledging the plaintext warning).
2. **Choose Cadence:** `Off`, `Daily`, or `On new shift`.
3. **Choose Destination Folder:** Pick any local directory.
   - **Cloud-Sync Guard:** If Shiftline detects a synced folder (OneDrive, Dropbox, Google Drive, iCloud, or Linux GVFS), it shows encrypted reassurance in `.slbak` mode or a prominent plaintext warning in `.json` mode.
   - **Retention:** Keeps the 15 newest managed Shiftline backup files and never touches unrelated files in your destination folder.
4. **OS Credential Store (Encrypted Schedules Only):**
   - To run scheduled encrypted backups automatically without prompting every day, Shiftline caches your chosen secret locally in your OS native keyring:
     - **Windows:** Windows Credential Manager
     - **macOS:** macOS Keychain
     - **Linux:** Secret Service (`org.freedesktop.secrets` over local Unix D-Bus socket — gracefully falls back on minimal desktops without a keyring daemon)
   - Click **Forget cached secret** anytime to clear it immediately.
5. **Click `Save & verify`:** Shiftline immediately writes and verifies a Day-1 test round-trip backup so you know your restore path works before you ever need it.

---

## 4. Restoring & Migrating Across Windows, macOS & Linux

`.slbak` and `.json` backup envelopes are **100% cross-platform portable** (machine-specific paths like `backupFolder` are stripped automatically on export):

1. Install Shiftline on the new machine (Windows 11, macOS, or Linux).
2. Open **Settings → Restore from backup…** and select your `.slbak` or `.json` file (legacy raw `data.json` files are also auto-detected).
3. If encrypted (`.slbak`), enter your passphrase or Recovery Key.
4. Shiftline validates integrity (`XChaCha20-Poly1305` auth tag or `SHA-256` checksum), creates a safety copy of any existing `data.json` (`data.pre-restore.json`), and atomically restores your customers, tickets, shift state, and portable preferences.

---

**Next:** **[Security, Privacy & IT Review →](Security-Privacy-and-IT-Review)**

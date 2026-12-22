# Usage Examples & Animated Walkthroughs

Step-by-step visual guides showing how MSP and IT engineers use **Shiftline** during a live shift. Every screenshot and GIF below uses built-in synthetic demo data (`Contoso`, `Fabrikam`, `Northwind`).

---

## 1. Quick Tour (15-Second End-to-End Shift Workflow)

![Shiftline 5-step Quick Tour animated screencast](https://raw.githubusercontent.com/tol8901/shiftline/main/docs/assets/shiftline-quick-tour.gif)

1. **Paste (`Ctrl+V` / `⌘V`):** Copy ticket lines from any PSA and paste directly anywhere in Shiftline.
2. **Review by Customer:** See every open ticket grouped under its customer with a live **Checked X of Y** shift progress bar.
3. **Triage in the Detail Pane:** Set status (`1`–`4`), record your **Next action**, and set a follow-up reminder.
4. **Mark Checked (`Space`):** Track tickets you have already reviewed **this shift** — survives midnight.
5. **Handover (`H`):** Generate a clean plain-text shift handover summary ready to copy.

---

## 2. Pasting & Reconciling Tickets from Any PSA

Shiftline requires **zero PSA API tokens, plugins, or scrapers**. Copy rows straight out of Autotask, ConnectWise Manage, HaloPSA, ServiceNow, Zendesk, Freshdesk, or Jira and press **`Ctrl+V`** (`⌘V` on macOS).

![Pasting and reconciling tab-separated PSA tickets](https://raw.githubusercontent.com/tol8901/shiftline/main/docs/assets/usage-paste-and-reconcile.gif)

### Example Anonymized Tab-Separated PSA Input

```text
T20261218.0001	Contoso	Switch port flapping on Floor 2	Open
T20261217.0042	Contoso	Printer offline in Warsaw office	In Progress
T20261215.0003	Contoso	Reset MFA for M. Kowalski (reopened)	Reopened
INC-7741	Fabrikam	Teams Rooms audio echo in Boardroom B	New
```

### Understanding the Paste Preview Modal

![Paste Preview modal with tab-column selector and reconciliation badges](https://raw.githubusercontent.com/tol8901/shiftline/main/docs/assets/usage-paste-modal.png)

- **Smart Reconciliation (Safe Re-Pasting):**
  - **`+ New`** — Ticket is not yet in Shiftline; imported as *Action required* and *Unchecked*.
  - **`• Exists`** — Already open in Shiftline; skipped automatically so your existing **Next action**, **Notes**, and **Checked** status are never lost.
  - **`↺ Reopen`** — Previously completed ticket reappeared in your PSA; check the box to move it back into your open list.
- **Remembered Tab Header Column:** If your PSA exports Customer in Column 2 and Ticket Subject in Column 3, select **Col 3** once in the **Header column** dropdown — Shiftline remembers that mapping automatically for future pastes with the same column count.
- **Single-Line Quick Add (`N`):** Press **`N`** to jump to the top input bar and type or paste a single line like `INC-9901 - VPN drops every 20 minutes`, then press **`Enter`**.

---

## 3. Customer Grouping, Statuses & "Checked This Shift"

- **4 Color-Coded Statuses (`1`–`4`):**
  - **`1` — Action required:** Needs work from you right now.
  - **`2` — Waiting:** Waiting on customer, vendor, or third-party approval.
  - **`3` — Scheduled:** Planned maintenance window or callback time.
  - **`4` — Monitoring:** Watch-only item (excluded from shift handover by default).
  - *Stability guarantee:* Changing a ticket's status **never** jumps the row out from under your cursor and **never** silently marks it checked.
- **Shift-Scoped Checking (`Space`):**
  - Press **`Space`** on any ticket to mark it **Checked this shift**.
  - Checked markers **survive midnight** and reset only when *you* click **Start shift** (which also writes a local crash-recovery snapshot into your app data folder).
  - Need to check off an entire customer at once? Click the customer group's **Mark all checked** control.
- **Drag-and-Drop:** Drag any ticket onto a customer in the left sidebar to reassign it, or drag tickets up/down inside a group to set your personal working order.

---

## 4. Live Search, Smart Views, Follow-Ups & Undo

- **Live Search (`/` or `Ctrl+F` / `⌘F`):** Instantly searches ticket numbers, headers, next actions, customer names, collapsed groups, and completed tickets. Press **`Esc`** to clear.
- **Smart Views (Left Sidebar):** Filter in one click to **All open**, **Not checked this shift**, **Action required**, **Waiting**, **Follow-up due**, or **Completed**.
- **Follow-Up Reminders:** In the right Detail Pane, click **`+1h`**, **`+3h`**, or **`Tomorrow 09:00`** (or pick an exact timestamp). Overdue follow-ups highlight automatically and can trigger a local OS notification.
- **Complete with Undo (`Ctrl+Enter` / `⌘Enter`):** Marks the selected ticket completed with a subtle chime and shows an **Undo** toast in case you hit it accidentally.

---

## 5. End-of-Shift Handover Summary (`H`)

Press **`H`** (or click **Handover**) at shift change to build a clean, copyable plain-text handover grouped by customer:

![Shift Handover modal](https://raw.githubusercontent.com/tol8901/shiftline/main/docs/assets/usage-handover-modal.png)

- **Focused by default:** Excludes *Monitoring* tickets and private *Notes* so the incoming engineer sees actionable items and next steps immediately.
- **Editable before copy:** Toggle **Include Monitoring tickets** or **Include Notes**, edit any line right inside the dialog, and click **Copy** to paste into Microsoft Teams, Slack, email, or your PSA.

---

## 6. Settings & Custom PSA Regex Patterns

Open **Settings** from the bottom-left sidebar to configure shift start reminders, theme, customer sort order, completion sound, local backups, and custom PSA regex patterns:

![Shiftline Settings modal](https://raw.githubusercontent.com/tol8901/shiftline/main/docs/assets/usage-settings-modal.png)

If your ticketing system uses a unique ticket ID prefix, add a custom regex with named groups `(?<number>...)` and optional `(?<header>...)`, then verify it live in the **Test a line** box:

```regex
^(?<number>CASE-\d{5,})\s*\|\s*(?<header>.+)$
```

> **Tip:** Have a PSA paste format that doesn't parse cleanly? Submit **anonymized** sample lines via our **[PSA Paste Format issue template](https://github.com/tol8901/shiftline/issues/new?template=psa_paste_format.yml)** so we can add built-in support!

---

**Next:** **[Backup and Restore Guide →](Backup-and-Restore)** · **[Keyboard Shortcuts Cheat Sheet →](Keyboard-Shortcuts)**

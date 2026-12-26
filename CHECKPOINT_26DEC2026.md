# BRAINS DEV — Stable Checkpoint: 26 December 2026

**Git tag**: `stable-26dec2026`
**Commit**: `a0ac51efb0f972f95659724d7b6aeaee24bb149c`
**Branch**: `claude/optimistic-mccarthy-NPnuj` (also pushed to `main`)
**File**: `index.html` (DEV only — LIVE `old/index.html` not changed this session)
**Date**: 26 Dec 2026, ~21:30 PKT
**Session**: https://claude.ai/code/session_01CwDu8zZMq1ZtPzWvFTbskK

---

## What Was Completed and Locked in This Checkpoint

### 1. Unified Per-Obs Review Cards in Auditor Panel
- Auditor sees one card per observation — RO comment (amber strip) + HO comment (purple strip) stacked inside
- Single reply textarea per card — no duplicate reply boxes
- **Solid colored header bars** distinguish sources: amber bar for RO, purple bar for HO
- Both `_csLoadReviewCloud('ro')` and `_supShowAuditorPanel()` use the same unified card builder

### 2. Multi-Slug Notification Check
- **Root cause fixed**: slug mismatch when `cfg.auditor` (Cloud Settings name) ≠ `_suG.name` (named-user login)
- Both `_csCheckNotifications` and `_csCheckNotificationsQuiet` now fetch ALL possible slugs in parallel using `Promise.all`
  - Named user slug (`_suG.name`)
  - Cloud Settings slug (`cfg.auditor`)
  - Username slug (`_suG.username`)
- Results merged — auditor receives notifications regardless of which slug was used to send
- Stale files cleared for all matched slugs after display

### 3. Interval Leak Fix
- Module-level `var _csNotifPollHandle = null` stores the `setInterval` handle
- `_pwGrantAccess` clears any existing interval before registering a new one — no accumulation on re-login
- `brainsLogout()` clears the interval so polls stop when logged out

### 4. Persistent "View Comments & Reply" Button in Status Banner
- After auditor dismisses the notification popup, the status banner (amber/blue/red) persists at top of RP panel
- When status is `changes_requested` or `rejected`, banner contains a colored button: **"View Comments & Reply"**
- One click calls `_csLoadReviewCloud('ro')` — auditor goes directly to comments panel

### 5. Auditor Reply Sender Name Fix (3-part)
- `_pwGrantAccess` notification: uses `_suG.name` (named user) first, falls back to `cfg.auditor`
- `replyData.repliedBy`: uses `_replyFromName` (= `_suG.name || cfg.auditor`)
- `replyData.repliedBySlug`: uses `_csAuditorSlug({auditor: _replyFromName})`
- Notification `msg` text: uses `_replyFromName` — supervisor sees correct auditor name, never "Administrator"

### 6. Dashboard Status Badge Priority Fix
- When auditor has replied (`status === 'auditor_replied'`), the green "Auditor Replied" badge takes priority
- Previous: `hoReviewedAt` badge ("HO: Changes Req.") persisted even after auditor replied — misleading
- Fixed ternary: `auditor_replied` checked first, then `hoReviewedAt`, then `rv.status`

### 7. "Your Previous Comments" Label Fix
- Label now reads the logged-in supervisor's actual role, e.g.:
  - `ROC Supervisor's Previous Comments (sent to auditor)`
  - `ROS Supervisor's Previous Comments (sent to auditor)`
  - `HO Supervisor's Previous Comments (sent to auditor)`
- Generic "Your" removed — no ambiguity when different supervisor roles view the same panel
- Uses `_umGetCurrentUser().role` to determine the label at render time

---

## Commits in This Checkpoint (oldest → newest)

| Hash | Description |
|---|---|
| `0121173` | Fix: auditor notifications not received — slug mismatch + periodic poll |
| `0ba7b35` | Improve: status banner — 'View Comments & Reply' button |
| `3a79ed0` | Improve: auditor panel — colored header bars for RO vs HO |
| `2506a50` | Fix: interval leak on re-login |
| `8fea5fc` | Fix: notifications never found — multi-slug check |
| `dd8bbcb` | Fix: auditor reply notification name + dashboard status priority |
| `c11f2ff` | Fix: replyData.repliedBy uses named user (sanity WARN) |
| `a0ac51e` | Fix: 'Your Previous Comments' shows actual supervisor role ← **THIS CHECKPOINT** |

---

## How to Return to This Exact State

```bash
# Check out exactly this commit (read-only)
git checkout stable-26dec2026

# Or diff any future change against this baseline
git diff stable-26dec2026 index.html
```

---

## What Was NOT Changed This Session

- `old/index.html` (LIVE) — not touched. All changes above are DEV only.
- No observation data (`DB.observations`) was changed.
- No `SRR_*` keyword mappings were changed.
- No other files were changed.

---

## Known Limitation (not a bug — data issue)

During testing, replies submitted while logged in as "Administrator" show `Replied by Administrator` in the view overlay. This is stored data in the cloud reply JSON file from before the sender-name fix. Future replies will show the correct named user. Old test data cannot be corrected retroactively without manually editing the cloud file.

---

*Checkpoint recorded by Claude Code session on 26 Dec 2026.*
*Do not delete or modify this file — it is the permanent record of this stable state.*

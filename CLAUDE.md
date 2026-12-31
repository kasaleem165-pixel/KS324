# Animal Sales Pro — CLAUDE.md

## Project Overview
Standalone single-file HTML app (`animal_sales/AnimalSales.html`) for managing animal sales, collections, customers, and budgeting. All data stored in `localStorage` key `AnimalSalesDB`. No backend, no build step.

## Git — Animal Sales Pro
- **Feature branch**: `claude/animal-sales-receipts-pofPs`
- **Always push to both**: `git push origin claude/animal-sales-receipts-pofPs` AND `git push origin claude/animal-sales-receipts-pofPs:main --force`

## Git — BRAINS (index.html)
- **Always push to**: `main` (this IS the DEV branch — GitHub Pages serves from here)
  ```
  git push origin HEAD:main --force
  ```
- **Always ALSO push to**: `brains-old-live` (so Kamran's existing GitHub bookmark always shows the latest `old/index.html`)
  ```
  git push origin HEAD:brains-old-live --force
  ```
- **When releasing DEV → LIVE** (copy index.html → old/index.html, commit, then push both as above)
- **Why `--force` on both**: Multiple sessions push to these branches; they can diverge between sessions. `--force` is correct and expected here.

---

# BRAINS — Complete Project Reference

## What is BRAINS
**Branch Risk Audit Investigation & Supervision** — a single-file HTML audit management system for Beaconhouse Group, Systems & Audit department. Developed by Kamran Saleem, Senior Manager Systems & Audit. Version: v02/2026. Build: 27-Aug-2026.

## Project Goal
Go fully live/online for all auditors, supervisors, and administrator. Auditors use the Beaconhouse intranet. The system uses GitHub for session storage and Google Drive for annexure files.

## Two-Version Strategy (CRITICAL — read every session)

| | LIVE | DEV |
|---|---|---|
| File | `old/index.html` | `index.html` |
| Badge | 🟢 LIVE (green) | 🟡 DEV (amber) |
| Hosted on | Beaconhouse intranet (`beams.beaconhouse.edu.pk`) | GitHub Pages |
| URL | Intranet URL — internal only | `https://kasaleem165-pixel.github.io/KS324/` |
| Users | All auditors & supervisors (production) | Kamran + auditors during DEV rollout |
| Update method | Download `old/index.html` from GitHub → upload to intranet server | Auto on push — just refresh browser |
| Changes allowed | **Bug fixes only** | All new features + improvements |

### Future Plan (DO NOT act on this until Kamran explicitly says so)
- Kamran plans to eventually retire LIVE (intranet) once BRAINS DEV is fully launched and stable
- Until Kamran explicitly says "stop maintaining Old Live", treat LIVE as active production — keep updating it for bugs
- Do NOT assume retirement has happened — always maintain both files according to the amendment rule below

### Amendment Rule (NEVER violate)

#### Determine which file to work on FIRST — read Kamran's instruction carefully each session:
- If Kamran says he is working on **BRAINS Old Live** (`old/index.html`): make the change there, then ALSO apply to DEV (`index.html`) — new features go to DEV too, bug fixes go to both
- If Kamran says he is working on **BRAINS Dev** (`index.html`): make the change in DEV only, UNLESS it is a bug that also affects LIVE — then fix both
- If Kamran does not specify: **ask before proceeding** — never assume which file

#### The rules:
- **Bug** (something broken for auditors NOW) → fix in **BOTH** files
- **New feature / improvement started on LIVE** → apply to LIVE first, then also apply to DEV
- **New feature / improvement started on DEV** → DEV only, do NOT touch LIVE
- **When DEV is ready for release** → copy `index.html` → `old/index.html` → Kamran uploads to intranet

#### ⛔ HARD STOP — Before touching ANY file (added after session violation Nov 2026)

**The one check that overrides everything:**

> What did Kamran say at the start of this session — LIVE or DEV?

- Kamran said **LIVE** → work in `old/index.html`. Apply to DEV only if the exact same bug exists there too. **Never touch DEV for anything that does not exist in LIVE.**
- Kamran said **DEV** → work in `index.html`. Touch LIVE only if it is a bug that also affects LIVE.
- Kamran did not say → **ask before writing a single line of code.**

That is the only check needed. Kamran always states which BRAINS he is working on. Read that statement, follow it, do nothing beyond it.

#### Recommending changes in the other BRAINS

If Claude notices the same issue (or a related improvement) in the other BRAINS while working on the declared one:
- **Do the work in the declared BRAINS first and complete it fully.**
- Then **mention it as a recommendation** — e.g. "I also see this in DEV — should I apply it there too?"
- **Wait for Kamran's answer before touching the other file.** Never apply it silently.

## Infrastructure & Services

### 1. GitHub — App Files
- **Repo**: `kasaleem165-pixel/KS324`
- **GitHub Pages**: `https://kasaleem165-pixel.github.io/KS324/` — serves `index.html` (DEV) online, auto-updates on push
- **App files**: `index.html` (DEV), `old/index.html` (LIVE)

### 2. GitHub — Session Storage
- **Repo**: `kasaleem165-pixel/brains-sessions` (private)
- **Purpose**: Stores all audit session JSON files for cloud sync
- **Session path format**: `sessions/{auditor-name}/{BRCODE_BranchName}.json`
  - Example: `sessions/khurram-saleem/BR001_Main-Branch.json`
- **User list**: `sessions/_system/users.json`
- **PAT**: Stored securely by Kamran — never store in this file (GitHub blocks as secret)
- **PAT type**: Fine-grained personal access token
- **PAT permissions**: `brains-sessions` repo only, Contents → Read and write
- **PAT expiry**: 1 year from creation — Kamran must regenerate when expired

### 3. Google Drive — Annexure Files
- **Purpose**: Stores annexure files attached by auditors during audit
- **Folder structure**: `BRAINS-Annexures / {year} / {region} / {branchFolder} / {fileType}`
  - `{year}` — from `rper_from` header field (audit period start date), falls back to current calendar year
  - `{region}` — from `brregion` header field (auto-filled by Branch Picker from BSS_BRANCHES); falls back to direct BSS_BRANCHES lookup by brcode; final fallback `'Unknown-Region'`
  - `{branchFolder}` — `_csBranchFolder()` slug (brcode_brname)
  - `{fileType}` — `Photos` / `Scanned-Documents` / `Schedules`
  - Old files in existing flat folders are untouched (Option 1 — no migration)
- **Google Cloud Client ID**: `22287998975-hb9nqe71q43jtv7j0g0ctkiksomdv84j.apps.googleusercontent.com`
- **Status**: ✅ Working — folders being created correctly, verified by Kamran
- **Requirement**: HTTPS only — works on intranet and GitHub Pages, NOT on local `file://`
- **Fallback**: Auditor can paste a Google Drive link manually if auto-upload fails

### 4. Beaconhouse Intranet
- **URL**: `beams.beaconhouse.edu.pk` (example — actual URL known to Kamran)
- **Hosts**: `old/index.html` — the LIVE production version
- **Users**: All auditors and supervisors access BRAINS from here
- **Update process**: Kamran downloads `old/index.html` from GitHub → uploads to intranet server → all users get it on next browser refresh (no action needed from auditors)

## How Everything Connects
```
AUDITOR (on intranet):
  Opens beams.beaconhouse.edu.pk → old/index.html (LIVE 🟢)
  → logs in with username + password
  → works on audit report
  → session auto-saves every few minutes → brains-sessions repo (GitHub)
  → attaches annexures → uploaded to Google Drive (BRAINS-Annexures)
  → sends report for review → notification goes to supervisor's dashboard

SUPERVISOR (on intranet):
  Opens same intranet URL → old/index.html (LIVE 🟢)
  → logs in → Supervisor Dashboard opens automatically
  → sees pending reviews from auditors in their region
  → reviews report → records decision + comments
  → auditor gets notification + can load response

KAMRAN (Admin — testing on GitHub Pages):
  Opens kasaleem165-pixel.github.io/KS324/ → index.html (DEV 🟡)
  → logs in with admin password (username blank) → Admin Panel opens automatically
  → manages users, cloud settings, setup links
  → tests new features before releasing to intranet
```

## User Roles & Login
- **One URL for everyone** — role is determined by credentials alone, not URL
- **Administrator** (Kamran): username blank + admin password → Admin Panel opens automatically (DEV only)
- **RO Supervisor**: username + personal password → Supervisor Dashboard opens automatically
- **HO Supervisor**: username + personal password → Supervisor Dashboard opens automatically
- **Auditor**: username + personal password → Audit screen opens
- **Viewer**: read-only access, no edit/submit buttons
- **Named users**: managed in Admin Panel → Users tab, stored in `brains-sessions/sessions/_system/users.json`
- **Shared/legacy passwords** (username left blank): Auditor `S&A-BA2026` · RO Sup `RO@S&A2026` · HO Sup `HOSuper@2026` · Viewer `Br@insTest#2026`
- **`?mode=admin` / `?mode=supervisor`**: still work as cosmetic hints but no longer required

## Cloud Sync — Daily Workflow
```
Each auditor (one-time setup per computer):
  Cloud → Cloud Settings → enter GitHub Owner, Repo, Token, Name → Test → Save

Daily use:
  Open BRAINS → Cloud → Browse Cloud Sessions → Load last session
  Work on audit
  Cloud → Save to Cloud (regularly, like saving a Word doc)
  Before closing browser → Save to Cloud one final time
```

## Admin Panel — Cloud Settings Fields
| Field | Value |
|---|---|
| GitHub Owner | `kasaleem165-pixel` |
| Repository | `brains-sessions` |
| Access Token | PAT (Kamran shares via trusted channel) |
| Your Name | Auditor's own name (e.g. Khurram Saleem) |
| Google Drive Client ID | `22287998975-hb9nqe71q43jtv7j0g0ctkiksomdv84j.apps.googleusercontent.com` |

## Features — Verified Status (Oct 2026)

### ✅ Working in LIVE (intranet — old/index.html)
- Audit report creation (observations, evidence, custom observations, draft editing)
- Annexures with Google Drive upload — folders creating correctly ✅ verified
- Cloud sync — session save/load from GitHub ✅ verified
- Co-work status & cross-auditor alerts ✅ verified
- Supervisor review workflow (send → notify → review → respond)
- RO/HO response file (export + direct open)
- Collapsible observation summary index at top of reports
- Obs ↔ Annexure two-way clickable navigation
- Sortable tables across all report views
- Offline/local mode (localStorage fallback)
- Import/Export session files (.json)
- Print / PDF from browser

### ✅ Working in DEV only (GitHub Pages — index.html)
- Admin Panel with 7 tabs ✅ tested by Kamran (originally 4; expanded to 7)
- User Management — add/edit/delete named users ✅ tested (2 auditors + 1 supervisor created)
- Single-URL role-based login (no ?mode= needed) ✅ tested
- Setup Links tab — one-click URL to auto-configure auditor Cloud Settings
- System tab — version info, change admin password
- LIVE/DEV version badges on login screen and footer
- Formula Settings tab — all planning score, sensitivity, complexity formula parameters configurable
- Branches tab — admin manages branch list (225 branches), syncs to cloud via `sessions/_system/branches.json`
- Branch Picker — full-screen overlay after auditor login; searchable list of all branches, pre-fills header fields, checks cloud for existing sessions, supports loading partner's session directly
- Branch Switcher — File › Switch Branch: **IN PROGRESS** section (active branches) + **PAST REPORTS** section (all issued reports, all years, read-only view)
- Cloud Activity Log — 13-event audit trail; local queue flushed to per-auditor cloud files every 10 minutes; Admin Panel Activity Log tab shows merged log for all auditors with filter and CSV export

### ⏳ Pending
- Full supervisor review cycle end-to-end test on live intranet
- Release DEV features to LIVE (when Kamran approves DEV is ready)

## Admin Panel Tabs (DEV — index.html only)
1. **Users** — Add/Edit/Delete auditors and supervisors (role, region, password)
2. **Cloud Setup** — GitHub token, owner, repo name, Google Drive Client ID
3. **Setup Links** — Generate one-click URL that auto-fills Cloud Settings on any computer
4. **System** — BRAINS version info, change administrator password
5. **Formula Settings** — Planning score weights, sensitivity rating weights, complexity default, suggestion thresholds
6. **Branches** — Add/edit/delete branches; sync to `sessions/_system/branches.json`; load built-in 225 branches
7. **Activity Log** — View merged audit trail for all auditors; filter by event/auditor/date; export CSV; load from cloud

## Setup Link Flow (for new auditors)
1. Admin opens Admin Panel → Setup Links → Generate → Copy URL
2. Admin sends URL to auditor via WhatsApp or email (URL contains GitHub token — share privately)
3. Auditor opens BRAINS, pastes URL in address bar, presses Enter
4. BRAINS shows "Cloud Settings configured automatically!" → auditor logs in normally
5. Cloud sync ready — no manual setup needed

## RBAF Rule — Observations (MANDATORY)

Whenever a new observation is added to `DB.observations`, or the title/text/keywords of an existing observation are edited:

1. **Immediately check its RBAF keyword coverage** as part of the same change
2. Run the observation's keywords against all `SRR_*` mappings (around line 11268 in both files)
3. Confirm it maps to the **correct** risk register — not just any match, the right one
4. If no match exists or the match is wrong, **fix the `SRR_*` keyword list in the same commit** — never leave an observation with a missing or incorrect RBAF assignment
5. Apply to **both LIVE and DEV** whenever observations are touched

**Quick test** (Python):
```python
# Check keyword match for a new obs against SRR_* kw lists
# See session Dec 2026 for the test script pattern
```

---

## ES5-Only Rule (CRITICAL — all code changes)
- **No arrow functions** (`=>`) — use `function(){}` instead
- **No `const`/`let`** — use `var` only
- **No template literals** (backticks) — use `'string'+'concat'` instead
- **No destructuring, spread operators, classes** — plain ES5 only
- **Validate after every change** (both files if bug fix)

## Syntax Validation Commands
```bash
# DEV (index.html)
sed -n '/<script>/,/<\/script>/p' /home/user/KS324/index.html | grep -v "<script>\|<\/script>" > /tmp/e.js && node --check /tmp/e.js && echo OK

# LIVE (old/index.html)
sed -n '/<script>/,/<\/script>/p' /home/user/KS324/old/index.html | grep -v "<script>\|<\/script>" > /tmp/e2.js && node --check /tmp/e2.js && echo OK
```

## Key Technical Functions
| Function | Purpose |
|---|---|
| `_csGetCfg()` | Returns Cloud Settings config object from localStorage |
| `_CS_CFG_KEY` | localStorage key for cloud settings |
| `_csB64Dec()` | Base64 decode for GitHub API responses |
| `showAdminPanel()` | Opens the 7-tab Admin Panel overlay (DEV only) |
| `_supShowDashboard()` | Opens Supervisor Dashboard |
| `_pwGrantAccess(userObj)` | Called after successful login — routes to correct panel by role |
| `saveDraftResponses()` | Generates RO/HO response HTML file |
| `buildAnnexHtml()` | Builds annexure section with back-links to observations |
| `obsHtml(o, num, anchorId)` | Renders one observation with optional anchor ID |
| `_gdIsConfigured()` | Returns true if Google Drive Client ID is set |
| `_gdGetToken(cb)` | Gets Google OAuth token for Drive upload |
| `_startRestore()` | Called after login — restores last session from localStorage/cloud |

## Troubleshooting Reference
| Problem | Solution |
|---|---|
| Cloud button stays grey after saving settings | Click Test Connection — check token and repo name for typos |
| "403 Forbidden" on Save | PAT may have expired — Kamran regenerates and reshares |
| "404 Not Found" on Browse | Repo name or owner incorrect in Cloud Settings |
| Google Drive upload fails | Check HTTPS (not file://), check Client ID in Cloud Settings |
| Admin Panel not opening after login | Ensure using DEV version (index.html), hard-refresh with Ctrl+Shift+R |
| Supervisor sees no pending reviews | Auditor must have clicked "Send to RO Supervisor" first |

## What To Do At Start of Every Session
1. This CLAUDE.md is read automatically — no need to ask Kamran for context
2. Confirm which file is being worked on (LIVE = `old/index.html` / DEV = `index.html`)
3. Apply amendment rule strictly — new features in DEV only
4. After any code change — run syntax validation on the changed file(s)
5. Always push to both feature branch AND main with `--force`

## Debugging Rule — Data Layer First (added Dec 2026 after obsOrder/RO Copy number bug)

Before touching ANY output or rendering function (generateReviewerHtml, downloadSoftCopy, getObsReportLabels, renderRpt, generateIssuedReport, etc.), ask ONE question first:

> **Where does the data that feeds this output come from, and is THAT data correct?**

The obsOrder/RO Copy number bug was wasted over multiple sessions because fixes were applied to output functions while the data source (`_obsOrderSync()` leaving obs in the wrong section) was never read. The root cause was a 15-line function that was findable on day one.

**Mandatory check before fixing any numbering, ordering, or labelling bug:**
1. Read `_obsOrderSync()` — does it correctly keep `obsOrder.repeated` and `obsOrder.new` in sync with `obsTypeMap`? Could it leave stale data?
2. Read `getObsReportLabels()` — does it correctly skip sections that have no selected obs?
3. Only after confirming the data is correct, look at the output function.

**Key invariant to verify (obsOrder integrity):**
- Every ID in `obsOrder.repeated` must have `obsTypeMap[id] === 'Repeated'` AND `selIds[id] === true`
- Every ID in `obsOrder.new` must have `obsTypeMap[id] !== 'Repeated'` AND `selIds[id] === true`
- If this invariant is violated, `_obsOrderSync()` is the place to fix it — not the rendering functions

**When a user says "output A is correct but output B is wrong for the same session":**
- This always means a timing issue — something runs BETWEEN generating A and generating B
- Identify what runs in between (usually `renderRpt()` → `_obsOrderSync()`)
- Read that function immediately — do not start fixing B's rendering code

## Validation Protocol (MANDATORY — run after EVERY change before reporting done)

This protocol was added after a session where I missed bugs in adjacent code during sanity checks. Follow it without exception.

### Step 1 — Read the entire changed function
- Do not check only the lines that were edited
- Read the COMPLETE function from its opening `function` keyword to its closing `}`
- Note every variable the function reads, sets, clears, or overwrites

### Step 2 — Check all adjacent code (10–20 lines above and below the change)
- If anything is being cleared or reset near the change, ask: is that correct? does it interact with the fix?
- Look for arrays being set to `[]`, objects set to `{}`, or maps being rebuilt — these are high-risk

### Step 3 — Trace downstream effects
For any function that was changed, ask: what functions call this, and what do they do with the result?
Key downstream functions to check for BRAINS:
- `renderRpt()` — uses `obsOrder`, `obsById`, `obsTypeMap`, `selIds`, `obsNotesMap`, `obsEdits`
- `buildAnalysisHtml()` — uses `all = _getSelObs(selIds).concat(cuObs)`, `sensitivityMap`, `cosoMap`
- `getObsReportLabels()` — uses `obsOrder` exclusively for numbering
- `_obsOrderSync()` — rebuilds `obsOrder` based on `selIds` and `obsTypeMap`
- `captureSession()` / `restoreSession()` — saves/restores all in-memory maps
- `_getSelObs()` — merges active bank + retired obs; retired always takes priority

### Step 4 — Check all critical in-memory maps for unintended side effects
Any change near these maps requires explicitly confirming each one is correct after the fix:

| Map | Stores | Risk if wrong |
|---|---|---|
| `selIds` | `{obsId: true}` — which obs are selected | Wrong obs in report |
| `obsOrder` | `{repeated:[], new:[]}` — user's custom sequence | Wrong order, duplicates |
| `obsTypeMap` | `{obsId: 'New'/'Repeated'}` — per-report classification | Wrong New/Repeated labelling |
| `obsNotesMap` | `{obsId: text}` — branch-specific notes/tables | Missing tables in report |
| `obsEdits` | `{obsId: {observation, recommendation}}` — auditor's text edits | Text reverting to bank default |
| `annexMap` | `{obsId: annexLetter}` — linked annexures | Missing annexure references |
| `sensitivityMap` | `{obsId: level}` — sensitivity rating | Wrong sensitivity matrix |
| `customs` | Array of custom/orphaned observations | Duplicate obs if retired obs added here |
| `_retiredObs` | Hardcoded array of 15 deleted obs | Must be checked in orphan recovery |

### Step 5 — Retired observations checklist
Whenever a function touches `selIds`, `customs`, or iterates obs lists, verify:
- Are retired obs (`_retiredObs`) handled correctly? They are NOT in `DB.observations`
- Does any orphan recovery or fallback logic check `_retiredObs` before treating an ID as missing?
- Does `_getSelObs()` correctly return retired obs without duplicating them?

Retired obs IDs (15 total): `OBS_005, OBS_021, OBS_035, OBS_050, OBS_059, OBS_060, OBS_069, OBS_070, OBS_135, OBS_136, OBS_142, OBS_175, OBS_194, OBS_270, OBS_273`

### Step 6 — Run syntax validation on both files (if bug fix)
```bash
sed -n '/<script>/,/<\/script>/p' /home/user/KS324/index.html | grep -v "<script>\|<\/script>" > /tmp/e.js && node --check /tmp/e.js && echo OK_DEV
sed -n '/<script>/,/<\/script>/p' /home/user/KS324/old/index.html | grep -v "<script>\|<\/script>" > /tmp/e2.js && node --check /tmp/e2.js && echo OK_LIVE
```

### Step 7 — Report what was checked
When telling Kamran "sanity check done", explicitly state:
- Which function(s) were read in full
- Which adjacent lines were reviewed
- Which in-memory maps were confirmed unaffected
- Result of syntax validation

### Step 8A — Guard conditions must not rely on fields that get overwritten (added Dec 2026)

**The lesson**: A guard condition that checks a field on a cloud-stored JSON record is only reliable if that field is guaranteed to survive every write to that file. Before shipping any feature whose UI trigger depends on a field being present in a cloud file, ask:

> **Can any other function overwrite this file without preserving that field?**

If yes, do NOT use that field as the trigger. Use a more robust signal — such as checking whether a sibling file exists, or whether the field is written to a SEPARATE file that nothing else touches.

**The concrete failure (Dec 2026 — HO panel)**:
- `hoReviewedAt` was stamped into `{reviewKey}.json` when HO submitted
- `_needHOFetch` checked `rvData.hoReviewedAt` to decide whether to fetch `{reviewKey}_ho.json`
- `_doSubmit` (called when RO submits their own review) overwrote `{reviewKey}.json` without preserving `hoReviewedAt`
- Result: HO panel never appeared for RO after their first submit, even though `{reviewKey}_ho.json` was present on GitHub
- Fix: removed the `hoReviewedAt` check entirely — now always attempts to fetch `{reviewKey}_ho.json` for RO; panel renders if file exists, skipped silently if not

**Rule**: When a sanity check identifies "field X is cleared when function Y runs", that is a bug in the guard condition — not acceptable behaviour. Fix the guard before shipping.

### Step 8 — File-generating features: mandatory round-trip test

This step was added after the Save Draft bug (Nov 2026) where only the first save was tested. The second save — what real auditees actually do — was never checked, causing duplicate `bhs-resp-data` scripts and lost responses.

Any feature that **generates a file for use outside BRAINS** (Auditee Copy, response files, export files, follow-up files) must pass ALL of the following before being marked done:

| # | Test | What to verify |
|---|---|---|
| 1 | **Generate** | File is produced without errors |
| 2 | **Open fresh** | Open the file as if on a new machine (clear localStorage or use a private window) — all data appears correctly |
| 3 | **Edit and save once** | Make a change, save → verify the saved file contains the change |
| 4 | **Save a second time** (repeat-save test) | Save again without closing the file → verify the second save still contains all data, no data from the first save is lost or duplicated |
| 5 | **Load back into BRAINS** | Use the Load function to import the file → verify BRAINS shows all data correctly — text, attachments, order, every field |
| 6 | **Multi-auditee chain** (where applicable) | If the file can be forwarded to a second person, simulate: Person A fills partly → saves → Person B opens → fills rest → saves → auditor loads → verify both sets of responses are present |

**The rule**: never mark a file-generating feature complete after testing only the first use. Always test the second save and the full round-trip back into BRAINS.

**If any step raises doubt — STOP and ask Kamran before proceeding.**

## Database Structure
```javascript
DB = {
  animals:  [],   // {code, purchase_date, description, age_type, weight_final, admin_charges(=0), photos[], status, assigned_customer}
  customers:[],   // {id, name, phone, address, admin_charges(=0)}
  sales:    [],   // {receipt_no, animal_code, customer_id, sale_date, weight_at_sale, rate_per_kg, admin_charges(=0), carriage_charges, amount, is_lumpsum, location, notes}
  payments: [],   // {receipt_no, customer_id, pay_date, type, bank_name, sender_name, place, amount, discount, notes}
  banks:    [],   // {id, name, account_title, account_no}
  budget:   [],   // {id, date, animal_code, animal_age, animal_weight, customer_id, is_lumpsum, weight_at_entry, rate_per_kg, admin_charges, carriage_charges, amount, notes}
  settings: {}    // {rate_per_kg, admin_charges(=0), num_persons, locationList[], _migrationFlags...}
}
```

## Key Financial Rules
- **Sale Amount formula**: `amount = (weight × rate) + carriage + admin`  (or `lumpAmt + carriage + admin` for lump sum)
- **Sale Price (sp)** derived back from amount: `is_lumpsum ? (amount - carriage - admin) : weight × rate`
- **Admin charges are currently zero** everywhere (migration `_adminZero2026` zeroed all records and defaults)
- **Balance**: `amount - payments_received - discount`

## Amount / Sale Price pattern used throughout
```javascript
const sp = s.is_lumpsum
  ? (s.amount - (s.carriage_charges||0) - (s.admin_charges||0))
  : s.weight_at_sale * s.rate_per_kg;
```

## Navigation & Pages
- `show(p)` navigates pages, saves `_prevPage` for `goBack()`
- Pages: `dashboard`, `animals`, `customers`, `sale`, `reports`, `budgeting`, `settings`
- Nav bar: Dashboard · Animals · Customers · Budgeting · Reports · Settings
- Dashboard quick-actions (in order): Add Animal · Add Customer · New Sale · Record Collection · Budgeting · Reports

## Key Functions

### Rendering
| Function | What it renders |
|---|---|
| `renderDashboard()` | Summary stats + recent sales table |
| `renderAnimals()` | Animals list (available stock / all / sold view) |
| `renderCustomers()` | All customers with Animals count, Carriage, Admin, Total Sales, Received, Discount, Balance |
| `renderSales()` | All Sales report (Reports tab) |
| `renderSaleLedger()` | Sale Ledger grouped by customer with 17-column table |
| `renderPayments()` | Sales Collection with per-customer summary |
| `renderInlineLedger()` | Customer Ledger (sortable sales + payments) |
| `renderBudgeting()` | Budget entry form + Budget Records + Cost Estimation |
| `renderBudgetRecords()` | Budget records table with Sale Price/Carriage/Admin/Total summary |
| `renderLocationReport()` | Location Report |
| `renderWacchaReport()` | Sale Price Report |
| `renderBankwiseReport()` | Bank-wise Collection |
| `renderSenderwiseReport()` | Sender-wise Collection |

### Sale Entry / Edit
| Function | Purpose |
|---|---|
| `recordSale()` | Save new sale from New Sale page |
| `submitSaleForm()` | Dispatcher: calls `saveSalePageEdit` or `recordSale` |
| `openSaleEdit(rno)` | Open pre-filled **editsale-overlay** modal for editing |
| `saveSaleEdit()` | Save from edit modal (confirm popup first) |
| `calcSaleTotal()` | Live total calculation on New Sale form (includes admin) |
| `esCalc()` | Live total calculation on Edit Sale modal (includes admin) |

### Animal / Customer Edit
| Function | Purpose |
|---|---|
| `openAnimalEdit(code)` | Open pre-filled **editanimal-overlay** modal |
| `saveAnimalEdit()` | Save animal changes (confirm popup first) |
| `deleteAnimal(code)` | Delete with strong warning |
| `openCustomerEdit(cid)` | Open pre-filled **editcustomer-overlay** modal |
| `deleteSale(rno)` | Delete sale with confirmation |

### Budget
| Function | Purpose |
|---|---|
| `bgToggleMode()` | Toggle Weight×Rate / Lump Sum (hides/shows rows including `bg-carriage-row`) |
| `bgCalc()` | Live total calc for budget form (includes admin) |
| `addBudgetEntry()` | Save to `DB.budget[]` only — zero impact on sales |
| `clearBudgetForm()` | Reset all budget form fields |

### Utilities
| Function | Purpose |
|---|---|
| `custTotals(cid)` | Returns `{ts, tc, ta, tp, td, balance}` — aggregated from sales/payments |
| `cName(cid)` | Customer name by id |
| `aType(code)` | Animal age_type by code |
| `Rs(n)` | Format rupees |
| `fmtD(date)` | Format date |
| `fmtN(n,d)` | Format number |
| `th(label, tbl, col)` | Sortable `<th>` element |
| `sortToggle(tbl,col)` | Toggle sort state + re-render |
| `sortArr(arr,col,dir)` | Sort array |
| `save()` | Persist DB to localStorage |
| `load()` | Load DB + run all migrations |
| `flash(id, msg, type)` | Show flash message |
| `show(p)` / `goBack()` | Page navigation |

## SORT Object
```javascript
const SORT = {
  animals:{col:'code',dir:'asc'},
  customers:{col:'name',dir:'asc'},
  sales:{col:'receipt_no',dir:'desc'},
  payments:{col:'receipt_no',dir:'desc'},
  stock:{col:'code',dir:'asc'},
  locrpt:{col:'location',dir:'asc'},
  wacchart:{col:'sale_date',dir:'desc'},
  saleledger:{col:'receipt_no',dir:'asc'},
  custledger_s:{col:'receipt_no',dir:'asc'},
  custledger_p:{col:'pay_date',dir:'asc'}
};
```

## Migration Pattern
All one-time data fixes live in `load()` behind a settings flag:
```javascript
if(!DB.settings._flagName){
  // ...fix data...
  DB.settings._flagName = true;
}
```
Applied migrations (in order): `_tc20260526`, `_tc20260526b`, `_tc4000`, `_adminInAmount2026`, `_adminZero2026`, `_loc20260527`

## Modals / Overlays
| ID | Purpose |
|---|---|
| `editsale-overlay` | Edit existing sale (all fields including admin charges) |
| `editanimal-overlay` | Edit animal details |
| `editcustomer-overlay` | Edit customer details |
| `editpayment-overlay` (Edit Collection) | Edit collection/payment record |
| `receipt-overlay` | View/print sale invoice |
| `ledger-overlay` | Customer ledger popup |
| `dashdetail-overlay` | Dashboard detail popup |
| `photozoom-overlay` | Full-size animal photo |

## Reports Tab Sub-tabs
All Sales · Sale Ledger · Sales Collection · Customer Ledger · Location Report · Sale Price Report · Bank-wise Collection · Sender-wise Collection

## All Sales Screen columns (17 total in Sale Ledger)
S# · Photo · Invoice No · Date · Animal · Age · Wt(kg) · Rate/kg · Sale Price · Carriage · Admin · Total Sale · Customer · Received · Discount · Balance · Actions

## All Customers Screen columns (12 total)
S# · Name · Phone · Address · **Animals** · Carriage · Admin · Total Sales · Received · Discount · Balance · Actions

## Budget Entry Form
Replica of New Sale form. Fields: Animal Code (optional, ＋New button) · Customer dropdown (＋New button) · Budget Date · Entry Mode toggle (Weight×Rate / Lump Sum) · Weight · Rate · Admin Charges · Carriage/Transport · Base Amount (calc) · Total Amount (calc) · Notes.
Data stored in `DB.budget[]` only — never touches sales, animals, or payments.

## Excel Exports
| Button | Function | Key notes |
|---|---|---|
| Customers | `exportCustomersExcel()` | Uses `custTotals()`, includes Animals count |
| All Sales | `exportSalesExcel()` | sp uses lumpsum-aware formula, includes Admin column |
| Sale Ledger | `exportSaleLedgerExcel()` | sp lumpsum-aware, includes Admin column, subtotal rows per customer |
| Animals | `exportAnimalsExcel()` | From `animalComputedList()` |
| Stock | `exportStockExcel()` | Available animals only |
| Payments | `exportPaymentsExcel()` | All collection records |
| Budget | `exportBudgetExcel()` | From `animalComputedList()` cost estimates |

## Important Notes
- **Admin charges = 0 everywhere** — do not re-introduce non-zero defaults
- Sale Price shown on invoices/reports = `w×r` (weight mode) or `amount - carriage - admin` (lump sum)
- `custTotals()` returns `tc` (total carriage) and `ta` (total admin) aggregated from `DB.sales`, NOT from `c.admin_charges`
- Customer header rows in Sale Ledger use `onclick="void(0)"` + `user-select:none` to prevent unreadable highlight on click
- `bg-carriage-row` (budget carriage field) must stay in `bgToggleMode()` hide-list to avoid duplicate carriage in lump sum mode

## Branch Complexity Calculator (Excel)
- **File**: `BRAINS_Branch_Complexity_Calculator.xlsx` (in repo root)
- **Repo path**: `/BRAINS_Branch_Complexity_Calculator.xlsx`
- **Raw download URL**: `https://raw.githubusercontent.com/kasaleem165-pixel/KS324/main/BRAINS_Branch_Complexity_Calculator.xlsx`
- **In-app download**: RA screen shows a download button linking to the raw URL above — auditors click it before starting an audit to get the latest copy
- **Sheet protection password**: `brains2026`
- **Unlocked cells**: Branch Name/Code/Region/Year (C5–C8), 4 score inputs (C12,C14,C16,C18), Signature rows, Comments box
- **To unlock for editing**: Review → Unprotect Sheet → enter `brains2026`
- **Tabs**: Branch Calculator (navy) · Scoring Criteria (gold) · Audit Report (green)

## Final Issuance Report — Format Reference

**Source file**: `Audit_Report_51_FCC_Lahore_3.html` (Report No. 206-LMA, 51 FCC Campus, Lahore — shared by Kamran Nov 2026 as the agreed standard format)

This is the agreed format for the final audit issuance report that BRAINS must generate. Every future session must use this as the reference when building or improving the report generation feature.

### Color Palette (CSS variables)
```css
--primary: #1a3557   /* dark navy */
--accent:  #c8960c   /* gold */
--high:    #c0392b   /* red — High risk */
--mh:      #e67e22   /* orange — Medium-High */
--lm:      #2980b9   /* blue — Low-Medium */
--low:     #27ae60   /* green — Low risk */
--bg:      #f4f6f9
--card:    #fff
--border:  #dde2ea
--text:    #2c3e50
--muted:   #7f8c8d
```

### Page Structure (top to bottom)

#### 1. Sticky Top Nav
- Left: "Beaconhouse **Systems & Audit**" brand
- Right links: Synopsis · Background · Repeated · New Findings · Annexures

#### 2. Cover Section
- Badge pill: "Confidential | Internal Audit" (gold)
- Title: "Audit Report — [Branch Name]" with sub-line "Report No. [XXX-CODE] | Systems & Audit Department"
- "⚠ Confidential & Proprietary Document" warning bar (gold border)
- Meta grid (auto-fit, 2–4 columns): Branch · Region · Audit Visit (date range) · Period Covered · Branch Head · Branch Accountant · Audit Type · Report Date

#### 3. Management Synopsis & Executive Dashboard (id="synopsis")
- Intro paragraph explaining how to use the interactive features
- **KPI tiles row** (6 clickable tiles, open filter modal):
  - High Risk (red) · Medium-High (orange) · Low-Medium (blue) · Low (green) · Total Unresolved (navy) · Resolved This Cycle (green)
- **Observation Resolution Summary table** (columns: Referred To | Last Audit Total | Resolved | Unresolved | New Obs. | New Resolved | New Unresolved | Total Unresolved) — rows for Regional Office and Branch Head, plus total row
- **HIGH RISK alert box** (red background) — links to all High risk observations
- **E. Analysis of Observations & Controls (COSO Framework)** — brief text + 4 risk tier badges
- **F. Sensitivity Matrix** — 3×3 table (Impact: High/Medium/Low × Likelihood: High/Medium/Low) with color-coded cells showing risk level and observation numbers
- **Synopsis Table — Section 1 (Repeated Observations)**
  - Columns: # · Observation (title + category sub-line) · Risk badge · Ref. (BH/RO) · Detail button
  - Each row expandable inline (▼ Detail button): shows Finding, Recommendation, Auditee Response, [RO Response], [Audit View], [Action Taken] boxes + "📄 View as Written in Report" button
- **Synopsis Table — Section 2 (New Observations)** — same structure

#### 4. Section 1 — Repeated (Unresolved) Observations (id="repeated-obs")
- Section title heading
- Category sub-headers (e.g., "Branch Imprest, Payments & Accounts")
- Each observation as a **card** (`.obs-block`):
  - Header row: obs-num badge (e.g., "1.1") + obs-title + risk badge
  - Meta tags: Category · "Referred To: BH/RO" · "Last Audit Ref: [num]"
  - **Finding box** (gold left-border, yellow bg) — always visible (not accordion)
  - **Recommendation** — accordion (collapsed by default)
  - **Auditee Response** — accordion
  - **RO Response** — accordion (only if Referred To: RO)
  - **Audit View** — accordion (orange left-border) — auditor's view on RO response
  - **Action Taken box** (green, bold) — shown only if observation resolved
  - "↑ Back to Synopsis" link (bottom of card)

#### 5. Section 2 — New Observations (id="new-obs")
- Same card structure as Section 1
- High risk cards have `border-top: 3px solid var(--high)` for visual prominence
- No "Last Audit Ref:" tag (these are new)

#### 6. Annexures (id="annexures")
- ann-table: Annexure letter | Description | Observation reference

#### 7. Footer
- Navy background, "Beaconhouse Systems & Audit" branding

### Interactive JavaScript Features
| Feature | How it works |
|---|---|
| KPI tile click | Opens modal filtered by risk level (or resolved/unresolved) — lists obs with Detail + View buttons |
| ▼ Detail button (synopsis) | Toggles inline detail-row beneath synopsis row |
| "View as Written in Report" | Opens modal with verbatim text from report (uses `VB` object) |
| Accordion toggles | Recommendation/Response sections in full obs cards |
| "Back to Synopsis" link | Scrolls back + highlights synopsis row in gold (`syn-highlight` class) |
| KPI back-banner | Floating bottom-right pill — appears when navigating from KPI modal to observation |
| Escape key | Closes any open modal |

### JavaScript Data Objects (embedded in `<script>` at bottom)
```javascript
OBS_INDEX = [{id:"1-1", num:"1.1", title:"...", cat:"...", risk:"mh", resolved:false}, ...]
VB = {"1-1": {title:"...", body:"<HTML verbatim text>"}, ...}
RISK_LABELS = {high:"High Risk", mh:"Medium-High", lm:"Low-Medium", low:"Low Risk"}
RISK_COLORS = {high:"var(--high)", mh:"var(--mh)", lm:"var(--lm)", low:"var(--low)"}
RISK_BG     = {high:"#fdecea", mh:"#fef3e2", lm:"#eaf4fb", low:"#e9f7ef"}
```

### Key CSS Classes
| Class | Purpose |
|---|---|
| `.kpi` + `.red/.org/.blu/.grn` | KPI stat tiles |
| `.kpi-btn` | Makes KPI tile clickable (hover lift effect) |
| `.syn-table` | Synopsis table (navy header, hover rows) |
| `.det-btn` | Dark navy pill button — expands inline detail |
| `.detail-row` / `.detail-panel` | Inline expanded row in synopsis |
| `.ibox.ifind/.irec/.iresp/.iview/.iaction` | Colour-coded info boxes in detail panel |
| `.obs-block` | Full observation card wrapper (scroll anchor) |
| `.obs-header` / `.obs-num` / `.obs-title` | Observation card header elements |
| `.obs-meta .tag` | Small grey metadata tags |
| `.finding-box` | Always-visible finding box (gold left-border) |
| `.view-box` | Audit View box (orange left-border) |
| `.action-box` | Action Taken box (green, bold) |
| `.accordion` / `.acc-toggle` / `.acc-body` | Collapsible sections |
| `.back-link` | "↑ Back to Synopsis" pill link |
| `.cat-header` | Navy-left-border category divider |
| `.matrix` | Sensitivity matrix 3×3 table |
| `.syn-highlight` | Gold highlight on synopsis row (applied by JS on back-link click) |
| `.modal-overlay` / `.modal-box` | Verbatim report modal |
| `#kpi-back-banner` | Floating bottom-right return banner |

### Print behaviour
`@media print`: hides top nav, back-links, detail/view buttons; forces accordion bodies and detail rows to display.

---

## Stability Baseline — Supervisor Review System (Dec 2026)

> **Purpose**: This section is the security circle for the supervisor review workflow. Before touching ANY function listed here, read this section in full. Any change that breaks an invariant listed below is a regression — fix it before reporting done.

### Confirmed Working — Round 1 (Review Modal `_supBuildReviewModal`)

#### Summary row per obs (`_renderObsSection`)
| Element | Where rendered | Key variable |
|---|---|---|
| Obs number badge | Line ~31522 | `od.rptLabel` |
| Title (truncated) | Line ~31524 | `od.title` |
| "Auditor Amended" amber badge | Line ~31525 | `od.isAmended` |
| Communication trail badge (green=replied / amber=commented) | Line ~31526 | `od.audReply`, `od.prevObs` |
| **Sensitivity badge** (colour-coded) | Line ~31528 | `od.sensVal` from `_sdSens` |
| **COSO badge** (blue pill) | Line ~31529 | `od.cosoComp` from `_sdCoso` |
| A / Suggest / Reject buttons | Lines ~31531–31535 | `window._supObsDecisions` |
| Detail button | Line ~31538 | opens `_supShowObsDetail(od.idx)` |

#### Detail overlay per obs (`_supShowObsDetail`)
All of the following are confirmed present and must remain so:
- Sensitivity + COSO (labelled badges)
- Branch Head / Auditee Response (`od.bhResp` from `_sdBH`)
- RO Auditee Response (`od.roResp` from `_sdRO`)
- HO Auditee Response (`od.hoResp` from `_sdHO`)
- Annexure (linked from `_sdAnnexures` via `linkedObs` scan, fallback to `_sdAnnexMap`)
- Branch notes, supervisor previous comment, auditor reply trail

#### Amended filter (`_supToggleAmendedFilter` + `_supObsFilter`)
- `_supAmendFilterOn` = module-level boolean
- Each row wrapper has `data-amended="1|0"` attribute
- **CRITICAL**: `_supObsFilter` combines BOTH conditions with `&&`:
  ```javascript
  var match = (!q || key.indexOf(q) >= 0) && (!_supAmendFilterOn || isAmended);
  ```
  Breaking this `&&` causes non-amended rows to reappear when searching while filter is on.

#### Read-only guard
- `window._supReviewReadOnly` must be checked at the top of every write path
- `_supBulkApprove` has the guard: `if(window._supReviewReadOnly) return;`
- Never remove this guard or add a bulk-write path without it

#### `_supFindUndecided` — skip hidden rows
```javascript
var _frow = _fcard ? _fcard.closest('._sup-obs-row') : null;
if (_frow && _frow.style.display === 'none') continue;
```
Must stay — without it, "Find undecided" button does nothing when amended filter is on.

#### Per-obs A/S/R buttons always visible
- `var showFull = true;` — NEVER revert to `showFull = (existingDecision !== 'approved')`
- In `_supApplyDecision`: all three paths (approved / changes_requested / rejected) must set `obsCommentSection.style.display = 'block'`

---

### Confirmed Working — Round 2 (Auditor Replies Overlay `_supViewAuditorReply`)

#### Data fetched
1. `{reviewKey}_reply.json` → auditor's replies (`rd.replies`, `rd.repliedBy`, `rd.repliedAt`)
2. `{reviewKey}.json` → review data (`rvd`) with `obsDecisionComments`, `obsComments`, `supervisorComment`
3. `{reviewKey}.json → rvd.sessionPath` → full session JSON (`sd`) for obs lookup + all maps

#### Maps read from session (`sd`)
| Map | Variable | Used for |
|---|---|---|
| `sd.respBHMap` | `respBHLk` | Auditee (Branch Head) response per obs |
| `sd.annexMap` | `annexLk` | Annexure letter per obs |
| `sd.annexures` | `annexList` | Annexure description lookup |
| `sd.sensitivityMap` | `sensLk` | Sensitivity badge on obs header |
| `sd.cosoMap` | `cosoLk` | COSO badge on obs header |

#### Per-obs card layout (top → bottom)
1. Dark-green header: obs label + **sensitivity badge** + **COSO badge** + "Show Obs ▾" button
2. Collapsible: observation text + recommendation (hidden by default)
3. **Auditee Response** (blue box) — `respBHLk[id]`
4. **Annexure** (purple line) — `annexLk[id]` + description from `annexList`
5. **Your Comment (Round 1)** (yellow box) — `obsDecCmts[id] || obsComments[id]`
6. **Auditor's Reply** (green box) — `rd.replies[id]`

#### `_buildReplyOverlay` function signature (7 params — do not reduce)
```javascript
function _buildReplyOverlay(obsLk, ordIds, respBHLk, annexLk, annexList, sensLk, cosoLk)
```

#### Supervisor comment source — CRITICAL
```javascript
var obsDecCmts = rvd.obsDecisionComments || {};  // new modal system (Dec 2026+)
var obsComments = rvd.obsComments || {};          // legacy system
// ...
var supComment = isOverall ? supOverall : (obsDecCmts[id] || obsComments[id] || '');
```
**Never read only `obsComments`** — the redesigned review modal saves to `obsDecisionComments`. Reading only `obsComments` causes round-1 supervisor comments to be invisible in the overlay.

---

### Confirmed Working — HO Supervisor Review (`_supDoLoadSession` + `_supShowObsDetail`)

#### Two globals fetched for HO (both must be cleared in ALL catch paths)
| Global | Source file | Contents |
|---|---|---|
| `window._supRoRvDataForHO` | `{roBaseKey}.json` | RO's review data — `obsDecisionComments`, `obsComments`, `supervisorComment`, `status` |
| `window._supRoAudReplyForHO` | `{roBaseKey}_reply.json` | Auditor's replies to RO — `replies[obsId]`, `repliedBy`, `repliedAt` |

Both are set to `{}` in every outer catch path of `_supDoLoadSession`. Never clear one without clearing the other.

#### Clickable obs headers in HO top summary — idx map must use `obsList` directly
- The `id→idx` map is built at render time (`_rdcIdxMap`) from `obsList` (available throughout `_supBuildReviewModal`)
- **Never** build it from `window._supReviewObs` — that array is populated at line 31436, which is AFTER the HO top summary renders at ~line 31242
- Indices match because `_supReviewObs` is built from `obsList` in the same iteration order

#### "RO Supervisor — Communication Thread" section in `_supShowObsDetail` (HO only)
- Reads `(roRvFH.obsDecisionComments || roRvFH.obsComments || {})[od.id]` for RO's comment
- Reads `(roAudRep.replies || {})[od.id]` for auditor's reply to RO
- Section only renders when at least one value is non-empty

#### "← Summary" button in detail overlay header
- Gold button, `onclick="document.getElementById('_supDetOverlay').remove()"`
- Placed LEFT of the ✕ close button
- Must never be removed — it is the only back-navigation for HO Supervisor

#### Comment textarea always visible in detail overlay (Option B)
- `_detDecCmtBox_{safeId}` always `display:block` — set at render time and kept by `_supDetailSyncDecButtons`
- **`_supDetailSyncDecButtons` must NOT** set `detBox.style.display` conditionally — always `'block'`
- Comments synced: `_detDecCmt_` → `_sobDecCmt_` via `_supSyncDetDecCmt` on every keystroke
- Submit collects from `_sobDecCmt_` via `querySelectorAll` — Approve-with-note saves correctly

---

### Confirmed Working — Branch Progress (`_supRenderProgress`)

| `rv.status` value | Badge shown |
|---|---|
| `undefined` or `''` | ✎ In Progress (blue) |
| `'pending'` / `'changes_requested'` / `'rejected'` / etc. | Colour-coded status badge |
| Has `rv.hoReviewedAt` | HO reviewed badge |

Applies to both RO Supervisor and HO Supervisor (shared function). Supervisors cannot open In Progress branches (no review data exists).

---

### Key `sessData` fields passed to `_supBuildReviewModal`
```javascript
sessData = {
  sensitivityMap, cosoMap,
  respBHMap, respSectROMap, respSectHOMap,
  annexMap, annexures,
  obsEdits, obsNotesMap,
  obsOrder
}
```
If any of these are missing from `sessData`, the corresponding information silently disappears from the review modal. Always confirm `sessData` is built from the full session JSON before passing.

---

## Change Log

| Date | File(s) | Change | Details |
|---|---|---|---|
| Nov 2026 | Both DEV + LIVE | Bug fix: `applyRespLoad()` — 3-part fix | (1) Removed `obsOrder={repeated:[],new:[]};` — was wiping auditor's custom observation order on every response import. (2) Added `_retiredObs` to orphan recovery `_dbIdx` check — retired obs were not found in `DB.observations` so were added as empty orphans to `customs`, causing duplicates in sensitivity matrix, missing branch notes/tables, and missing annexure references. (3) Added stale cleanup at top of `applyRespLoad()` to remove previously-added orphaned retired obs from `customs` in sessions saved before the fix. |
| Nov 2026 | DEV only | New feature: Improved sensitivity suggestion formula + Audit Settings admin tab | Rewrote `getSuggestedSensDetail()` with new 4-signal formula (100 pts): Signal 1 — Finding Gravity max 50 (merged Diligent base × Materiality amplifier); Signal 2 — Obs-specific repeat count max 20; Signal 3 — COSO Component weight max 10; Signal 4 — Branch History max 20. Added `_getSensSettings()` for configurable thresholds from localStorage `_BRAINS_SENS_CFG`. Added `_getObsRepeatCount(obsId)` counting obs in `ra_loadedReports`. Added 5th Admin Panel tab "Audit Settings" with `_adminRenderAuditSettings()`, `_adminSaveSensSettings()`, `_adminResetSensSettings()`. |
| Nov 2026 | DEV only | New feature: Formula Settings admin tab — all formula parameters configurable | Replaced "Audit Settings" tab with unified "Formula Settings" tab (5th Admin Panel tab). 4 sections: (1) Planning Score Weights — Sensitivity/Outstanding/Complexity % weights, must sum to 100%; (2) Sensitivity Rating Weights — High/MtoH/LtoM/Low decimal values used in Sensitivity Area Score; (3) Branch Complexity Default Score — score assumed when branch not in Complexity Matrix; (4) Sensitivity Suggestion Thresholds — instance counts, financial amounts, COSO weights (moved from old Audit Settings tab). Added `_getFormulaCfg()` reading from `_BRAINS_FORMULA_CFG`. Updated `_getSensSettings()` to read new key first, falls back to old `_BRAINS_SENS_CFG`. Updated `ra_stage1CalcPlanningScore()` to use configurable weights and complexity default. Added live worked example at bottom of tab (`_adminFormulaExample()`) — full step-by-step calculation using current saved settings, recalculates on save. |
| Nov 2026 | DEV only | Enhancement: RA methodology screen shows live formula values + cross-link from Formula Settings | `ra_methodologyHtml()` now reads `_getFormulaCfg()` on each call — Component 1/2/3 weight % badges, Component 3 complexity default, and the Planning Score formula summary box all reflect current saved settings instead of hardcoded values. Bottom note updated to reference Admin › Formula Settings. Added "Open RA Methodology" button in Formula Settings tab — closes Admin Panel and launches RA methodology screen for cross-reference. |
| Nov 2026 | Both DEV + LIVE | Improvement: Save Draft overwrites same file instead of creating new copies | Root cause: every Save Draft click triggered a new browser download, leaving auditees with 10+ near-identical PARTIAL files. Fix uses the File System Access API file handle: on first Save Draft the picker opens once and the handle is stored in `_draftHandle`; every subsequent save writes directly to the same file silently (status label shows "✓ Draft saved (same file overwritten)"). Falls back to legacy download if browser does not support `showSaveFilePicker` or if the handle is invalidated. Note: fix only applies to Auditee Copy files generated after the upgrade — existing PARTIAL files in circulation retain old behaviour. |
| Nov 2026 | Both DEV + LIVE | Bug fix: auditee response text lost when loading PARTIAL draft files | Root cause: `buildHtml()` (isDraft=true) injected a fresh `bhs-resp-data` JSON script before `</head>` on every Save Draft without removing the previous copy, leaving duplicate scripts in the saved file. `getElementById('bhs-resp-data')` always returns the first (stale) copy, so the auditor saw empty responses even though the auditee had filled them in. Attachments still appeared because they existed only in the second (newer) copy and were also in localStorage on the same machine. Three-part fix: (1) `buildHtml` isDraft path — strip existing `bhs-resp-data` from `rawHtml` before injecting the new one, preventing duplicates at source. (2) `restoreEmbedded` in auditee copy — switched from `getElementById` to `querySelectorAll()[last]` to read the most recent script — recovers already-circulated files with duplicates. (3) `loadAuditeeFile` in BRAINS — same `querySelectorAll()[last]` fix so auditor always reads the most recent data. |
| Nov 2026 | Old LIVE only | New feature: RO Review Panel — card-based layout with wording diff | Added `_rvShowRoPanel()` card layout: each amended observation shown as a card with obs number (from `getObsReportLabels()`), title, WORDING EDITED badge, Wording Decision section (expand/collapse side-by-side diff using LCS word-level algorithm in `_rvDiffHtml()`), and Observation Decision section. Fixed `_rvObsTitle()` to look up retired obs (`_retiredObs`) so retired obs IDs show correct titles instead of raw IDs. |
| Nov 2026 | Old LIVE only | New feature: Supervisor Dashboard silent when cloud not configured | `_supLoadData()` silently returns empty content (no error message) when `cfg.token`, `cfg.owner`, or `cfg.repo` are not set — dashboard opens cleanly for auditors/supervisors who have not configured cloud sync. |
| Nov 2026 | Both DEV + LIVE | Bug fix: `_rvScrollToObs` wrong element ID | `_rvFindObsEl()` now tries `oc-{id}` first — the actual ID used in the report (`id="oc-{obsId}"` at renderRpt line 5809). Previous lookups for `obs-card-{id}` and `obs-block-{id}` never matched anything. |
| Nov 2026 | Both DEV + LIVE | Bug fix: `_rvObsTitle` retired obs showing raw ID | Added `_retiredObs` array lookup so retired observations (not in `DB.observations`) show their correct title instead of the raw ID string. |
| Nov 2026 | Old LIVE only | Bug fix: RO Review Panel — back button scroll + banner position | (1) `_rvFindObsEl()` was searching for `obs-{id}`, `obs-card-{id}`, `obs-block-{id}` — none exist. Report uses `id="oc-{obsId}"` (line 5809). Fixed to try `oc-{id}` first — now scrolls to the correct observation with gold outline highlight. (2) Back banner (`_rvInjectBackButton`) and inline back link (`_rvShowBackBtn`) both now use `document.getElementById('RP').scrollTop = 0` to return to the top of the right panel scroll container where `_rv_ro_panel` always lives — previously used `scrollIntoView` which was unreliable. Banner positioned at `top:44px` (below toolbar). |
| Nov 2026 | DEV only | New feature: Branch management from Admin Panel (6th tab) | Admin can add, edit, delete branches (code, name, region, city) in Admin Panel › Branches tab. Working copy held in `_adminBranchWorkingCopy()` and in `localStorage` key `_BRAINS_BRANCH_DB`. "Save to Cloud" pushes to `sessions/_system/branches.json` in `brains-sessions` repo. "Load Built-in" restores the 225 embedded branches. "Fetch from Cloud" pulls the saved list. `_branchDbInit()` is called at login to fetch cloud branches and update `BSS_BRANCHES` + `initBranchDataLists()` silently. |
| Nov 2026 | DEV only | New feature: Branch Picker at auditor login | After auditor login, full-screen overlay appears listing all 225 branches (searchable by code, name, region, city). Selecting a branch pre-fills all header fields; a cloud check shows existing sessions for that branch so the auditor can load a partner's session directly. "Continue Last Session" button skips the picker and resumes the previous session. Admin, supervisor, and viewer roles skip the picker. Stored in `_brPickerBranch`; functions: `_brPickerShow()`, `_brPickerFilter()`, `_brPickerSelect()`, `_brPickerCheckCloud()`, `_brPickerLoadSession()`, `_brPickerStartNew()`, `_brPickerFillHeader()`, `_brPickerDismiss()`, `_brPickerClose()`. |
| Nov 2026 | DEV only | New feature: Branch Switcher — File › Switch Branch | Shows all sessions saved by THIS auditor (filtered by `_csAuditorSlug`) for the current year, so the auditor can jump between multiple open branch audit reports. Currently open branch is marked "Open now". "Open Different Branch" goes to the full branch picker. Functions: `_brSwitcherShow()`, `_brSwPaint()`, `_brSwFetch()`, `_brSwRender()`, `_brSwLoad()`. Updated in same session — see Issued Reports entry below. |
| Nov 2026 | DEV only | New feature: Issued report tracking + Past Reports in Branch Switcher | When an auditor saves the final issuance report (any format — HTML, Word, PDF, All), `_issueMarkAndSave()` is called automatically from `saveAsFinal()`. It stamps `_reportStatus:'issued'` and `_issuedAt` into the session via `_issueSessionMeta` (a module-level variable merged into `captureSession()` output — no `restoreSession()` call, no UI flash). `captureSession()` changed from `return {...}` to `var sess={...}; merge; return sess` to support this. `cloudSave({silent:true})` auto-fires to persist the issued status. `_issueWriteIndex()` appends one entry `{year, brcode, brname, region, path, issuedAt}` to `sessions/_system/issued_{slug}.json` — a per-auditor index so all past reports load with 1 API call regardless of how many years exist. Branch Switcher updated: `_brSwFetch()` loads the issued index + current-year sessions in parallel (`Promise.all`). `_brSwRender()` splits results into **IN PROGRESS** (not issued) and **PAST REPORTS** (all issued, all years, most recent first). `_brSwLoadReadOnly()` loads a past report with `_readOnly:true`; a persistent green banner at the bottom always shows "READ-ONLY — Issued Report". `cloudSave()` blocked when `_readOnly:true` with a clear alert. Cloud save hook for `cloud_save` activity log event also skips read-only sessions. |
| Nov 2026 | DEV only | Enhancement: Google Drive folder structure — Year > Region > Branch > FileType | `_gdGetSubfolderId()` now builds a 5-level nested path: `BRAINS-Annexures / {year} / {region} / {branch} / {fileType}`. New helper `_gdRegionFolder()` reads region from `brregion` header field (auto-filled by Branch Picker from BSS_BRANCHES), falls back to direct BSS_BRANCHES lookup by brcode, final fallback `'Unknown-Region'`. Year derived from `rper_from` (audit period start), falls back to current calendar year. Old files in existing flat folders are untouched. |
| Nov 2026 | Both DEV + LIVE | Bug fix: RO Review Panel shows only wording-changed obs instead of all obs | `_rvShowRoPanel()` used `meta.amended_obs_ids` from the imported JSON as the obs list, falling back to `_rvGetAmendedObs()` (wording-changes only) when the field was absent. Supervisor saw only wording-edited obs (e.g. 32 of 85). Fix: always rebuild obs list from in-memory `selIds + customs` populated by `restoreSession()` before the panel opens; fall back to meta snapshot only if session state is empty. |
| Nov 2026 | Both DEV + LIVE | Bug fix: RO Review Panel observations out of sequence | `_rvShowRoPanel()` looped `amendedIds` in arrival order — observations appeared randomly (e.g. 1.4 then 2.8, skipping everything in between). Fix sorts the list by `getObsReportLabels()` label before the display loop. Sort is numeric on each dot-segment so 1.10 correctly follows 1.9. Falls back to arrival order if labels unavailable. |
| Nov 2026 | Both DEV + LIVE | Bug fix: RO Supervisor comments not appearing for auditor after import | Root cause: `captureSession()` does not include `_rvMeta` in its return object. In `_rvRoExport()`, `var meta = sess._rvMeta \|\| {}` always produced an empty `{}`, so the original auditor session's meta fields (`amended_obs_ids`, `wording_changed_ids`, `round`, `submitted_by`, `submitted_at`) were permanently lost from the exported JSON. Only `ro_decisions`, `ro_name`, `ro_reviewed_at`, and `status` survived. When the auditor imported the returned file, `meta.amended_obs_ids` was missing so `_rvShowAuditorPanel` fell back to `Object.keys(ro_decisions)` — showing only obs the supervisor explicitly clicked a decision on, and hiding the rest. Fix: added module-level `var _rvCurrentMeta = {}`. In `_rvShowRoPanel(sess)`, store `_rvCurrentMeta = meta` immediately after reading `sess._rvMeta`. In `_rvRoExport()`, start `meta` as a shallow copy of `_rvCurrentMeta` (using `hasOwnProperty` loop) instead of empty `{}`, then set supervisor fields on top. All original meta fields are now preserved in the exported JSON. |
| Nov 2026 | Both DEV + LIVE — deployed to intranet ✅ | Bug fix: Custom observations show blank text when auditor loads auditee response file | Root cause: auditee copy HTML assigns `id="obs-sc-{obsId}"` to each obs block, but `applyRespLoad()` orphan recovery called `doc.getElementById('obs-'+_lid)` — always returned null. Custom observations (IDs like `C1793257116946`) are not in `DB.observations`, so they go through orphan recovery. With the element never found, the fallback `.obs-title` and `.obs-meta .tag` lookups also failed — resulting in `title=_lid`, `observation:''`, `recommendation:''`. Standard `OBS_xxx` observations were unaffected (found in `DB.observations` before orphan recovery triggers). Two-part fix: (1) `obsHtml()` inside `downloadSoftCopy()` now embeds a hidden `<span>` with `data-rec-id`, `data-rec-title`, `data-rec-cat`, `data-rec-obs`, `data-rec-rec` attributes in every obs block — invisible to auditee, used for recovery when the file is loaded back into BRAINS. (2) `applyRespLoad()` orphan recovery now tries `obs-sc-{id}` first (new auditee copy format), then `obs-{id}` (older fallback); reads `data-rec-*` attributes from the hidden span to restore title, category, observation text and recommendation text; falls back to `.obs-title`/`.tag` for pre-fix files. Note: existing circulated auditee files generated before this fix do not have the recovery span — their custom obs text cannot be recovered retroactively. |
| Nov 2026 | Old LIVE only | Bug fix: RO Copy DRAFT file loses all responses when reopened | Root cause: `saveDraftTemp()` called `document.getElementById("bhs-resp-data")` but initial RO Copy HTML has no such tag — `el` was always null, JSON was never embedded, `_roRestoreEmbedded()` found nothing on reopen. Fix: create the `bhs-resp-data` script tag if it does not exist and append to `<head>` before capturing `outerHTML`. |
| Nov 2026 | Old LIVE only | New feature: RO supervisor "Save My Record Copy" button | RO supervisors had no readable record of the full report after submitting the final response to the auditor. Added a third purple button **"Save My Record Copy"** (`saveRoRecordCopy()`) in the RO Copy footer alongside Save Draft and Save Final Response. Saves the full readable RO Copy HTML with all responses embedded, named `*_RO_MyRecord.html` (or `*_HO_MyRecord.html`). Can be clicked before or after Save Final Response — the page never navigates away. On reopen, `_roRestoreEmbedded()` reads the embedded `bhs-resp-data` JSON and fills all textareas. No duplicate tag risk: uses `if(el){update}else{create}` pattern. |
| Nov 2026 | Both DEV + LIVE | Bug fix: Ghost observation blocking RO Export Response | An obs removed from the report (deselected from `selIds`) could still appear in `meta.wording_changed_ids` if the auditor edited its wording before deselecting it. `_rvShowRoPanel()` stored this stale ID in `data-wc-ids`; `_rvRoExportMenu()` validated it and found no wording decision, blocking export with "Wording decision missing" for a non-existent obs (e.g. "Delay in Return of Library Books" in Defence Campus report — supervisor stuck at 135/136 decided). Fix: filter `wordingChangedIds` to only include IDs present in `amendedIds` (the report's actual obs list built from `selIds + customs`). Removed obs are silently excluded — no card is shown for them and no decision is required. `totalDecisions` counter also corrected automatically. |
| Dec 2026 | DEV only | Enhancement: DEV uses separate cloud sessions folder `sessions-dev/` | Added module-level `var _SESSIONS_ROOT = 'sessions-dev'` constant in `index.html`. All per-auditor cloud path references (session save/load, issued index, activity log, notifications, locks, supervisor dashboard) now use `_SESSIONS_ROOT` instead of hardcoded `'sessions'`. LIVE (`old/index.html`) continues using `sessions/` unchanged. DEV and LIVE cloud data are now fully separated — a session saved from DEV never appears in LIVE's supervisor dashboard and vice versa. Shared admin files (`users.json`, `branches.json`) use a separate `var _SYS_ROOT = 'sessions'` constant so both DEV and LIVE always read/write the same user list and branch list. |
| Dec 2026 | Both DEV + LIVE | Bug fix: HIGH RISK section links navigate to observation in Synopsis | Clicking an observation link in the "Immediate Attention — HIGH RISK" box of the Final Issuance Report now scrolls to and gold-highlights the matching synopsis row (`highlightSynRow(synId)`). Previously the links pointed to `#obs-{id}` elements that no longer exist in the report. Fixed to call `_highRiskNav(synId)` which reuses the existing `kpi-back-banner` infrastructure: a floating "← Back to HIGH RISK" banner appears at bottom-right; clicking it scrolls back to the HIGH RISK box with a red outline flash. Added `id="high-risk-box"` to the HIGH RISK div. New function `_highRiskNav(synId)` injected into the generated report's `<script>` block. |
| Dec 2026 | Both DEV + LIVE | Improvement: Removed "Amendments to Standard Observation Text" card from Final Issuance Report | The amendments card and "Annexure Data:" rendering line were removed from `saveAsFinal()` / `saveAsWord()`. Report is cleaner; standard observation wording changes are now captured in the wording diff already shown in the RO Review Panel. |
| Dec 2026 | DEV only | Bug fix: Administrator sees Stage 2/3 and Complexity tabs in Risk Assessment | Root cause: `_applyRoleUI()` returns early for administrator without restoring tabs hidden by a previous auditor or supervisor login in the same browser session. When an auditor logged in first, `ra-stab-23` and `ra-stab-cx` were hidden; when administrator then logged in, the early return left them hidden. Fix: administrator's early return now explicitly restores those elements (`style.display=''`). Also fixed: `brainsLogout()` did not reset the Supervisor toolbar button — if supervisor logged in first (enabling the button), then logged out and administrator logged in, the Supervisor button remained enabled. Fix: (1) `brainsLogout()` now explicitly disables the Supervisor button on logout; (2) administrator block in `_applyRoleUI()` calls `_supToolbarBtn()` which self-corrects to disabled for non-supervisor roles. LIVE unaffected. |
| Dec 2026 | DEV only | Enhancement: Role rename — RO Supervisor → ROC Supervisor; new ROS Supervisor and RON Supervisor roles | Renamed `ro_supervisor` display label to "ROC Supervisor" (Regional Office Central). Added two new role values: `roc_supervisor`, `ros_supervisor`, `ron_supervisor` — all share identical permissions to the existing RO Supervisor. Internal value `ro_supervisor` kept as legacy alias for existing stored user records. Added `_isROSup(r)` helper returning true for all four values. Updated all permission checks (`_pwGrantAccess`, `_updateCustomObsBadge`, `_brPickerCheck`, `_supShowDashboard`), role dropdowns in Admin Panel Edit User, `roleLabel`/`roleColor` display maps, `roles`/`roleNames` arrays for Add User form, and supervisor notification slug lookups to include all three new slugs. No change to LIVE. |
| Dec 2026 | DEV only | Enhancement: Session resume dialog on auditor login | On auditor login, `_brPickerCheck()` now checks IndexedDB for a saved session. If found, shows a dialog with three choices: **Continue This Session** (loads previous work via `_startRestore()`), **Open a Different Branch** (loads session then opens Branch Switcher `_brSwitcherShow()`), **Start New Report** (clears session and opens Branch Picker). If no saved session exists, goes straight to main screen. Branch Picker never appears automatically on login — only via File › New Report (`doNewReport()`). New functions: `_brResumeDialogShow(brLabel, savedStr)`, `_brResumeGo(choice)`. |
| Dec 2026 | Old LIVE only | Bug fix: Generate Final Issuance Report does nothing for RO Supervisor | Root cause: `_rvLaunchIssuedReport()` calls `generateIssuedReport()` which starts with `_guardSaved()`. That function requires `_lastSavedTs > 0` — but `restoreSession()` (called when loading the auditor's JSON) never sets `_lastSavedTs`. Result: `_guardSaved()` shows a "Save Your Report First" modal and returns `false`, blocking generation. RO Supervisor sees no output. Fix: in `_rvLaunchIssuedReport()`, set `_lastSavedTs = Date.now()` if it is not already set, so the guard passes for supervisors who have loaded (but not saved) a session. |
| Dec 2026 | Old LIVE only | Bug fix: Admin default password updated to match Password Register | The hardcoded default admin password in `old/index.html` was `Admin@BRAINS26` (original development default). Kamran's Password Register records `Nimd@S&A2026` as the intended admin password. Because BEAMS machines have no localStorage override, they always use the hardcoded default — causing admin login to fail on BEAMS. Updated the char array on line 865 to encode `Nimd@S&A2026`. All other role passwords (`HOSuper@2026`, `RO@S&A2026`, `S&A-BA2026`, `Br@insTest#2026`) already matched the Password Register. DEV not touched. |
| Dec 2026 | Both DEV + LIVE | Bug fix: Auditee Copy observation numbers mismatch BRAINS report | Root cause: `downloadSoftCopy()` used its own `_scSecIdx` counter for section prefixes. The safety net inside the function added obs that had `obsTypeMap='Repeated'` but were absent from `obsOrder.repeated` into `scSections[0]`, making that section non-empty. This pushed all New observations to prefix "2.x" in the downloaded file. Meanwhile `getObsReportLabels()` (used by the BRAINS report) only checks `obsOrder.repeated` — which was empty — so it correctly labelled all obs as "1.x". The two counters disagreed (e.g. "Expenditure Exceeded the Budgeted Amount" showed as "1.11" in the report but "2.1" in the downloaded file). Fix: call `getObsReportLabels()` at the start of `downloadSoftCopy()` and use its labels for `_oRef` on each obs block and summary table row, falling back to `scPfx+'.'+num` only when no label exists. Numbering now always matches the BRAINS report exactly. Annexure references were already calling `getObsReportLabels()` directly — no change needed there. Response matching in `applyRespLoad()` unaffected (matched by `name="resp_{obsId}"`, not by label). |
| Dec 2026 | Both DEV + LIVE | Bug fix: Inline tables with bracket-header format render as plain text | Observation text containing BRAINS inline tables in `[Col1|Col2|Col3]` format (header in square brackets) followed by `|---|---|` separator and `|data|` rows was rendering as raw pipe-character text instead of a proper HTML table. Root cause: `_renderText()` only detected pipe tables when a line started with `|` — the bracket-header line (`[...]`) fell through to the plain-text renderer, and only the separator + data rows were caught as a headerless pipe table. Fix: added a new detection branch in `_renderText()` to recognise the BRAINS bracket-header pattern — strips brackets, parses header columns, skips the separator line, parses data rows, and renders a proper HTML table via `_rowsToTable()`. Also updated the plain-text accumulator loop to stop when it encounters a bracket-header line, preventing it from consuming the table header as paragraph text. Existing JSON session files are unaffected — data is stored unchanged; regenerate any Final Issuance Report HTML files produced before this fix to get correct table rendering. |
| Dec 2026 | Old LIVE only | Bug fix: Final Issuance Report obs numbers differ from BRAINS review screen | Root cause: `generateIssuedReport()` built `_irObsById` from `DB.observations` and `customs` only — `_retiredObs` were excluded. Selected retired obs in `obsOrder` were invisible to the main loop, skipped, then appended at the END via the safety net — AFTER their correct obsOrder position. `getObsReportLabels()` includes `_retiredObs` (line 9889) so it numbers them in their correct position. Result: any retired obs appearing before obs X in obsOrder were counted by `getObsReportLabels()` (shown in RO Review Panel) but placed AFTER obs X in `generateIssuedReport()` — causing obs X to receive a lower number in the Final Issuance Report. Example: 3 retired obs before obs 1.42 → it became 1.39 in the report. Fix: added `_retiredObs` to `_irObsById` in `generateIssuedReport()` so retired obs are found in the main obsOrder loop and placed in their correct position, matching `getObsReportLabels()` numbering exactly. |
| Dec 2026 | Both DEV + LIVE | Bug fix: RO Copy obs numbered '2.x' for first-audit (all-New) sessions | Root cause: `buildDraftHtml()` used hardcoded `prefixes=['1','2']` for obs numbering. Even when sections[0] (Repeated) was empty and correctly skipped in the display loop, the numbering loop still used `prefixes[1]='2'` for all New observations. Fix: replaced `prefixes[]` with a counter `_dPfx` that only increments when a section has observations. Empty Repeated section no longer consumes prefix '1'. Build: 04-Dec-2026 R9 OLD. |
| Dec 2026 | Both DEV + LIVE | Bug fix: Password field pre-filled by browser autofill on BEAMS machines | The password input (`pw-input`) had `autocomplete="current-password"` which explicitly tells browsers to fill in a saved password. On BEAMS machines this caused the field to open pre-filled (e.g. "House#165"), confusing auditors who did not know to clear it first. Fix: changed `autocomplete="current-password"` to `autocomplete="off"` on the `pw-input` element so the field always starts blank. Applied to both LIVE and DEV. |
| Dec 2026 | Both DEV + LIVE | Bug fix: Shared password login blocked by browser autofill in hidden username field | `pwCheck()` reads `pw-username` to decide between named-user path and shared-password path. The field has `style="display:none"` by default (hidden from view), but some browsers on BEAMS intranet machines autofill it with saved credentials. When the hidden field contained any value, `uname` was truthy, triggering the named-user path and showing "Cloud not configured" even with the correct shared password. Fix: at the top of `pwCheck()`, if `pw-username` has `style.display==='none'`, its value is cleared before reading — browser autofill in hidden fields is silently discarded. Applied to both LIVE and DEV. |
| Dec 2026 | DEV only | New feature: Region-based access control for supervisors | ROC Supervisor (`roc_supervisor`) sees only Center branches; RON Supervisor (`ron_supervisor`) sees only North branches; ROS Supervisor (`ros_supervisor`) sees only South branches; HO Supervisor sees all regions. Added `_supGetRegionForRole(role)` helper that maps role to region string. `_supLoadData()` simplified — region derived from role directly (no network call to users.json needed). `_supInRegion()` updated to: (1) first check `rv.region` from review record; (2) fall back to BSS_BRANCHES lookup by branch code extracted from `reviewKey`; (3) exclude branch when region is unknown (previously included by default). New helper `_branchRegionByCode(brcode)` performs the BSS_BRANCHES lookup. Also fixed: `_csFetchAllSessions()` was using hardcoded `'sessions'` path — updated to use `_SESSIONS_ROOT` so DEV supervisor dashboard reads from `sessions-dev/` not `sessions/`. Dashboard header now shows role-specific label (ROC/RON/ROS/HO). |
| Dec 2026 | Old LIVE only | Bug fix: Wording diff — Original column showed red strikethrough (deleted words) instead of clean text | Root cause: `_rvDiffHtml()` used a split-diff design — deleted words appeared in the Original column (red strikethrough), added words appeared in the Revised column (green highlight). The Original column looked polluted with amendment marks. Fix: (1) Added `unified` to `_rvDiffHtml()` return — combines both deletions and additions in one view. (2) In `_rvShowRoPanel()` Compare Changes panel: left column now shows plain clean `origTxt` (no diff markup), right column renamed to "What Changed" and uses `diffRes.unified` (deleted = red strikethrough, added = green, all in one place). Applies to all wording-changed observations via shared functions. |
| Dec 2026 | Both DEV + LIVE | New feature: Approve All / Clear All Approvals buttons in RO Review Panel | Two buttons added to the instruction bar at the top of the panel. "Approve All" (green) calls `_rvRoDecide` with `'approved'` for every observation at once. "Clear All Approvals" (grey) resets only observations currently marked Approved back to no-decision; Suggest/Reject decisions are left untouched. New function `_rvApproveAll(clearAll)` handles both actions. |
| Dec 2026 | Old LIVE only | Bug fix: RO Review Panel — Suggest/Reject button states lost on reopen + stale comment on Approve + export blocking | Three bugs: (1) When supervisor switched from Suggest/Reject to Approve, the comment input was hidden but its value and `_rvInMemDecisions[obsId].comment` were not cleared. Switching back to Suggest/Reject showed the stale old comment. Fix: in `_rvRoDecide()`, when switching to Approve, clear `cmtEl.value` and clear the in-memory `comment`/`wcComment` field. (2) Clicking "Reopen Panel" called `_rvShowRoPanel` which rebuilt fresh HTML — all buttons appeared in idle state even though `_rvInMemDecisions` had valid decisions. Supervisor saw no visual confirmation of prior Suggest/Reject decisions and could not export. Fix: after panel insertion, a `setTimeout(0)` iterates `_rvInMemDecisions`, calls `_rvRoDecide()` for each already-decided obs (restoring button highlight style and comment box visibility), then restores the comment input value from memory. (3) Export validation required a typed comment for every Suggest/Reject decision — blocking export even though the decision was recorded. Suggest/Reject with no comment still counted as "decided" in the progress counter, but the export refused. Design intent: comment box still appears when Suggest/Reject is clicked (inviting explanation), but absence of a comment no longer blocks export. Fix: removed the comment-required check from `_rvRoExportMenu()` for both obs decisions and wording decisions. |
| Dec 2026 | Both DEV + LIVE | Bug fix: Annexure links in Final Issuance Report do nothing when clicked | Root cause: `generateIssuedReport()` assigned annexure div IDs using its own scheme: `'ann-'` + lowercase label with all non-alphanumeric chars stripped (e.g. `id="ann-annexureb"`). `_obsAnnexBadges()` generates `href` links using `_anxId()` which produces `'anx-'` + label with non-alnum replaced by `-` (e.g. `href="#anx-Annexure-B"`). The two schemes never matched, so clicking any annexure badge in an obs card did nothing. Fix: `generateIssuedReport()` now uses `_anxId()` for annexure div IDs, matching what `_obsAnnexBadges()` links to. Applied to both LIVE and DEV. |
| Dec 2026 | Both DEV + LIVE | Bug fix: RO/HO reviewer copy obs numbers show "2.x" for first-audit (all-New) sessions | Root cause (3-layer): (1) `_obsOrderSync()` adds obs to their section based on `obsTypeMap` but never MOVES obs when type changes. If an auditor changed an obs from Repeated→New, the obs stayed in `obsOrder.repeated` as a selected ID. (2) `getObsReportLabels()` incremented `_pfxIdx` for `obsOrder.repeated` even when its IDs were deselected/stale — a phantom Section 1 caused all New obs to get prefix "2". (3) `generateReviewerHtml()` used `obsTypeMap` for section assignment, while BRAINS report used `obsOrder`, so they could disagree. Fix (all applied together — R2 through R4): `_obsOrderSync()` now reclassifies obs at the start — any ID whose current `obsTypeMap` disagrees with its `obsOrder` section is moved to the correct section. `getObsReportLabels()` now skips a section if none of its IDs are both in `obsById` AND `selIds`. `generateReviewerHtml()` builds section arrays from `obsOrder` filtered to selected obs only (matching `downloadSoftCopy()`), then calls the fixed `getObsReportLabels()` for labels. Applied to both LIVE and DEV. **Lesson recorded in Debugging Rule — Data Layer First.** |
| Dec 2026 | Both DEV + LIVE | Bug fix: RO/HO reviewer HTML obs numbers mismatch BRAINS report | Root cause: `generateReviewerHtml()` used `obsTypeMap` to split observations into Repeated/New sections. `getObsReportLabels()` (used by the BRAINS report screen) uses `obsOrder` instead. When these disagreed — e.g. an obs sits in `obsOrder.new` but `obsTypeMap` still says Repeated — the reviewer file received a different section prefix, causing mismatches like "Obs. 1.2" in BRAINS vs "Obs. 2.1" in the reviewer HTML. Fix: use `getObsReportLabels()` for labels and `obsOrder` for section assignment in `generateReviewerHtml()`, matching the `downloadSoftCopy()` fix applied earlier. Safety net still catches obs not yet in `obsOrder`. Applied to both LIVE and DEV. |
| Dec 2026 | Both DEV + LIVE | Bug fix: FIR category nav — Repeated row hidden when scrolling | Both `.subnav` rows (REPEATED and NEW FINDINGS) used `position:sticky;top:54px` independently, causing them to overlap and hide the REPEATED row on scroll. Fix: wrapped both rows in a single `<div id="subnav-wrap">` sticky container so they stick together as one block. Also increased `scroll-margin-top` on `.obs-block` and `.cat-group` from 100/95px to 140/135px to account for the taller sticky header. |
| Dec 2026 | Both DEV + LIVE | Improvement: FIR category nav — wrapped links align under first category, not under section label | Category links (e.g. "Others") were wrapping to a new line and aligning flush-left directly under the "NEW FINDINGS" / "REPEATED" label. Fix: wrapped all `<a>` links inside a `.subnav-links` flex container so overflow lines indent past the label and align under the first category link. |
| Dec 2026 | Both DEV + LIVE | Improvement: FIR KPI tiles — larger "Last Audit" comparison font for readability | "Last audit: N ▲/▼ diff" text was `.62rem` (very small). Increased to `.78rem` for the label+number and `.82rem` for the diff arrow+value. Text colour darkened slightly (`#666` → `#555`) for better contrast. |
| Dec 2026 | Both DEV + LIVE | Improvement: FIR Audit Process Steps expand inline within same card | Clicking "▼ expand" on a step card was revealing a sibling `<div>` placed by the CSS grid as a new column item — the detail appeared in a parallel box beside the card. Fixed by moving `.step-det` inside the card div as a child so it expands below the short summary text within the same box. Toggle indicator also updates to "▲ collapse" when open. |
| Dec 2026 | Both DEV + LIVE | Bug fix: FIR KPI modal ▼ Detail button scrolls to full obs card in report body | `kpiDetail()` was scrolling to `syn-row-{id}` (synopsis table at top of page) and expanding the inline synopsis detail panel, not to the actual observation card in the report body. Fixed to scroll to `obs-{id}` (the full obs card in Section 1/2) with a 2-second gold outline highlight. Falls back to synopsis expansion if the card is not found. KPI back-banner still appears. |
| Dec 2026 | Both DEV + LIVE | Bug fix: KPI tiles in Final Issuance Report show "No prior report loaded" when previous audit JSON session is loaded in RA | Root cause: when a previous audit's BRAINS JSON session file was uploaded to the RA screen Stage 1 "Previous Audit Reports" panel, `ra_addLoadedReport()` was called without a `docxSens` argument — so `docxSens` was always null for JSON files even though the session contains `sensitivityMap` and `selIds`. The FIR KPI tiles check `ra_loadedReports[i].docxSens` for comparison data; finding null, they showed "No prior report loaded" with no ▲/▼ diff arrows. Fix: added `ra_sessToDocxSens(sess)` helper that reads `sess.sensitivityMap` and `sess.selIds` and builds a `docxSens` counts object (`{'_all':{'High':n,'M to H':n,'L to M':n,'Low':n}}`). The JSON load path now passes `ra_sessToDocxSens(sess)` as the `docxSens` argument. KPI tiles now show "Last audit: X ▲/▼ diff" when a JSON session from the previous audit is loaded. Word `.docx` path unchanged — it already extracted `docxSens` via `ra_extractDocxSens()`. |
| Dec 2026 | Both DEV + LIVE | Improvement: RCM categories in Final Issuance Report appear in canonical BRAINS order | The Risk & Control Matrix in the Methodology section was displaying categories in first-appearance order from the data (e.g. Library first, then Fixed Assets). Fix: added a canonical sort using `_rcmCatOrder` array after the group-building loop in the injected `rcmRender()` function. Categories now appear in BRAINS canonical order: Branch Imprest → Cash and Bank → Recruitment → Student Record → Fixed Assets → Library → Science Laboratory → Safety & Security → Wellbeing Programme → Others. Sort only applies when `grpKey==="cat"`; Section grouping mode is unaffected. |
| Dec 2026 | Both DEV + LIVE | Improvement: Methodology section in Final Issuance Report has collapsible sub-sections | The Methodology section (previously a flat block) now has 3 collapsible sub-sections using the same ► arrow toggle style as category groups: (1) Audit Process Steps, (2) Risk & Control Matrix, (3) Audit Assurance Statement. All start collapsed. Uses the existing `toggleCatGroup()` JS function already in the generated FIR HTML. The RCM `<script>` block sits inside the RCM collapsible body — executes regardless and populates `#rcm-head`/`#rcm-body` elements in the DOM. |
| Dec 2026 | Both DEV + LIVE | Bug fix: RA loaded file and auditor name not restored when loading a saved version (4-part fix) | Four related bugs fixed together: (1) **`_raReportsRestore()` early return** — the function returned immediately at `if(!saved\|\|!saved.length) return` whenever IDB was empty, skipping all ra_state DOM field restoration (`ra-next_pb` auditor name, `ra-sel_branch`, mode radio). Removed early return; function now always applies ra_state to DOM regardless of IDB content. Only `ra_runAnalysis()` is guarded by `ra_loadedReports.length>0` to avoid a spurious toast. (2) **`restoreSession()` missing else path** — when `sess.ra_loadedReports` was empty (no files in snapshot), the `idbSet` callback was never registered so `_raReportsRestore()` was never called and name/branch were never applied. Added `else` path that calls `_raReportsRestore()` via `setTimeout(0)` after ra_state is written to localStorage. (3) **`captureSession()` missing DOM values** — `ra_state` was only read from localStorage, so if the user typed the auditor name but had not yet clicked "Calculate Branch Planning Score" (`ra_runAnalysis()` was never called), the name was never written to localStorage and was lost on save. Fixed: `captureSession()` now reads `ra-next_pb`, `ra-sel_branch`, `ra-next_autype` directly from the DOM and merges into `ra_state` before saving. (4) **`captureSession()` empty-state wiping** — when no RA activity existed, `JSON.stringify({})` returned `'{}'`, which is truthy. On restore, `if(sess.ra_state)` was true, so `localStorage.setItem(RA_STATE_KEY, '{}')` overwrote any previously saved good state. Fixed: return `''` when the state object is empty so localStorage is not touched. |
| Dec 2026 | Both DEV + LIVE | Improvement: Version History — per-branch version pool, MAX_VERSIONS reduced to 3, RA data saved in snapshots | Three related improvements: (1) **Per-branch pool** — `saveVersion()` and `importSessionFile()` now enforce the version limit per-branch instead of globally. Each branch has its own independent 3-version pool; saving a new version for Branch A never evicts an old version from Branch B. (2) **MAX_VERSIONS = 3** (reduced from 6) to keep IndexedDB lean. Version History display was already filtered to the current branch (applied prior session). (3) **RA data in snapshots** — `captureSession()` now includes `ra_loadedReports` (stripped: name, date, text, detectedBranch, docxSens, docxObsList — no binary data) and `ra_state` (from `localStorage` key `bss_ra_state_v1`). `restoreSession()` rebuilds `window.ra_loadedReports` from the snapshot, writes to `RA_IDB_KEY` (IndexedDB), restores `ra_state` to localStorage, and calls `ra_renderLoadedFilesList()` if available. Order is safe: `_performFullClear()` (which calls `_raReportsClear()`) runs at the top of `restoreSession()`, RA restore runs at the bottom — no conflict. |
| Dec 2026 | DEV only | Bug fix: DEV admin password updated to match Password Register | The hardcoded default admin password in `index.html` was `Admin@BRAINS26` (original development default). Kamran's Password Register records `Nimd@S&A2026` as the intended admin password. Updated the char array on line 866 to encode `Nimd@S&A2026`. LIVE (`old/index.html`) already had the correct password — not touched. |
| Dec 2026 | Both DEV + LIVE | Bug fix: Auditee copy Save Partial fails on second open — root cause fix | Root cause: `rawHtml.replace(/<script[^>]+id="bhs-resp-data"...>[\s\S]*?<\/script>/i,"")` in `buildHtml`'s isDraft path matched the string literal `'<script id="bhs-resp-data"...'` that appears as JS text inside the same `buildHtml` function, then stripped everything up to the actual `</script>` closing the main script block — leaving `var injTag='` truncated with no content. Fix: break `'<script id="bhs-resp-data"'` and `'<script id="bhs-bootstrap">'` into `('<sc'+'ript ...')` at all three occurrence sites in `downloadSoftCopy()` so the stripping regexes can never match those string literals. Applied to both DEV and LIVE. Note: old PARTIAL files already distributed (generated before this fix) cannot be re-saved; only freshly generated auditee copies benefit. |
| Dec 2026 | Both DEV + LIVE | Bug fix: `.doc` files in RA show clear error instead of cryptic parse failure | Root cause: `ra_handleFilePick()` treated `.doc` and `.docx` identically, passing `.doc` binary to `ra_parseDocxFile()` which silently failed. Fix: intercept `.doc` extension before the `.docx` parse path and show a clear alert: "Old .doc format is not supported. Please open the file in Microsoft Word and save it as .docx (File → Save As → Word Document .docx), then load the .docx file here." |
| Dec 2026 | Both DEV + LIVE | Bug fix: Auditee response blank on reopen — proper fix (second pass) | Root cause (first pass missed): `buildHtml(isDraft=true)` serializes the page via `document.documentElement.outerHTML`, which does NOT include textarea values (the DOM `.value` property is never serialized to HTML). The file relied 100% on JavaScript running to restore responses via `bhs-resp-data`. On BEAMS machines opening files in protected/restricted view, scripts are blocked and textareas appear blank. First pass (previous session) only fixed the localStorage merge order — wrong root cause. Fix: in the `isDraft` branch of `buildHtml()`, after stripping old `bhs-resp-data`, loop through all `resp_*` and `ref_*` data keys and use regex replacement to pre-fill each textarea's text content directly in the HTML string (HTML-encoded for safety). Responses now appear immediately on file open, even without JavaScript. `bhs-resp-data` + `autoLoad()` remain as before for JS-based restore. Applied to both LIVE and DEV. |
| Dec 2026 | Both DEV + LIVE | Bug fix: LARR year still showing 2026 — proper fix (second pass) | Root cause (first pass missed): First pass made `_buildLarrSentence()` read `brprev` DOM field. But sessions already saved with wrong LARR text in `lastRefMap` are restored as-is from cloud/JSON. The fix only applied to newly generated LARR sentences. First pass also still had a fallback to the file-disk year when `brprev` was empty. Fix 1: `_buildLarrSentence()` now completely ignores the `year` parameter — only `brprev` is used; if `brprev` is empty, no year appears (better than wrong year). Fix 2: New `_larrFixYear()` function scans all stored `lastRefMap` entries and updates any LARR sentences whose year disagrees with `brprev`. Called from `restoreSession()` immediately after `lastRefMap` is loaded (corrects existing saved sessions on next cloud load), and wired to `brprev` `onchange` (corrects when auditor updates the date). Applied to both LIVE and DEV. |
| Dec 2026 | DEV only | New feature: Redesigned 3-factor sensitivity suggestion formula | Replaced the old 4-signal/100-point formula with a simpler 3-factor weighted formula: `Score = (W1 × hist_norm) + (W2 × area_norm) + (W3 × cpx_norm)`. Factor 1 (W1=60%) — Historical sensitivity from previous audit reports: High=1.0, M-H=0.75, L-M=0.50, Low=0.25; normalised mean across all loaded reports. Factor 2 (W2=25%) — Area weight for the observation's category from admin-configurable table. Factor 3 (W3=15%) — Branch complexity score (0–100 from BRAINS_Branch_Complexity_Calculator.xlsx) normalised to 0–1; defaults to 0.5 when not found. Returns `null` (no suggestion shown) for first-time audits where no previous reports are loaded. Score mapped to rating using admin-configurable thresholds: ≥0.85→High, ≥0.60→M-H, ≥0.38→L-M, else→Low. All weights and thresholds configurable in Admin Panel › Formula Settings. `_AREA_WEIGHT_KEYS` (11 categories) and `_AREA_WEIGHT_DEFAULTS` defined as module-level constants. `_getFormulaCfg()` extended with `sensSugW1`, `sensSugW2`, `sensSugW3`, `sensSugHigh`, `sensSugMtoH`, `sensSugLtoM`. |
| Dec 2026 | DEV only | Enhancement: Formula Settings admin tab — Section 5 (Area Weights) + Section 6 (Sensitivity Suggestion Formula) | Added two new sections to Admin Panel › Formula Settings. Section 5 (Area Weights): 2-column grid of all 11 audit categories with number inputs (0–1); live sum displayed — must equal 1.00. Section 6 (Sensitivity Suggestion Formula): W1/W2/W3 weight fields (must sum to 100%) + three threshold fields (High/M-H/L-M cutoffs). Both sections read from and save to `_BRAINS_FORMULA_CFG` localStorage key via `_getFormulaCfg()`. All stored with existing Formula Settings save/reset flow. |
| Dec 2026 | DEV only | Enhancement: RA Methodology Stage 2 updated to reflect new 3-factor formula | `ra_methodologyHtml()` Stage 2 section now describes the new 3-factor formula with live configured values pulled from `_getFormulaCfg()` — shows actual W1/W2/W3 weights and thresholds to auditors reading the methodology page. Old 5-signal/100-point description removed. |
| Dec 2026 | DEV only | Enhancement: RA sensitivity-area breakdown category names aligned with canonical BRAINS names | The RA sensitivity breakdown table was showing old internal category names (`Financial Management`, `Cash & Bank`, `HR & Payroll`, `Student Records & Fee`, `Fixed Assets & Inventory`, `Library & Records`, `General Administration`) that did not match the canonical BRAINS observation category names visible to auditors in the report filter. All keys in `RA_DB_CATS`, `RA_DIL_WT`, and `RA_CAT_KEYWORDS` renamed to canonical BRAINS names. `srrChangeCat()` dropdown and `catOpts` array updated to match. New canonical names: Branch Imprest, Payments & Accounts · Cash and Bank · Recruitment, Payroll & Employee Record · Student Record · Fixed Assets · Library · Science Laboratory · Safety & Security · Wellbeing Programme · Others. |
| Dec 2026 | Both DEV + LIVE | Bug fix: LARR input auto-expands bare ref to full standard sentence | Auditors were confused by the LARR input box: placeholder said "e.g. Report No. SAB-2024-07" and the system stored whatever was typed without wrapping it in the standard sentence. If auditor typed just "1.3", the report showed only "1.3" instead of the full sentence. Fix: new `_larrInputBlur(id, el)` function — on blur from any LARR input, if the value does not already contain "please refer" (i.e. it is a bare ref like "1.3"), `_buildLarrSentence(val,'')` is called and the input is replaced with the full sentence. `setLastRef` stores the full sentence. Applied to both the selection panel LARR input (`lr-{id}`) and the editing panel LARR input (`lr-rpt-{id}`). Placeholder text updated in both boxes to: "Type obs. no. from previous report (e.g. 1.3) — sentence auto-built on save". Hint text added below editing panel LARR box explaining the format. |
| Dec 2026 | Both DEV + LIVE | Bug fix: RO/HO reviewer file now shows full Report Overview | `generateReviewerHtml()` previously included only observations and recommendations. Added a collapsible "Report Overview" section between the stats bar and the observation cards, containing: (1) **Branch & Audit Information** grid (branch name, code, region, city, audit type, report no., audit visit dates, period covered, branch head, previous audit date, prepared by, report date) — empty fields are hidden; (2) **Sensitivity Matrix** and **COSO Framework Analysis** tables, generated by calling `buildAnalysisHtml()` at file-generation time and embedding the static HTML. The overview section starts expanded and can be collapsed by clicking the header. Applied to both LIVE and DEV. |
| Dec 2026 | Both DEV + LIVE | Bug fix: LARR year shows 2026 when RA loaded report shows 2021 — third-pass fix | Root cause: Previous fix made `_buildLarrSentence()` ignore the `year` parameter entirely and always use `brprev`. This was too aggressive — `_larrAutoFillFromRA()` passes the actual previous report's year (from RA detection, e.g. 2021) in the `year` param, but it was silently discarded. If `brprev` was not set, no year appeared; if `brprev` was set to any 2026 date, the sentence showed 2026. Additionally, `_larrFixYear()` returned early when `brprev` was empty, so old sessions with 2026 stored in `lastRefMap` were never corrected. Fix 1: `_buildLarrSentence()` now uses a 3-priority chain — `brprev` year (most reliable) → `year` param (from RA detection) → blank. `new Date().getFullYear()` is never used. Fix 2: `_larrFixYear()` now falls back to the most recent loaded RA report's date when `brprev` is empty, so stored LARR entries with wrong year (e.g. 2026) are corrected on next session load even when `brprev` has not been manually set. Applied to both LIVE and DEV. |
| Nov 2026 | DEV only | New feature: Cloud Activity Log — operational audit trail | Logs 13 event types (login, branch_open, branch_switch, session_load, partner_load, cloud_save, merge, send_ro, send_ho, issuance, admin_action, sensitivity, coso) to a localStorage queue (`_BRAINS_ACT_QUEUE`). `_actStartTimer()` starts a 10-minute interval batch flush (`_actFlush`) that appends events to per-auditor files `sessions/_system/activity_{slug}.json` in `brains-sessions`. Per-auditor files eliminate write conflicts; batching keeps API calls well under the 5,000/hour GitHub limit. Hooks placed in: `_pwGrantAccess` (login), `_brPickerStartNew`/`_brPickerLoadSession` (branch_open/partner_load/session_load), `_brSwLoad` (branch_switch), `cloudSave` (cloud_save), `_csLoadFile` (session_load/partner_load), `_csDoSubmitReviewRequest` (send_ro/send_ho), `_adminBranchSaveToCloud` (admin_action). Page also flushes on `beforeunload`. Admin Panel 7th tab "Activity Log": `_adminRenderActLog()` — merges local queue + all cloud auditor files, displays timeline table, filters by event type/auditor/date, exports CSV. Key functions: `_actLog()`, `_actFlush()`, `_actStartTimer()`, `_actCurrentUser()`, `_actCurrentBranch()`, `_alGetMerged()`, `_alRender()`, `_alApplyFilter()`, `_alExportCsv()`, `_alLoadCloud()`. |
| Dec 2026 | Both DEV + LIVE | Bug fix: Auditee Copy observation summary table — observations not sorted by numeric label within category groups | Root cause: `scCatGroups()` grouped observations by category preserving their `obsOrder` global insertion sequence. Within a category, an obs at global position 11 (label 1.12) appeared before obs at position 3 (label 1.4). Fix: added numeric sort on `obsList` using `_scRptLabels` values before iterating each category group. Sort splits labels on `'.'` and compares each segment as an integer, so `1.9 < 1.10 < 1.12` correctly. Applied to `downloadSoftCopy()` in both LIVE and DEV. |
| Dec 2026 | Both DEV + LIVE | Bug fix: Inline table header text overflows horizontally with scrollbar in FIR "View as Written" modal | Root cause: `_rowsToTable()` used `white-space:nowrap` on `<th>` header cells, preventing wrapping. Fix: changed to `white-space:normal;word-break:break-word` so long header text wraps like body cells. Applied to both LIVE and DEV. |
| Dec 2026 | Both DEV + LIVE | Bug fix: Detect Repeats finds no matches when previous audit JSON session is uploaded | Root cause: `ra_addLoadedReport()` call for JSON files passed only `ra_sessToDocxSens(sess)` for `docxSens` and left `docxObsList` undefined. `detectRepeatsFromPrevReport()` requires `docxObsList` for structured title-matching; when null it falls to text-search mode using `ra_buildTextFromSession()` output which only contains obs IDs (OBS_001...), never titles — zero matches found. Fix: added `ra_sessToDocxObsList(sess)` that builds `[{ref:'', title, content, catKey}]` by looking up each selected ID in `DB.observations` and `_retiredObs`. Now passed as `docxObsList` so structured title-overlap matching runs correctly. File list now shows "X observations read — repeat detection available" for JSON sessions. Applied to both LIVE and DEV. |
| Dec 2026 | Both DEV + LIVE | Enhancement: LARR ref auto-filled from previous JSON session obs labels | Follow-up to the Detect Repeats JSON fix. Previously `ra_sessToDocxObsList()` set `ref:''` for every obs entry, so after clicking Apply the LARR field was always blank for JSON uploads (auditor had to type the ref manually). Fix: added `ra_sessLabels(sess)` helper that replicates the `getObsReportLabels()` area-grouped algorithm using the previous session's `obsOrder`, `selIds`, and `customs`. Each obs entry in `ra_sessToDocxObsList()` now carries its correct previous-report label (e.g. `'1.3'`). When Apply is clicked, LARR auto-fills with the standard sentence referencing that label — matching the behaviour auditors already get with Word `.docx` uploads. Applied to both LIVE and DEV. |
| Dec 2026 | Both DEV + LIVE | Bug fix: RO/HO auditee responses missing from Final Issuance Report | Root cause: `respText()` inside `generateIssuedReport()` read `respROMap[o.id]` for the RO/HO supervisor response — but `respROMap` is never populated anywhere in the code. The actual RO/HO section responses (loaded via Distribute → "Load RO Response" / "Load HO Response") are stored in `respSectROMap` and `respSectHOMap`. `renderRpt()` correctly reads from those maps, but `generateIssuedReport()` did not, so `resp.ro` was always null and no RO/HO auditee response ever appeared in the FIR synopsis detail panel, full obs cards, "View as Written" modal, or Word export. Fix: one-line change — `ro` now falls through: `respROMap` → `respSectROMap` → `respSectHOMap`. Applied to both LIVE and DEV. |
| Dec 2026 | Both DEV + LIVE | Bug fix: Auditee Copy attachment — photos and PDF not selectable in file picker | Root cause: the `accept` attribute used `image/*` (a MIME type) but no explicit image extensions. Windows file pickers on BEAMS machines do not convert `image/*` to extensions, so photos were hidden or inaccessible. Additionally, there was no visible hint text telling the auditee what file types could be attached — auditors assumed only Word/Excel were supported. Fix: (1) added explicit extensions `.jpg,.jpeg,.png,.gif,.bmp,.webp` alongside `image/*` in the `accept` attribute so the Windows file picker correctly shows photos; (2) added a visible hint line beneath the section header: "Supported: Photos (JPG, PNG) · PDF · Word (.docx) · Excel (.xlsx)". Note: existing circulated auditee copy files must be regenerated from BRAINS to get the fix — old HTML files have the old `accept` attribute embedded. Applied to both LIVE and DEV. |
| Dec 2026 | Both DEV + LIVE | Bug fix: FIR HIGH RISK links — synopsis row not visible after click (collapsed cat-group) | Root cause: synopsis table rows (`syn-row-{id}`) live inside `cat-group-body collapsed` divs that start collapsed. `highlightSynRow` called `getBoundingClientRect()` on the hidden row, returning `rect.top=0` and `rect.height=0`. `smoothScrollTo` was therefore called with ~0, scrolling to the page top — the user saw a "blink" with nothing shown. Fix: added ancestor traversal in `highlightSynRow` (same pattern as `kpiDetail`) to call `toggleCatGroup` on any collapsed `cat-group-body` ancestor before scrolling. Added 80ms `setTimeout` delay so the expand animation completes before the row's position is computed. Applied to both LIVE and DEV. |
| Dec 2026 | DEV only | New feature: Supervisor Review modal — redesigned summary table with per-obs decisions + full-screen detail overlay | Complete redesign of `_supBuildReviewModal()` obs section. **Summary table**: all observations displayed in two compact sections — Repeated and New — each with an "Approve All" bulk button. Each row shows obs#, truncated title, sensitivity badge, A (Approve) / ~ (Suggest) / ✗ (Reject) icon buttons, decision label, and Detail button. Row background and border update instantly to green/amber/red on decision. **Detail overlay**: clicking Detail opens a full-screen overlay showing complete observation data (sensitivity, COSO, finding, recommendation, branch notes, BH/RO/HO responses, annexures), decision buttons, decision comment textarea, and Previous/Next navigation across all observations. Changes made in the detail overlay sync immediately back to the summary table. **Decision comments**: comment textarea appears under each row when Suggest/Reject is selected; also shown/edited in detail overlay and synced both ways. **Progress counter**: "X of N decided ✓" badge in the section header updates on every click; "Submit to Auditor" button (renamed from "Update Review") gets id `_supSubmitBtn`. **obsOrder added to sessData**: `_supOpenReview()` and `_supOpenReviewFromViewer()` now pass `sess.obsOrder` in sessData so Repeated/New classification is derived from the auditor's actual obsOrder rather than guessing. New functions: `_supUpdateProgress()`, `_supBulkApprove(type)`, `_supShowObsDetail(idx)`, `_supDetailSyncDecButtons(obsId)`, `_supSyncDetDecCmt(safeId)`. All existing submit-collect IDs preserved (`_supObsComment_modal_*`, `_sobDecCmt_*`). |
| Dec 2026 | DEV only | Enhancement: Supervisor Review modal — decision-driven layout, no confirmation dialogs | Clicking Overall Decision button now applies instantly with no confirmation dialog. **Approve**: observation table hides, all observations auto-marked Approved, optional approval note shown — supervisor done in 2 clicks. **Request Changes**: observation table stays visible for per-obs decisions. **Reject**: observation table hides, only rejection reason box shown. Decision is fully reversible by clicking a different button. Removed both dialogs (Confirm Approval 3-bullet dialog + Change Decision? dialog). `_supSelectDecision` simplified to a single `_supApplyDecision` call. `_supApplyDecision` updated: Approve path calls `_supBulkApprove` for both sections; Reject path hides obs table (previously showed it). |
| Dec 2026 | DEV only | Enhancement: Supervisor Review modal — Clear All button + inline communication trail badges | Added "× Clear All" button next to each "Approve All" in section header; clears only Approved decisions (Suggest/Reject left untouched). `_supBulkApprove(type, clearAll)` updated to accept second parameter. Added color-coded trail badges per observation row to surface prior communication at a glance: green pill "💬 Replied" when auditor has replied to a previous supervisor comment; amber pill "📌 Commented" when supervisor left a previous comment with no auditor reply yet. Clicking the badge expands an inline panel below the row showing full supervisor comment + auditor reply text. Observations with no prior communication show no badge. New function `_supToggleTrail(id)`. |
| Dec 2026 | DEV only | New feature: Observation Data Bank Change Management — Phase 1 (Proposal UI) | Auditors can now propose amendments or additions to the standard Observation Data Bank directly from the report screen. Standard obs cards get an amber "⚑ Propose Std. Change" button; custom obs cards get a green "⊕ Propose to Add to Bank" button. Each opens a modal with original/proposed text comparison or new obs entry form, plus reason and optional keyword fields. Proposals saved to per-auditor cloud file `sessions-dev/_system/obs_proposals_{slug}.json`. Local queue `_BRAINS_OC_QUEUE` batches proposals until cloud flush. Key functions: `_ocShowProposeModal(obsId)`, `_ocSubmitProposal(obsId)`, `_ocFlushProposals(cb)`, `_ocShowAddToBankModal(obsId)`, `_ocSubmitAddToBank(obsId)`. |
| Dec 2026 | DEV only | New feature: Observation Data Bank Change Management — Phase 2 (Supervisor Review Panel) | Proposals panel injected at the top of the Supervisor Review modal (`_supBuildReviewModal`). Each proposal shown as a collapsible card with: proposal type badge (Amendment / New to Bank), proposer info, word-level diff (for amendments — using `_rvDiffHtml` ported from LIVE), proposed obs/rec text, reason. RO Supervisor sees Recommend / Not Recommend buttons. HO Supervisor sees Approve / Reject buttons. "Save Decision" writes decision + audit_trail entry back to the same per-auditor proposals cloud file. `_supOpenReview()` now also fetches proposals file and passes to modal builder. Key functions: `_ocRenderProposalsPanelHtml(proposals, role, auditorSlug)`, `_ocSupSelectDecision(proposalId, decision)`, `_ocSupSaveDecision(proposalId, auditorSlug)`. |
| Dec 2026 | DEV only | New feature: Observation Data Bank Change Management — Phase 3 (Auto bank update + auditor notification) | When HO Supervisor approves a proposal: `_ocWriteBankDelta()` reads proposal from cloud, builds a delta record `{delta_id, action, obs_id, new_obs, new_rec, approved_at}` (or `{new_entry}` for add), applies it to `DB.observations` in memory, calls `save()`, and writes the delta to shared cloud file `sessions/_system/obs_bank_deltas.json`. For add-to-bank proposals: `_ocNextObsId()` auto-assigns next OBS_XXX id; a RBAF review note is shown on the approval card reminding Kamran to verify keyword coverage against SRR_* mappings before the next HTML release. On auditor session load (2s after `_doAutoRestore()`): `_ocCheckBankUpdates()` fetches the shared deltas file, applies all deltas via `_ocApplyBankDeltas()` to in-memory `DB.observations`, then checks `selIds` for affected obs not yet acknowledged (key `_BRAINS_OC_BANK_ACK` in localStorage). If any found, `_ocShowBankUpdateBanner()` injects an amber banner at the top of the RP report panel listing each affected obs with two action buttons: **"Use Updated Standard"** — clears `obsEdits[obsId]`, re-renders report, auto cloud saves; **"Keep My Version"** — acknowledges delta, dismisses row, leaves `obsEdits` intact. Per-decision acknowledgements stored in localStorage so banner never re-appears for the same delta. |
| Dec 2026 | DEV only | Enhancement: Region access control hardening — `_VALID_REGIONS` constant, normalisation, validation, warning badges | Added `var _VALID_REGIONS = ['Center','North','South']` as module-level single source of truth. Added `_normaliseRegion(raw)` helper — trims, case-insensitive match against `_VALID_REGIONS`, returns canonical form or `''` for invalid values. `_userRegions()` now normalises every entry in the stored `regions[]` array — protects against direct `users.json` edits and case drift. `_supInRegion()` updated to call `_normaliseRegion()` for both the branch region and each filter entry — invalid region strings now fail-closed (excluded) instead of silently matching. Both user-save paths (`_adminSaveUserForm` and `_umSaveUserForm`) now also save auditor regions (previous code only saved supervisor regions — auditor regions were silently deleted on edit). Both paths validate regions through `_normaliseRegion()` before writing, preventing junk values reaching cloud. Admin Panel user list (`_adminRefreshUsers`) and Users tab (`_umRefreshList`) both show amber "⚠ No regions — sees all" badge on supervisor cards with no regions assigned, so Kamran can spot unconfigured accounts at a glance. |
| Dec 2026 | DEV only | New feature: Review trail for supervisor in review modal | RO Supervisor can see full multi-round conversation history (their previous comments + auditor replies) directly in the Supervisor Review modal per observation. Each obs row with prior communication shows a coloured trail badge: green "💬 Replied ▼ Trail" (auditor replied) or amber "📌 Commented ▼ Trail" (awaiting reply). Clicking the badge expands an inline panel showing the full back-and-forth. Arrow flips to ▲ when open. `_supToggleTrail(id)` handles toggle + arrow update. Trail data sourced from `rv.reviewHistory[]` entries. |
| Dec 2026 | DEV only | New feature: RO → HO forward workflow | RO Supervisor can forward a report to HO Supervisor for final review. Purple "► Forward to HO Supervisor" button appears: (1) on each Pending Review card in the dashboard, (2) in the Review dropdown menu (always visible for RO Supervisor). `_rvForwardToHO()` reads branch info from `getHdrVals()`. HO Supervisor dashboard only shows reports explicitly forwarded by RO (filtered by `hoForwardedBy` field in review JSON). |
| Dec 2026 | DEV only | New feature: Final Issuance Report access control | Three-part: (1) Auditor and RO Supervisor get "Preview Final Report" (watermarked, red banner, saved as `*_PREVIEW.html`, not logged as issuance). (2) HO Supervisor gets "Generate Final Issuance Report" in review modal — auto-loads auditor session, official issuance, logged. (3) `_rvLaunchPreviewReport()` sets `window._irPreviewMode=true` then calls `generateIssuedReport()`; `saveAsFinal()` checks this flag for watermark injection and skips `_issueMarkAndSave()`. |
| Dec 2026 | DEV only | Enhancement: Developer credit on login screen | "First time? Open User Guide" box replaced with gold left-border developer credit block: "Kamran Saleem / Senior Manager Systems & Audit / Beaconhouse Group". DEV only. |
| Dec 2026 | DEV only | Enhancement: Role label in toolbar badge | `_umShowLoginBadge()` now appends role name (Auditor, ROC Supervisor, RON Supervisor, ROS Supervisor, HO Supervisor, Administrator, Viewer) after the username in the toolbar badge, separated by a faint vertical divider. `_roleLabelMap` defined inside the function. DEV only. |
| Dec 2026 | DEV only | Enhancement: Hide auditor-only Review menu items for RO Supervisor | "Send to RO Audit Supervisor", "Load RO Supervisor Review", "Load RO Review for HO" hidden in `_applyRoleUI()` for all RO Supervisor roles. "► Forward to HO Supervisor" always visible for RO Supervisor. DEV only. |
| Dec 2026 | DEV only | Enhancement: Hide Admin Panel and User Management from Cloud menu for non-admin | Both buttons now admin-only via `_applyRoleUI()`. DEV only. |
| Dec 2026 | DEV only | Bug fix: "userObj is not defined" on Submit to Auditor (2nd round) | `_supWriteReviewNotif()` referenced free variable `userObj` not in scope (line ~31161). Fixed by replacing with `var _notifUser=_umGetCurrentUser()||{}` and using `_notifUser.role`. LIVE was unaffected (used correctly scoped `userObj2`). |
| Dec 2026 | Both DEV + LIVE | Bug fix: Auditor blocked by confusing error when clicking "Send to RO Supervisor" on 2nd round | `_csSubmitReviewRequest()` guard showed a long technical message. Fix: show brief friendly toast + auto-trigger `_csLoadReviewCloud('ro')` after 500ms so auditor lands directly in the reply panel instead of seeing an error. |
| Dec 2026 | Both DEV + LIVE | New feature: Review status banner (soft lock) for auditors | When auditor opens their session, BRAINS checks cloud review status and shows a colour-coded banner at top of RP panel: amber = pending with supervisor, blue = changes requested, red = rejected. New functions: `_rvStatusBannerCheck()` (fetches review JSON, calls `_rvShowStatusBanner()`), `_rvShowStatusBanner(status, supName)` (injects/removes coloured div with X dismiss). Triggered: session load via `_doAutoRestore()` Phase 4 hook (3s delay); after sending to supervisor (1s delay); after submitting reply (1s delay). No hard blocking — information only. |
| Dec 2026 | DEV only | Enhancement: Per-obs decision buttons show icon + label | Replaced plain ✓ ~ ✗ symbols with stacked icon+label buttons in Supervisor Review modal obs rows: OK / Suggest / Reject. `_dbsCol` style variable used for consistent column-flex layout. DEV only. |
| Dec 2026 | DEV only | Enhancement: Trail badge shows ▼ Trail / ▲ Trail toggle | "Replied" (green) and "Commented" (amber) badges in supervisor review modal now show "▼ Trail" suffix. `_supToggleTrail()` updated to flip arrow on expand/collapse. DEV only. |
| Dec 2026 | DEV only | Enhancement: Supervisor Review modal wider (680→980px, 90→94vh) | Modal and detail overlay both widened to 980px max-width and 94vh max-height for better use of widescreen monitors. DEV only. |
| Dec 2026 | Both DEV + LIVE | Bug fix: Auditor panel shows old supervisor comment instead of latest round | Root cause: round 1 supervisor comments saved to `obsComments` (old flag system); round 2+ comments from redesigned modal go into `obsDecisionComments` (new system). `_supShowReviewCommentPanel()` only read `obsComments`, so round 2 comments never appeared. Fix: merge both maps into `_mergedObsCmts` before building the panel; `obsDecisionComments` takes priority. `hasPerObsComments` updated to use merged key count. Applied to both DEV and LIVE. |
| Dec 2026 | DEV only | Enhancement: Amendment highlighting for RO Supervisor in review modal | Three-part implementation so RO Supervisor can spot auditor-amended observations instantly. (1) Amber strip at top of obs section lists all amended obs with clickable links. (2) Each amended obs card gets amber left-border and "✎ Auditor Amended" badge. (3) "Show Amended Only" toggle filter hides all non-amended rows. `_supAmendFilterOn` module-level flag; `data-amended` attribute on each `._sup-obs-row` wrapper drives the filter. `_supToggleAmendedFilter()` applies/removes filter. `_supObsFilter()` search combines both conditions (`&&`) so search and amended filter work together without conflict. |
| Dec 2026 | DEV only | Bug fix: `_supBulkApprove` bypassed read-only guard | Function wrote directly to `window._supObsDecisions` without checking `window._supReviewReadOnly`. Added guard at function entry: `if(window._supReviewReadOnly) return;`. |
| Dec 2026 | DEV only | Bug fix: `_supFindUndecided` cycled to hidden rows when amended filter active | "Find undecided" button appeared to do nothing if the first undecided obs was hidden by the amended filter. Fix: skip `._sup-obs-row` wrappers with `style.display==='none'` in the undecided scan loop. |
| Dec 2026 | DEV only | Enhancement: "✎ In Progress" blue badge in Branch Progress for unsubmitted sessions | `_supRenderProgress` now shows a blue "✎ In Progress" pill for branches where `rv.status` is undefined or empty (auditor working but not yet submitted to supervisor). Supervisors cannot open these (by design — no review data exists). Applies to both RO and HO Supervisor via the shared `_supRenderProgress` function. |
| Dec 2026 | DEV only | Bug fix: Per-obs A/S/R buttons hidden when supervisor selected Approve or Reject overall decision | Root cause: `_supApplyDecision` set `obsCommentSection.style.display='none'` for Approve (line ~32103) and Reject (line ~32119). `showFull` was `var showFull=(existingDecision!=='approved')` so reopening an already-approved report hid the section. Fix: `obsCommentSection` stays `display:block` for all three overall decisions; `showFull=true` always. Auto-approve bulk-fire still works for the Approve path. |
| Dec 2026 | DEV only | Bug fix: Auditor Replies overlay (round 2) missing auditee responses, annexures, and supervisor round-1 comments | Three root causes in `_supViewAuditorReply`. (1) Supervisor's round-1 per-obs comments invisible: redesigned modal saves to `obsDecisionComments`; overlay only read legacy `obsComments`. Fix: read both and merge (`obsDecisionComments` takes priority). (2) Auditee (Branch Head) response missing: `sd.respBHMap` was never read from the fetched session file. Fix: read it and render per obs in a blue-tinted box between obs text and supervisor comment. (3) Annexures missing: `sd.annexMap` and `sd.annexures[]` were never read. Fix: read both and render annexure letter + description per obs. `_buildReplyOverlay` signature extended to 7 params: `(obsLk, ordIds, respBHLk, annexLk, annexList, sensLk, cosoLk)`. |
| Dec 2026 | DEV only | Enhancement: Auditor Replies overlay shows sensitivity rating and COSO component per obs | `sensitivityMap` and `cosoMap` now read from the fetched session file in `_supViewAuditorReply`. Rendered as inline badges on each obs card header: sensitivity is colour-coded (red/orange/blue/green), COSO is a semi-transparent white pill on the dark-green header bar. |
| Dec 2026 | DEV only | Enhancement: COSO badge added to round-1 review modal summary row | `_renderObsSection` now renders a COSO component blue-pill badge alongside the existing sensitivity badge (line after `od.sensVal` badge). Both badges are visible at a glance on each obs card without opening Detail. Auditee response and annexures remain fully available via the Detail button (shown there since the redesign). |
| Dec 2026 | DEV only | Bug fix: HO Supervisor detail overlay shows full RO-Auditor communication thread (3-part) | (1) `_supDoLoadSession` now fetches `{roBaseKey}_reply.json` when HO opens review — stored as `window._supRoAudReplyForHO` so the auditor's replies to RO are available in the detail overlay. (2) Obs title rows in the HO top "RO Supervisor's Review" summary section are now clickable — each navy header has `onclick="_supShowObsDetail(idx)"` opening the full detail overlay for that observation. idx map built from `obsList` (not `window._supReviewObs` which is not yet populated at that point in the render). (3) `_supShowObsDetail` now shows an "RO Supervisor — Communication Thread" section for HO Supervisor with RO's per-obs comment (blue stripe, reads `obsDecisionComments` first, falls back to `obsComments`) and Auditor's reply to RO (green stripe, indented). Section only renders when at least one of those values is non-empty. All outer catch paths in `_supDoLoadSession` updated to clear both `_supRoRvDataForHO` and `_supRoAudReplyForHO` together. |
| Dec 2026 | DEV only | Enhancement: "← Summary" button + always-visible comment box in detail overlay | Added a gold "← Summary" button in the detail overlay header bar (left of the ✕ button) so supervisor can return to the summary modal in one click. Comment textarea below the decision buttons (`_detDecCmtBox_`) is now always `display:block` regardless of decision type (Option B) — supervisor can add a note even when approving. `_supDetailSyncDecButtons` updated to keep it always visible. Comment typed in the detail overlay is synced to `_sobDecCmt_` via `_supSyncDetDecCmt` on every keystroke and collected into `obsDecisionComments` at submit time — saves correctly for all decision types including Approve. |
| Dec 2026 | DEV only | Bug fix: Audit View not shown in Auditor Replies overlay when auditor replied overall | Root cause: `_buildReplyOverlay` built `rKeys` by filtering `ordIds` to only obs that had an entry in `replies[]`. When the auditor replied overall (not per-obs), `replies['OBS_xxx']` was undefined for the obs with Audit View, so it was excluded from `rKeys` entirely and its card was never rendered — the Audit View was silently dropped. Loop skip condition `if(!replies[id]) return` compounded the issue. Fix: (1) `rKeys` filter now includes obs where `avLk[k]` is non-empty in addition to `replies[k]`; (2) loop skip changed to `if(!replies[id]&&!avLk[id]) return`. Result: an obs whose auditor filled the Audit View now appears as its own card in the overlay even when the auditor replied overall rather than per-obs, with the Audit View card rendered before the Communication Trail separator. |
| Dec 2026 | DEV only | Enhancement: Audit View shown in Supervisor review detail overlay | `avMap` (auditor's "Audit View" per obs — written when auditee marks "Not Agreed by Auditee") was saved/restored correctly in sessions but never shown to supervisors. Fix 1: `avMap:sess.avMap\|\|{}` added to `sessData` construction; `_sdAv` extracted; `avText:(_sdAv[o.id]\|\|'')` added to each `od` object in `window._supReviewObs`; rendered in `_supShowObsDetail` as a navy-headed card "🗒 Audit View — Auditor's Position on this Observation" (blue background, `esc()` with `white-space:pre-wrap`) after the auditee responses and before the Annexure section. Applies to both RO and HO Supervisor (shared `_supShowObsDetail` function). Fix 2: `avLk` added as 8th parameter to `_buildReplyOverlay`; extracted from `sd.avMap` of the latest cloud session fetched in `_supViewAuditorReply` (so if auditor filled Audit View after initial submission, it still appears); rendered after Auditee Response and before Annexure in the per-obs card. A "— Communication Trail —" separator line added between the Audit View / Annexure (report content) and the supervisor comment / auditor reply (action trail) to make the two chains visually distinct. `_buildReplyOverlay` signature now 8 params: `(obsLk, ordIds, respBHLk, annexLk, annexList, sensLk, cosoLk, avLk)`. |
| Dec 2026 | DEV only | Bug fix: FIR section heading shows "Section 2 — New Observations" for first-audit (all-new) sessions | Root cause: `synTable()` and `cardSection()` calls in `generateIssuedReport()` always passed the hardcoded label `'Section 2 — New Observations'` for new obs. For a first audit with no repeated observations, the Repeated section is empty and skipped (both functions return `''` for empty lists), leaving only the new obs section — but it was still labeled "Section 2". The user saw "Section 2" in both the Synopsis table header and the full observation cards section heading with no "Section 1" anywhere, making it appear duplicated and incorrectly numbered. Fix: replaced the hardcoded `'Section 2'` with `(repeated.length>0?'Section 2':'Section 1')` for both `synTable` and `cardSection` calls. Observation numbering (1.1, 1.2, … from `getObsReportLabels()`) was already correct — only the section heading text needed updating. |
| Dec 2026 | DEV only | Bug fix: FIR synopsis shows section heading twice for first-audit sessions | Follow-up to previous fix. Even after renumbering to "Section 1", the heading appeared twice: once inside the Synopsis card (as a bold label above the category groups) and once as the main section heading below the synopsis. Root cause: `synTable()` always rendered the section header div regardless of whether there was more than one section. For multi-section reports the label is needed to separate Section 1 (Repeated) from Section 2 (New) in the synopsis; for first-audit single-section reports it is redundant. Fix: (1) `synTable()` now only renders the header div when `secLabel` is non-empty (`if(secLabel) h+=...`). (2) The `synTable` call for new obs passes an empty string `''` as `secLabel` when `repeated.length===0`, so no header appears in the synopsis card for first-audit reports. The full section heading below the synopsis (from `cardSection`) still shows "Section 1 — New Observations" exactly once. |

# Trap Audit System — NFC linking + sync fixes

Two archives at the repository root contain **only the changed files**, with their
original folder structure preserved:

| Archive | Contents |
|---|---|
| `trap-audit-app-changed-files.zip` | Flutter app — 10 files (9 changed, 1 new) |
| `trap-audit-backend-changed-files.zip` | Spring Boot backend — 3 files |

To apply, extract each archive over the corresponding project folder and rebuild.

---

## 1. NFC: tapping a tag did nothing and no UID was ever captured

### Root cause

The project depends on `nfc_manager: ^4.1.0` (resolves to 4.4.x), but
`lib/services/nfc_service.dart` was written against the **3.x** API:

* `NfcManager.instance.isAvailable()` **does not exist in 4.x**. It threw,
  the `catch` swallowed it, and `isAvailable` always returned `false` — so every
  scan bailed out with "NFC not available on this device" before the reader was
  even started.
* `NfcTag.data` is an opaque `Object` (a Pigeon `TagPigeon`) in 4.x, **not** a
  `Map<String, dynamic>`. Every `data['nfca']['identifier']` lookup failed, so
  even a successful tap produced `null` and the UI said "scan cancelled".

### Fix (`lib/services/nfc_service.dart`)

* Availability is read with `NfcManager.instance.checkAvailability()` and mapped
  to a real message: *unsupported* / *NFC turned off* / *reader busy* / *timeout* /
  *tag detected but UID unreadable*. No more silent "cancelled".
* UID extraction now uses the 4.x tag wrappers, in order:
  1. `NfcTagAndroid.from(tag)!.id` — Android, covers NFC-A/B/F/V, Mifare, IsoDep
  2. `MiFareIos.from(tag)?.identifier` — iOS ISO 14443
  3. `Iso15693Ios.from(tag)?.identifier` — iOS ISO 15693
* UID is emitted as upper-case hex with no separators, and
  `NfcService.normalizeTagId()` cleans up UIDs that arrive as `A1:B2:C3`.
* `readTag()` returns a typed `NfcReadResult` (uid + reason). `readTagId()` is
  kept as a thin wrapper so other screens keep working.
* A stale session from a previous screen is cleared before retrying.

### Linking behaviour (`lib/services/nfc_tap_handler.dart` — new)

One shared resolver used by every NFC entry point:

1. local SQLite (`traps.nfc_tag_id`, case-insensitive, normalised)
2. server `GET /api/traps/by-nfc/{uid}` — so a tag linked on another device opens
   immediately, even if it has not been pulled yet
3. nothing found → caller shows **Register Now** with the scanned UID pre-filled

The trap fleet icon and the inspection screen both call this now; previously each
screen had its own copy of the lookup with different bugs.

**Bug fixed along the way:** the server lookup cached the trap with
`trapRepository.create()`. A trap that already existed locally made that INSERT
throw a UNIQUE violation; the exception was swallowed and the screen reported
"Tag Not Registered" **for a tag that was linked**. It now uses `upsert()`, and a
successful server lookup still opens the trap even if caching fails.

`RegisterTrapScreen` also refuses a UID that is already linked to another trap
(the server rejects that push, which used to leave the trap stuck forever).

---

## 2. Online sync: edits reappeared / reverted

### Root cause

`SyncApiRepository` always sent `version: 0` with every change, while the server
applies last-write-wins using `clientVersion < server.getVersion()`:

```
server row version = 1
client sends version 0  →  0 < 1  →  "conflict"  →  server copy wins
```

So **after the first successful push, no edit to that record could ever be
saved** — the server restored its own copy and the client marked the change as
synced and deleted nothing. It looked like edits "did not stick".

### Fix

* `app_database.dart`: every master table now has `server_version`, and the
  outbox has `entity_version` (schema v3, additive migration — no data loss).
* `sync_api_repository.dart`: the push reads the row's **current** version at push
  time (not the value captured when the change was queued), so two offline edits
  to the same row are pushed in order and both apply.
* Push results are read with the **real key names**. The backend serialises
  `server_version` / `error_message`, while the client was reading
  `serverVersion` / `errorMessage` — every error message was `null`.
* On `ok` the returned `server_version` is stored on the row.
* A migration reset of `last_sync_at_ms` forces one full pull so upgraded
  installs get real version numbers (otherwise their cached rows would still say
  version 0 and their next edit would conflict once).

### Fixed: inspections never synced

The payload sent `inspection.inspectionTime.toIso8601String()`, which produces a
local timestamp with no offset (`2026-11-30T11:17:00.123`). The backend parses it
with `Instant.parse()`, which **requires** `Z` or an offset — it threw for every
single inspection. Now sent as `.toUtc().toIso8601String()`.

### Fixed: trap edits never synced

`installation_date` was sent as a full ISO timestamp while the backend parses
`java.time.LocalDate`. `LocalDate.parse` threw, so every trap edit failed on the
server and retried forever. Now sent as a date only (`YYYY-MM-DD`). The register
form now sends this field too.

---

## 3. Online sync: records silently missing on a device

### Root cause (backend)

`SyncEngine.pull()` built the response and stamped `server_time` with
`Instant.now()` **after** running the queries. Any row written between the query
and the response was newer than the cursor the client stored — so that client
never received it, and only a full re-sync recovered it.

### Fix

`serverTime` is now the moment the query **started**. Records written after that
instant are re-sent on the next pull (upserts are idempotent).

The client also rewinds its cursor by 5 seconds (`pullOverlapSeconds`) because
the server filter is strict `updated_at > since`, so a row written at exactly the
cursor instant would otherwise be skipped forever.

---

## 4. Local database: what happens to it after sync (your question)

**The queue is emptied; the master data is not — and that is deliberate.**

* `sync_queue` is an **outbox**, not a log. Each entry is **deleted** the moment
  the server acknowledges it. Before this change, acknowledged rows stayed in
  `sync_queue` forever with `status='synced'`, so the table grew without bound and
  every `INSERT` scanned it.
* Any legacy `synced` rows are pruned after each pull (`AppDatabase.pruneSyncedQueue`).
* Failed entries retry, but only up to `maxPushAttempts` (10). Past that they are
  parked as `dead` instead of being retried on every sync forever.
* `customers / sites / traps / inspections / audits` are **kept** — they are the
  offline cache the app reads from. Deleting them after sync would break the
  app the moment the network drops. Only rows the server reports as deleted are
  removed locally.
* "Force Full Re-Sync" in Settings still resets the cursor and re-downloads
  everything; it merges, it does not wipe.

### Fixed: pull used to destroy records

`INSERT OR REPLACE` is implemented in SQLite as DELETE-then-INSERT. With
`PRAGMA foreign_keys = ON` that DELETE **cascaded**, so refreshing a customer
wiped its sites, traps and inspections ("sites and traps disappear after editing a
customer"). All upserts are now UPDATE-then-INSERT by primary key, which never
deletes a row. Foreign keys are disabled only for the bulk pull, to tolerate a
child arriving before its parent.

### Fixed: pull could overwrite unsynced work

If a push failed, the following pull used to replace the local row with the
server's copy and the local edit was lost. The pull now skips any entity that
still has a pending outbox entry; it is re-pulled after its push succeeds.

### Fixed: deleted records resurrected

A conflict whose server payload had `deletedAt` set used to be upserted back into
SQLite. It is now deleted locally instead.

---

## 5. Other sync fixes

* **Queue id collisions.** `sync_<millis>_<entityId>` collided when two edits to
  the same record happened in the same millisecond; the second `INSERT` threw and
  the change vanished. Now a UUID.
* **Dropped sync requests.** `SyncService.syncNow()` returned `0` if a sync was
  already running, so a save made during a sync waited for the next manual
  trigger. It now sets a re-run flag and the running loop repeats.
* **Background sync.** A 5-minute opportunistic flush was added (skipped while
  logged out) so changes from other devices arrive without pull-to-refresh.
* **Queue ordering.** `ORDER BY queued_at, rowid` keeps a create ahead of the
  update that follows it.
* **Device id.** The push body now uses `DeviceIdService`, the same id the
  `X-Device-Id` header carries, instead of an independently generated value.

---

## 6. Backend fixes

| File | Change |
|---|---|
| `sync/SyncEngine.java` | Each pushed change now runs through `TransactionTemplate`. It called its own `@Transactional` method on `this`, which bypasses the Spring proxy — **no transaction was ever started**, so a failure mid-change left a half-written record that was then re-pushed. |
| `sync/SyncEngine.java` | `pull()` cursor = query start (see §3). |
| `sync/SyncEngine.java` | New guards: an NFC UID or a `trap_id` already used by another active trap returns a clear `error` result instead of a silent failure. V6 dropped the DB UNIQUE indexes, so these checks were missing entirely. |
| `sync/SyncEngine.java` | New `errorResult(...)` helper (the app now shows the message). |
| `repository/TrapRepository.java` | `findByNfcTagIdIgnoreCase` returning a `List`. The old exact-match `Optional` threw `IncorrectResultSizeDataAccessException` when a duplicate UID existed. |
| `controller/TrapController.java` | `/api/traps/by-nfc/{id}` uses the case-insensitive lookup — a UID scanned in a different case now resolves instead of 404. |

---

## Verification performed

* `flutter analyze` (Flutter 3.50.1, after `flutter pub get`): **no errors in any
  changed file.** The only remaining error in the project is pre-existing and
  unrelated: `test/widget_test.dart` still references the old `MyApp` class.
* `mvn -DskipTests compile` (JDK 17, Maven 3.9.9): **BUILD SUCCESS**.
* Not verified: on-device NFC reading (no phone or NFC tag in this environment),
  and no end-to-end sync run against a live backend/database. The NFC path is
  fixed against the documented `nfc_manager` 4.4 API, but it needs a real tag to
  confirm.

## After you install the build

1. Open the app once with the backend reachable and let the first sync finish
   (it now runs a full pull because the cursor was reset by the DB migration).
2. Tap the NFC icon → hold a tag to the back of the phone. It should either open
   the linked trap or offer **Register Now** with the UID already filled in.
3. Register that trap, then check the Settings → Sync line: it should go to
   "All data is up to date" and stay there.

---

# Round 2 — validation, flows, reports and responsiveness audit

Review pass across every screen and the backend. Every change below was
compiled/analyzed (`flutter analyze` on Flutter 3.50.1, `mvn compile` on
JDK 17) and the new unit tests pass (`flutter test`).

## 1. Trap creation from a site now pre-fills customer + site

**Problem.** Opening Register Trap from *Customer → Sites → Traps → +* passed
only `siteId`. Step 1 required a customer AND a site, but only the site was
pre-set — and picking the customer cleared the site again. The user had to
re-enter details they had already navigated through.

**Fix** (`register_trap_screen.dart`):
- `_loadSitePrefill()` resolves the site, then pre-selects **both** customer
  and site.
- Both dropdowns stay editable — a short hint tells the user the values were
  pre-filled and can be changed.
- If the site was deleted in the meantime, the selection is cleared so
  validation asks for a new one instead of saving against a dead site.
- Direct *Traps → +* (no site) is unchanged: empty dropdowns, the same menu
  and order as before.

**Also added:** duplicate `Trap ID` guard inside the same site (was silently
allowed, producing two rows with the same identifier in reports).

## 2. Audit ↔ inspection linkage (audits were always empty)

**Problem.** `Inspection.auditId` was never set, so `forAudit()` always
returned nothing: an audit's "Inspections" list stayed empty however many
traps were inspected. Audit reports could not be grouped by audit.

**Fix** (`inspection_details_screen.dart`): on load, the trap's site is
checked for an **in-progress audit**; the inspection is attached to it (and
the header shows `Audit: AUDIT-2026-0001`, or "No active audit — saved as an
ad-hoc inspection"). The audit detail list now watches a provider, so it
refreshes when you return to it.

## 3. "8 of 10 traps inspected" — coverage is now explicit

- **Audit detail** (`audit_detail_screen.dart`): new coverage card —
  `8 of 10 traps inspected`, progress bar, and the trap IDs that were missed.
- **Reports** (`report_service.dart`, `generate_report_screen.dart`):
  - Excel/PDF now list every trap in scope; traps without an inspection in
    the date range appear as rows marked **Not Inspected** (they were simply
    missing before, so an 8-row report looked complete).
  - Summary line/cells: *Traps in scope • Inspected • Not inspected • OK •
    Failed • Needs review*.
  - Report sharing asks for confirmation when coverage is incomplete and
    names the missing trap IDs.
  - Scope bug fixed: with a site selected, "traps in scope" used **all**
    traps instead of that site's traps.
  - Dates: start-after-end is rejected instead of producing an empty report.
  - Filename no longer contains a stray backslash (`TrapAudit_X_Y\_range`).

## 4. Broken buttons / flows fixed

| Where | Issue | Fix |
|---|---|---|
| All Sites | Tune/filter icon had `onPressed: () {}` (dead) | Opens a real customer filter sheet, shows an active-filter row with Clear |
| Audit History (+) | `context.go('/audits/new?siteId=…')` without `customerId`, so Save always failed with "Site and customer are required"; `go` also removed the back stack | Uses `push`, and Start Audit resolves the customer from the site |
| Start Audit | Screen never showed what it was auditing | Scope card with site + customer (or a clear warning) |
| Audit status | Mark Complete / Sign Off / Re-open only changed the local DB — the next pull reverted it | Enqueues an `audit` update (snake_case status) and syncs |
| Edit Trap | Application/Priority dropdowns used different values (`steam`, `high`) than Register (`Steam Main`, `High`) → `DropdownButton` "exactly one item" assertion crash when editing such a trap | Same vocabulary as Register, unknown legacy values treated as unset; Trap Type is a dropdown |
| Edit Trap | Duplicate NFC tag not checked before save | Same guard as Register (excluding the trap itself) |
| Edit Trap | `TextEditingController` created inside `build()` for NFC/Trap Type | Proper controllers, updated on scan/unlink |
| Backend | `photo_path` (the uploaded photo URL the app sends) was ignored — inspections reached the server without their photo | `SyncEngine` now maps `photo_path` to `photoUrl` |

## 5. Validation

- **New Customer:** Industry was marked required but never validated (Form
  only covers text fields) — now blocked with a clear message.
- **Register Trap:** numeric fields were already validated on save; also now
  rejects duplicate trap IDs per site.
- **Inspection:** numeric checks for Inlet/Outlet/Surface temperature
  (validators don't run — the screen has no `Form`), and both inlet/outlet
  are required before submitting.
- **Create/Edit Site and Customer:** unchanged (already validated).
- Removed ~10 dead/unused imports, fixed `Future<int>.catchError` handlers
  that returned nothing, replaced unused `ref.refresh(...)` with
  `ref.invalidate(...)`, and de-duplicated an import — `flutter analyze` is
  now clean apart from style infos (`withOpacity`, deprecated `material.dart`
  alias).

## 6. Bottom navigation

Bottom nav is present on Customer Directory, All Sites, Trap Fleet,
Inspection, Generate Report, Settings **and now Audit History / Audit
Detail** (previously hidden there). It stays hidden only on data-entry
screens that are pushed with an explicit back arrow (Register Trap, Edit
Trap, Start Audit, Create/Edit Site, Create/Edit Customer) so a half-filled
form is not abandoned by a tab tap.

## 7. Responsiveness

- All Sites: the three action chips (Traps / Audits / Start Audit) were a
  fixed `Row` and overflowed on ~320 dp phones — now a `Wrap` that reflows.
- Everything else was checked for unbounded `Row`s: paired form fields use
  `Expanded`, report presets use `Flexible` labels, list rows use
  `Expanded`/ellipsis. No further layout changes were needed.

## 8. Missing asset / build blocker

`pubspec.yaml` declares `assets/images/`, but that directory was not in the
uploaded source, so Flutter rejects the asset declaration and the build fails
("unable to find directory entry in pubspec.yaml"). Added
`assets/images/README.txt` so the directory exists, and the login logo now
falls back to an icon (`errorBuilder`) instead of a red "Unable to load
asset" box. **Drop the real `logo1.png` into `assets/images/`.**

## 9. Stale test replaced

`test/widget_test.dart` was the default Flutter counter template referencing
a non-existent `MyApp` — it was the only analyzer *error* and any
`flutter test` run failed. Replaced with `test/form_validators_test.dart`,
which tests the shared validators: `All tests passed!`.

## Not verified here

- No phone/NFC tag, so tapping a physical tag and the on-device camera/photo
  path were not exercised.
- No live backend/database, so end-to-end push/pull, audit linkage in the
  database and generated Excel/PDF files were not opened on a device —
  only compiled and unit-tested.

---

# Round 3 — the two bugs reported on 2026-12-01

## 1. `Text 'null' could not be parsed at index 0` on every trap push

**Symptom.** Registering a trap saved it locally, but the backend logged
`Failed to process change: trap <id> - Text 'null' could not be parsed at index 0`
every few seconds and the trap never reached the server.

**Cause.** Optional dates are sent as JSON `null` when the user leaves them
blank (`"installation_date": null`). Jackson's `p.has("installation_date")` is
**true** for an explicit JSON null, and `asText()` on a NullNode returns the
literal text `"null"`, so `java.time.LocalDate.parse("null")` threw and the
whole change was rejected (the trap stayed queued and retried forever). The
same pattern existed for `inspection_time` and `audit_date`.

**Fix** (`SyncEngine.java`): new `hasText(node, field)` helper — present, not
null, not blank, and not the literal `"null"` — used for `installation_date`,
`inspection_time` and `audit_date`. A blank date now means "no date" instead of
failing the push.

## 2. Customer card shows `0 Traps` even with a trap registered

**Cause.** `customerStatsProvider` is a cached `FutureProvider` that feeds the
Sites / Traps / Inspections numbers on the customer card. Creating a site
invalidated it, but creating, editing or deleting a trap never did — so the card
kept the values from when it was first built (Sites = 1, Traps = 0) until the app
was restarted.

**Fix.** `customerStatsProvider` is now invalidated wherever trap data changes,
and on the refresh paths that can pull traps in from the server:
`register_trap_screen.dart`, `edit_trap_screen.dart`, `trap_fleet_screen.dart`
(delete — also `siteStatsProvider` for the site card) and
`customer_directory_screen.dart` (quick sync + pull-to-refresh).
`settings_screen.dart` (Force Full Re-Sync) refreshes both stats providers.

## Verification

* `flutter analyze` (Flutter 3.50.1, after `flutter pub get`): **0 errors,
  0 warnings** — 48 style infos only (`withOpacity`, deprecated
  `material.dart` alias).
* `flutter test`: **All tests passed!**
* `mvn -DskipTests compile` (JDK 17, Maven 3.9.9): **BUILD SUCCESS**.
* Not verified: a live push against your backend. That the retried trap now
  succeeds follows from the parse fix, but it was not observed against a
  running server here.

---

# Round 4 — Android's own NFC tag screen opening while scanning

**Symptom.** While linking/saving a tag, Android's system tag screen ("New tag
collected" / the built-in NFC tag app) opened over the trap form.

**Cause.** `NfcService.readTag()` closed our reader session the instant it got
the UID. The tag is still resting on the phone at that moment, and Android
hands any tag to its own tag app as soon as no app owns the field — so the
system screen appeared right after our read, while the user was still on the
trap page. The manifest intent filters were already removed, so this was not a
deep-link problem; it was our session being stopped too early.

**Fix (app side only, small).**
`lib/services/nfc_service.dart`
* One reader session (`startSession` → Android `enableReaderMode`) is now kept
  open on Android and is never stopped when a tag is discovered. While reader
  mode owns the field the OS does not dispatch the tag to its own app.
* `readTag()` just waits for the next tag from that shared session
  (`_pendingRead`); a tap with no scan in progress is ignored.
* `ensureListening()` starts the session if needed, `refreshSession()`
  reopens it after the app returns to the foreground, `stopSession()` closes
  it when the app goes to the background.
* iOS keeps one session per read (it has no system tag app and shows its own
  scanning sheet), so behaviour there is unchanged.

`lib/main.dart`
* `AppLifecycleListener`: `onPause` → `stopSession()`,
  `onResume` → `refreshSession()`, so the session is alive exactly while the
  app is in the foreground.

## Verification

* `flutter analyze` (Flutter 3.50.1, `--no-pub`): **0 errors, 0 warnings**
  (48 style infos, unchanged).
* `flutter test`: **All tests passed!** (6 tests)
* Not verified here: a physical tag on a phone, so the system tag screen
  disappearing was not observed on-device.

---

# Round 5 — 212206

## 1. Sites pre-filled from a customer
* `create_site_screen.dart` accepts an optional `customerId`; when it is
  present the Customer dropdown is pre-selected (still editable) and an info
  line explains where it came from.
* `all_sites_screen.dart` passes the active customer filter to the new-site
  form (`?customerId=…`). With no filter the form still opens empty — the
  second flow is unchanged.
* `app_router.dart` forwards `customerId` to `CreateSiteScreen`.

## 2. NFC linking on step 1 of Register Trap
* The "NFC Tag Linking" card moved from step 4 to step 1, directly above the
  **Trap ID** field.
* New **Additional Tag ID** field right below it. The value can be typed by
  hand and is also read from the tag: `nfc_service.dart` now decodes the tag's
  NDEF text record (`NdefAndroid.cachedNdefMessage`, UTF-8 and UTF-16) and the
  scan fills the field. Switching off NFC/NDEF text leaves the typed value.
* New `tag_extra_id` column end-to-end: `Trap.tagExtraId`, sqflite schema v4
  (additive migration), trap repository, sync payload, backend
  `Trap.tagExtraId`, `SyncEngine.updateTrapFromPayload` and migration
  `V7__add_trap_tag_extra_id.sql`.

## 3. Reports
* `report_service.dart`
  * Audit-aware columns: **Audit No., Audit Status, Audit Date** in both
    Excel and PDF. Inspections with no audit read "No audit".
  * Audit reports (`audit:` supplied) contain only that audit's inspections,
    no "Not Inspected" padding rows and no date range in the title.
  * Coverage summary is consistent between the sheet and the PDF; title merge
    range follows the real column count.
  * Inspections whose trap is outside the selected scope are dropped, so no
    row can appear with a blank Trap ID.
  * New `open(file)` (open_filex) plus the existing `share(file)`.
* `generate_report_screen.dart`
  * Customer → Site → **Audit (completed only)**. In-progress audits are never
    listed; only `completed` / `signed_off` audits can be reported.
  * Selecting an audit hides the whole Date Range section and states that the
    audit defines the window.
  * Format choice (PDF / Excel) and two actions: **Download & Open** and
    **Download & Share**.
  * Start date is normalised to 00:00 so the first day of a preset is not
    silently cut off.

## 4. In-app back buttons
* `AppScaffold` now uses `context.canPop() ? context.pop() :
  context.go('/customers')`. `Navigator.maybePop` was a no-op under go_router,
  which is why every AppBar back button did nothing.

## 5. "Simulate Reading (POC)"
* Button stays on the screen but is permanently disabled (`disabled: true`,
  `onPressed: null`); the simulate method was removed.

## 6. Breadcrumbs
* New `app_breadcrumbs.dart` widget (`AppCrumb` + horizontally scrollable
  trail) rendered under the app bar from `AppScaffold.breadcrumbs`.
* Wired with real navigation on: All Sites, Trap Fleet, Register Trap, Edit
  Trap, Inspection Details, Audit History, Audit Detail, Start Audit,
  Generate Report, Settings, New/Edit Customer, Create/Edit Site.

## DB scripts for the VM
* `db/vm_install_trap_audit.sql` — consolidated fresh-install schema
  (V1..V7 merged, `trap_audit` database, all tables/indexes, admin seed,
  `tag_extra_id`, no UNIQUE on soft-deleted trap IDs). Also shipped inside the
  zip.

## Verification
* `flutter analyze --no-pub` (Flutter 3.50.1): **0 errors, 0 warnings**
  (50 style infos).
* `flutter test`: **All tests passed!** (6 tests).
* Not verified here: no phone/NFC tag, no VM database and no backend build
  (JDK/Maven not installed in this session), so the on-device scan, the
  generated Excel/PDF and the SQL script were not executed.

---

# Round 6 — "Additional Tag ID" is now the Trap Name

The field added in Round 5 now carries the **trap's name** instead of an extra
ID: same text that is typed or read from the tag, new label, and it is stored
as `trap_name` on both sides. One archive at the repository root contains
**every file changed since the start of Round 5 plus this round**:
`2122026 final changes.zip`.

## App
* `register_trap_screen.dart` — the box right below **Trap ID** is now
  **Trap Name** (`_trapNameCtrl`). It is still filled from the NFC tag's NDEF
  text record on scan, a typed value is kept when the tag has no text, and it
  is sent to the server as `trap_name`.
* `edit_trap_screen.dart` — **Trap Name** field added under the NFC/location
  block so a name can be corrected later; saved locally and pushed as
  `trap_name`.
* `entities.dart` — `Trap.tagExtraId` → `Trap.trapName`.
* `app_database.dart` — sqflite `schemaVersion` **4 → 5**: `traps.trap_name`,
  with an upgrade that copies any existing `tag_extra_id` value across.
* `trap_repository.dart` — reads/writes `trap_name`.
* `sync_api_repository.dart` / `sync_repository.dart` — pull maps
  `trapName`/`trap_name` (and legacy `tag_extra_id`) into `trap_name`; push
  sends `trap_name`.

## Backend
* `Trap.java` — `tagExtraId` / `tag_extra_id` → `trapName` / `trap_name`
  (`VARCHAR(255)`).
* `SyncEngine.java` — `updateTrapFromPayload` reads `trap_name` and still
  accepts `tag_extra_id`, so traps queued before this change keep their value.
* New migration `V8__rename_trap_tag_extra_id_to_trap_name.sql` —
  `ALTER TABLE traps CHANGE COLUMN tag_extra_id trap_name VARCHAR(255) NULL`
  (keeps existing data; V7 stays untouched so Flyway checksums remain valid).

## DB
* `db/vm_install_trap_audit.sql` — fresh installs now create
  `traps.trap_name VARCHAR(255)` with `idx_traps_trap_name` instead of
  `tag_extra_id`. Databases already installed from Round 5 only need:
  `ALTER TABLE traps CHANGE COLUMN tag_extra_id trap_name VARCHAR(255) NULL;`

## Verification
* `flutter analyze --no-pub` (Flutter 3.50.1): **0 errors, 0 warnings**
  (50 style infos).
* `flutter test`: **All tests passed!** (6 tests).
* Not verified here: no phone/NFC tag (scan-to-prefill not observed), no VM
  database (SQL / V8 migration not executed), no JDK/Maven (backend not
  compiled).

---

# Round 7 — `totallast changes.zip`

Cumulative archive: every file from `2122026 final changes.zip` (which already
contains the Round-5 and Round-6 files) plus this round's changes.

## The 403 sync failure (`totallast changes.zip`)

The logs showed push and pull both rejected with **403** while the app was
still "logged in". Cause: the Spring backend has no authentication entry
point, so an unauthenticated request on a protected route answers **403**, not
401. The app's Dio interceptor only refreshed on **401**, so once the 4-hour
access token expired every sync failed permanently — no pull, therefore no
traps and no audits on the device, which is why the trap list and the audit
screens looked empty.

### Backend
* `config/SecurityConfig.java` — explicit `authenticationEntryPoint` returning
  **401** `{"error":{"code":"UNAUTHORIZED",...}}` and `accessDeniedHandler`
  returning 403, using the same envelope as `GlobalExceptionHandler`. Clients
  can now tell "expired session" apart from "no permission".

### App
* `data/api/api_client.dart` — `AuthInterceptor`
  * refreshes on **403 as well as 401** and retries the request once
    (`extra['authRetried']` guards against loops);
  * refuses a token that is within 60 s of its stored expiry, so an expired
    token is never sent;
  * single-flight refresh (`_refreshing`), because the backend rotates the
    refresh token — parallel refreshes used to invalidate each other;
  * clears the stored session and calls `AuthInterceptor.onSessionExpired`
    when the refresh token is no longer accepted.
* `main.dart` — registers `onSessionExpired`: shows "Your session expired.
  Please sign in again." and routes back to `/login` instead of leaving the app
  on a dead session.
* `data/repositories/auth_api_repository.dart` — a successful login resets the
  session-expired flag so a later expiry is reported again.
* `data/repositories/sync_api_repository.dart`
  * a 401/403 push no longer counts as a failed attempt (after 10 attempts the
    entry was parked as `dead` and never pushed again, even after logging in);
  * remaining batches stop after an auth failure;
  * `dead` entries whose error was 401/403 are revived to `pending`;
  * the pull forces a full pull (`sinceEpoch=0`) when the local `traps` table is
    empty, so a cursor that ran ahead of the data can no longer leave the trap
    and audit screens permanently blank.

## Trap Name from the tag's "Text" record

Already in the schema and the app, now visible everywhere it matters:
* `trap_fleet_screen.dart` — the trap row shows **Trap Name** under the Trap ID;
  search also matches `trap_name`.
* `inspection_details_screen.dart` — the trap header shows **Trap Name** while
  inspecting.
* Registration still fills `trap_name` from the tag's NDEF **Text** record on
  scan, next to the `nfc_tag_id` UID, and pushes both (`trap_name`,
  `nfc_tag_id`). `edit_trap_screen.dart` can correct it later.

## DB — one schema

Use `db/vm_install_trap_audit.sql` only. It is the single consolidated schema
(V1..V8) and already creates:

```sql
trap_name VARCHAR(255) COMMENT 'Trap name: typed, or read from the NFC tag text',
INDEX idx_traps_trap_name (trap_name),
```

No separate `ALTER` is needed for a fresh install. `V8` stays in the Flyway
folder for a database that is already at V7.

## Verification
* `flutter analyze --no-pub` (Flutter 3.50.1): **0 errors, 0 warnings**
  (50 style infos, unchanged).
* `flutter test`: **All tests passed!** (6 tests).
* `totallast changes.zip`: 33 files, `unzip -t` clean.
* Not verified here: no phone/NFC tag (403 recovery and trap-name prefill not
  observed on a device), no VM database (schema not executed), no JDK/Maven
  (backend not compiled).

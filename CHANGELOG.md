# Changelog
FlyASAP — Airport Security Advance Planning

---

## 2026-12-17

### App — DFW C10 No-Recent-Data Banner
- Symptom: validation flagged DFW C10 ("present 5/7 prior days; absent yesterday"). Read-only queries: last C10 row 2026-11-05 17:07:03 UTC, PreCheck only (C10 never had general/priority data); all 15 other DFW checkpoints current. The live LocusLabs `dynamic-poi` feed (203 POIs, 27 security) has no C10 POI in any category.
- Not a scraper bug (checkpoint discovery is dynamic) and not a relabel (no replacement POI). dfwairport.com's own map still lists C10, but its tooltip shows a stale last-update; DFW's undated construction page still lists C10 as "TSA PreCheck only". The lane may physically be open; its data feed is gone. Cause unconfirmed.
- C11 PreCheck is unrelated: C11 has never had PreCheck data (DFW lists C11 as General + Priority only).
- Fix: `checkpoint_coverage_notes` lookup (keyed "AIRPORT|CHECKPOINT") added to `app.R`, and the `airport_coverage_note` renderUI extended to show it alongside any airport-level note. Entry: `"DFW|C10"` ("stopped being published on 11/05/2026, historical data shown").
- Deliberately NOT `is_active = FALSE`: that flag NAs out all history in the summary build and shows "not currently in use", which would hide C10's history. C10 stays `is_active = TRUE`. No DB writes.
- History persists: the summary build keeps 365 days measured from the table's latest date.
- To remove: delete the `"DFW|C10"` entry when the feed resumes (see todo_list.txt).

## 2026-12-03

### Pi — SD Card Growth / Chromium Temp Leak: How to Handle Going Forward
- Symptom class: Pi root SD card (`/`) creeps toward full; scrape cycles slow, time out, or hard-fail, and the watchdog emails about gaps. A near-full SD card (and a stalled journald) is the first thing to rule out for any multi-airport gap.
- Check order when `/` grows: (1) `df -h /` vs. `du` total — a large mismatch means root-only or deleted-but-open files, which a non-root `du` cannot see; (2) `sudo du -xh --max-depth=2 /`; (3) `sudo lsof +L1`; (4) journal size; (5) disabled snap revisions.
- Snap-confined chromium keeps its own root-owned private `/tmp` (`/tmp/snap-private-tmp/snap.chromium/tmp`). It is invisible to a normal-user `du`/`ls` and is outside what `zz_delete_temp_files.R` sweeps, so it can fill the disk silently. Check it with sudo whenever the SD card grows.
- Root cause was Chrome's component updater re-downloading on every fresh-profile launch and being killed before it could clean up. Fix: `--disable-component-update` and `--disable-background-networking` passed via `chromote::set_chrome_args()` at every chromote launch site (the arg store is per R process, so any callr subprocess needs its own call). Verified by trend: no large downloads in the temp dir after the change. Any new chromote launch site must set the same flags.
- Residual small per-launch dirs still accumulate slowly in that root-owned temp dir; a periodic root-level `find ... -mmin +30` sweep is the safety net if it ever matters. Always keep an age filter so a running Chrome is not touched.
- Verify a flag/launch change in the real scraper, not just a scratch test: scratch tests run while the Pi is loaded can fail for load reasons (page-load/navigate timeouts) and look like a flag problem. Run a no-flags control and repeat the failing configuration before concluding.
- Keep the journal capped (drop-in under `/etc/systemd/journald.conf.d/` with `SystemMaxUse` and `SystemKeepFree`); an uncapped journal plus a stall corrupted it once.
- `/etc/fstab` SSD entry should carry `nofail` (with a device timeout) so a missing SSD cannot hang a headless Pi in emergency mode; run `findmnt --verify` and `daemon-reload` after editing.
- Before an OS update/reboot of the Pi: free disk first; hold the R stack (`r-base*` and all `r-cran-*`) so an OS upgrade does not change R packages (stale-package ABI mismatches have broken this Pi before) and upgrade R as its own deliberate step; refresh the apt index first (r2u replaces package files, so a stale index gives 404s — never use `--fix-missing`); reboot just after a scrape cycle; afterward confirm `/mnt/ssd` is `/dev/sda1`, timers are scheduled, and the next cycle succeeds.
- Backup pull on the desktop: it has no retry and a boot-time run can fail if the network is not up yet (a missed boot just catches up on the next pull). Its watermark pull also skips rows that arrive late with older timestamps, so periodically compare per-airport counts against the Pi.

## 2026-10-28

### Summary Build + App — Out-of-Sequence Chart Bars Fix
- Symptom: chart bars out of time order (ATL / Domestic Main / Mon: 9:00 AM was the 2nd bar, 8:00 AM last).
- Root cause: the 2026-10-11 SQL rewrite of `xx_build_summary_DB.R` (7327b1c) lost the implicit row order of the old `group_by/summarize`; the SQL `GROUP BY` returns arbitrary order, and `app.R` builds the x-axis factor from parquet row order. Confirmed on Pi and EC2 parquet: 791 of 795 (airport/checkpoint/weekday) groups unsorted.
- Fix (297b5d6): `ORDER BY airport, checkpoint, weekday, bucket_time` added to the build's final SELECT; `arrange(bucket_time)` added to `filtered_data()` in `app.R` as a backstop.
- Deployed: Pi pulled and build re-run (75,876 rows, 2m51s, S3 push OK, parquet verified 0 of 795 groups unsorted). EC2 pulled (9 commits, only `app.R` +1 line relevant to the app) and shiny-server restarted; user confirmed charts correct. EC2 picks up the sorted parquet at the 3:30 AM pull.
- EC2 `.git/objects` had 106 root-owned files from a past `sudo git`, causing `git fetch` to fail with "failed to write object"; fixed with `sudo chown -R ubuntu:ubuntu .git`.
- Process lapse: the rewrite changed output structure beyond the requested scope (speed + tz fix), violating Surgical Changes. Parity testing compared values per cell, not row order. Future rewrites of the parquet-producing step must diff structure (row order, dtypes) against the prior parquet.

## 2026-10-18

### Tooling — Claude Code Subagents Added (`.claude/agents/`)
- Added 5 scoped subagents, drafted from `00_Readme/tsa-app-subagent-plan_1.md`:
  `data-explorer` (haiku, read-only — codebase/log inspection), `data-pipeline`
  (sonnet — scraper code under `02_Scripts/`, excludes `archive/`), `shiny-builder`
  (sonnet — `03_App/tsa_wait_time_app/`), `deploy-ops` (sonnet — systemd units +
  SSH ops on Pi/EC2, states the sudo asymmetry between hosts explicitly), and
  `feature-planner` (opus, read/write-plan-only — scopes multi-file feature work
  before handoff to the other agents).
- Verified live via Claude Code against the Pi and EC2 before scoping `deploy-ops`:
  EC2 (`ubuntu@3.21.184.42`) has working SSH + passwordless sudo; the Pi has SSH but
  no sudo (deliberate, unchanged by this task).
- Each long-running agent's prompt includes a checkpoint/handoff convention: no tool
  exposes live rate-limit/usage-window state to an agent, so instead of threshold
  detection, agents time-box to ~4.5hrs elapsed and write a `00_Readme/handoff_<task>.md`
  file if work is incomplete, rather than assuming context carries into a new session.
- `.claude/agents/` added to `.gitignore`, matching the existing local-only pattern for
  `CLAUDE.md`/`DEVELOPMENT.md`/`STYLEGUIDE.md` — these files won't appear on a fresh
  `git pull`; copy manually to any machine doing Claude Code work (desktop + MSI
  laptop today).

## 2026-10-15

### Scraper — Chromote Batch: Hang Guard, Failure Snapshots, Table-Ready Poll
- 2026-10-12: Pi scraper hung 2.5hrs in the EWR retry pass (unbounded `read_html_live()`;
  systemd never started the next cycle). Killed the PID. `chromote_batch_wait_times.R`
  `scrape_one()` non-ATL path now wrapped in `setTimeLimit(elapsed = 45, transient = TRUE)`
  (c049917).
- Added failure snapshots (602ac90): `save_page_snapshot()` writes the page HTML to
  `01_Data/failed_pages/{AIRPORT}_{ts}_a{n}.html` on parse failure (pruned to newest 25 per
  airport) and overwrites `{AIRPORT}_LAST_GOOD.html` after each success. ATL snapshots from
  inside its `callr` job. Failed non-ATL parses now also close their tab.
- Root cause of the chronic ~5% EWR/JFK/LGA `is.character(x)` first-attempt failure, from 75
  snapshots: the Port Authority table renders rows before cell data (24/75 snapshots show
  all-NA cells; the rest filled in before serialization). Fix (a0d155c): poll up to 5s
  (0.5s steps) for a cell containing "min"/"No Wait" before parsing; `html_elements()` wrapped
  in `tryCatch` because nodes can be swapped mid-read ("No node with given id found").
  `as.character()` coercion rejected (would write all-NA rows).
- Pi scratch test: 9/9 populated, waits 0.4-1.5s, 6/9 not ready immediately. After deploy:
  53/53 cycles 4/4, 0 EWR/JFK/LGA failures in ~4.5hrs.
- Snapshot code to be removed once the fix is confirmed (see `todo_list.txt`).

---

## 2026-10-11

### Infra — Nightly Summary Build Rewritten in DuckDB SQL; Per-Airport Local Time Fix
- `xx_build_summary_DB.R` (lines formerly 151-209): extract, 365-day filter, local-time
  conversion, 15-min bucketing, hours gate and aggregation now run in DuckDB SQL instead
  of collecting 7.6M rows into R. Pi build time ~85 min -> ~2.5 min (the per-row
  `pmap_lgl(is_open_lane)` loop was ~61 min). Hours gate is evaluated once per distinct
  (airport, checkpoint, weekday, time-of-day) and joined back. Needs
  `INSTALL icu; LOAD icu;` (added). `max(date)` fetched separately because Quack rejects
  multiple scans in one statement. S3 push and output schema unchanged.
- Fixed latent bug: `group_by(timezone) |> with_tz() |> ungroup()` left one tzone
  (America/Chicago) on the whole column, so every airport was bucketed and hours-gated on
  Chicago's clock. Now `timezone(<row tz>, ...)` per row. Charts shift: Eastern +1h,
  Mountain -1h, Pacific/Phoenix -2h, Central (DFW/IAH/MSP) unchanged.
- Verified: 0 mismatches over 534,163 cells vs independent per-airport R ground truth
  (desktop, frozen input); candidate vs prototype 0 differences on frozen Pi input.
  DST-gap case (MCO 2026-03-08 01:55) handled by ceiling on the UTC instant.
- `chromote_batch_wait_times.R`: ATL `callr::r` timeout 45 -> 75s (successes take 38-44s;
  45s cap was timing out during the old long build window).
- Rollback copies: `/home/jmurtha80/swap_backup_20261011/` on the Pi.

---

## 2026-10-08

### Infra — Pi/Desktop Health Check: Scheduled Tasks, DuckDB, Disk, Backup Sync
- Full diagnostic pass across the Pi (production host) and desktop (backup-only):
  all 5 Pi systemd timers confirmed enabled and firing on schedule, live DuckDB
  queried over Quack (7.5M+ rows, all 21 active airports current to the last
  scrape cycle; LAX stale since 2026-08-06 is the known flylax.com outage, no
  action needed), root SD card at a stable 76-80% (well clear of the Sept 100%
  incident), and the desktop's `tsa_app_backup_pull_from_pi` boot-triggered task
  confirmed running/catching up correctly by design (desktop isn't kept on 24/7).
- Compared the frozen pre-cutover desktop DB file (`tsa_app.duckdb`, last written
  2026-08-20 14:00:43, 65MB) against the current backup file (60MB) after noticing
  the size gap despite the backup having equal-or-more rows at the same cutoff.
  Row-level anti-join confirmed no real data loss — ~164K apparent mismatches were
  all same-event rows with few-second timestamp jitter from the Aug 13-20 parallel
  desktop+Pi scraper comparison window, not missing data. The 5MB+ size difference
  is DuckDB file fragmentation: the frozen file absorbed years of in-place
  UPDATE/DELETE/ALTER TABLE operations (every historical dedup/relabel/correction
  in this project ran directly against it), while the backup file only ever
  receives append-only INSERTs and has near-zero dead space. No fix applied
  (not worth compacting a 65MB file with no symptom), but documented the
  copy-out/copy-in compaction method here in case it's needed later: ATTACH both
  the old file (read-only) and a new empty file, `CREATE TABLE new AS SELECT *
  FROM old.table` per table, then swap the new file into place. Requires a direct
  (non-Quack) connection, so the relevant `tsa_app_quack_server` must be stopped
  first — same rule as every other live-write op in this project.
- Housekeeping landed same session: removed 7 disabled snap package revisions
  from the Pi (~1.2GB reclaimed, sudo run interactively by the user), fixed the
  `tsa_app_delete_temp_files.timer`'s `Description=` text (stale "daily at 03:14"
  → actual "4x/day at 03,09,15,21:14") since the cadence bump from 2026-09-27 had
  already been applied but the comment never updated, and fixed
  `xx_watchdog_check.R`'s alert-email text and header comment which still
  referenced pre-cutover Windows Task Scheduler/Event 104-101 — now points at
  `journalctl -u tsa_app_scraper.service` / `systemctl status
  tsa_app_quack_server` on the Pi instead. Corresponding `todo_list.txt` lines
  removed. Pi's repo pulled to pick up the watchdog fix (takes effect on its
  next 30-min run, no service restart needed since it's timer-triggered, not
  resident).

## 2026-09-27

### Infra — Pi Watchdog Alert Traced to Chromium Temp-Profile Disk Leak Recurrence
- 6:30 PM ET `tsa_app_watchdog` email flagged the scraper stalled >20 min.
  Diagnosed via SSH on the Pi (`journalctl -u tsa_app_scraper.service`):
  root SD card (`/dev/mmcblk0p2`) hit 100% full, causing 3 consecutive
  scraper cycles (18:15/18:20/18:25) to hard-fail (`renv.lock` write errors,
  `Fatal error: cannot create 'R_TempDir'`) — that gap tripped the watchdog.
  Note: the watchdog email's "check Task Scheduler / Event 104-101" text is
  stale boilerplate from before the 2026-08-20 Pi cutover and should be
  updated to point at `journalctl`/systemd instead.
- Root cause: recurrence of the `scoped_dir*` chromium temp-profile leak
  first fixed 2026-08-24 (see CHANGELOG 2026-08-24). The nightly
  `tsa_app_delete_temp_files` timer (03:14 only) was catching it, but the
  leak volume (497→679 orphaned dirs/day over the last 5 days) was
  outpacing one cleanup pass/day, filling the disk before the next run.
  Confirmed via chromote's own source (`R/chrome.R` on GitHub) that this is
  expected upstream behavior, not a scraper bug: Chrome's temp/profile dirs
  are created via `tempfile()` with no cleanup logic anywhere in
  `Chrome$close()` or any finalizer — cleanup is left entirely to the OS,
  and neither Windows `%TEMP%` (why this also happened on the desktop
  pre-migration) nor the Pi's snap-confined
  `~/snap/chromium/common/chromium-headless/scoped_dir*` path get automatic
  OS cleanup.
- Immediate fix: manually deleted 427 orphaned `scoped_dir*` folders
  (7.3GB) after confirming no live chromium process held them; freed root
  from 100% to 74% used. Re-ran `zz_delete_temp_files.R` to catch the
  remainder (209 more items).
- Standing fix: `tsa_app_delete_temp_files.timer`'s `OnCalendar` changed
  from once-daily (`03:14:00`) to 4x/day (`03,09,15,21:14:00`) — requires
  the user to apply via sudo on the Pi (no passwordless sudo configured).
  Considered but rejected pinning a static `--user-data-dir` for chromote
  (per the reference note in `02_Scripts/xx_chromote_perm_cache_directory.R`)
  since reusing one profile across cycles risks a `SingletonLock`/"user
  data directory already in use" failure if a prior cycle's Chrome process
  didn't fully exit — trades a disk problem for an intermittent scrape
  failure. Revisit only if 4x/day cleanup proves insufficient.

## 2026-09-08

### Infra — EC2 Parquet Pull Timer Moved to 3:30 AM ET (Fixed Pull-Before-Push Race)
- User reported DFW A12 still showing "not currently in use" on the live
  site the morning after the 2026-09-07 relabel fix. Diagnosed as a timing
  race, not a deploy miss: EC2's `tsa-parquet-pull.timer` fired at 3:00 AM
  ET / 07:00 UTC, but the Windows nightly build didn't finish pushing
  `tsa_app_summ.parquet` to `s3://flyasap-app-data/` until 07:20 UTC that
  same morning — EC2 pulled 20 minutes too early and served the prior
  day's stale parquet all day.
- Manually re-ran `tsa-parquet-pull.service` on EC2 to grab the
  already-fresh S3 object; confirmed A12 live afterward.
- Moved `tsa-parquet-pull.timer`'s `OnCalendar` from `03:00:00` to
  `03:30:00 America/New_York` to give the Windows build a 30-minute
  cushion before EC2 pulls.

## 2026-09-07

### Scraper — DFW A12 Checkpoint Relabel Fix (LocusLabs Feed, Not a Real Closure)
- User reported dfwairport.com's own site showing live wait times for
  checkpoint A12, contradicting the 2026-09-02 `is_active = FALSE` call
  (previously attributed to Terminal A construction, see that date's entry).
  Investigation found LocusLabs' `dynamic-poi` feed silently renamed this
  POI's `name` field from "A12 Checkpoint" to "A7 Checkpoint" at
  2026-09-01 03:32 (7 minutes after A12's last row), while dfwairport.com's
  own map widget kept displaying "A12" for the same physical lane — a
  same-POI relabel, not a closure, matching the SFO Checkpoint B rename
  precedent from 2026-08-28.
- Merged 1,886 mislabeled `A7` rows in `tsa_wait_times` back to `A12`
  (direct connection on the Pi, Quack server stopped/restarted around the
  write, verified from an independent connection afterward). Reactivated
  DFW A12 in `airport_checkpoint_hours` (`is_active = TRUE`,
  `entry_timestamp = CURRENT_TIMESTAMP`).
- Fixed `DFW_wait_times.R` to remap `checkpoint == "A7"` back to `"A12"`
  at scrape time, so it keeps landing under the site-matching label until
  LocusLabs reverts the name upstream. Deployed to the Pi (git pull)
  between scrape cycles; confirmed the next live cycle wrote a fresh
  `A12` row correctly.
- Also found and fixed unrelated config drift on the Pi during this
  session: `tsa_app_quack_server.service` was not enabled for boot
  persistence (relying on staying up since a manual start on 2026-08-17)
  — now `enabled`, and a stale unit-file-changed warning was cleared with
  `daemon-reload`.

### App — SFO Coverage-Note Banner Removed (Feed Restored)
- flysfo.com resumed publishing live checkpoint wait times. Confirmed against
  `tsa_wait_times` (via `tsa_app_backup.duckdb`): the outage was a single
  ~45-hour gap in SFO rows from 2026-08-30 10:21 to 2026-09-01 07:19
  (America/Los_Angeles), matching `SFO_wait_times.R`'s `stop()` guard tripping
  every cycle while the site showed no data. Scraper has written continuous
  data at the normal ~83% non-null rate since 2026-09-01 07:19 with no further
  outages (small transient gaps of <2hrs on 9/1, 9/2, 9/4 are ordinary scrape
  hiccups, not feed drops).
- Removed the `SFO` entry from `airport_coverage_notes` in `app.R` (added
  2026-08-31, see that date's entry above); LAX's partial-coverage banner is
  unaffected. Removed the corresponding outage item from `todo_list.txt`.

## 2026-09-02

### Data — DFW Checkpoint A12 Marked Inactive (Terminal A Construction)
- Nightly `xx_validate_scrape.R` Check 3 flagged DFW checkpoint A12 as absent
  on 2026-09-01 after 7/7 prior days present. DB history confirmed a clean
  drop-off (no error/degraded state) starting 2026-09-01, still absent as of
  2026-09-02; live LocusLabs `dynamic-poi` feed confirms A12 is no longer in
  the venue's `security.checkpoint` POI list (28 checkpoints returned, A12
  not among them — only A7/A21/A35 remain in the "A" pier).
- No official DFW/TSA notice names A12 directly, but DFW's own construction
  page reports concessions near Gate A13 (A12's immediate neighbor) closed
  for the ongoing Terminal A expansion (140,000 sq ft, 10 new gates, opening
  later in 2026) — most likely explanation is construction-driven checkpoint
  consolidation, not an airline pullout (unlike the LGA Terminal A/Spirit
  case). Treated as reversible, not a permanent removal.
- Inserted one new `airport_checkpoint_hours` row for DFW A12 with
  `is_active = FALSE` (append-only convention, hours columns carried forward
  as NULL/unchanged), following the LGA Terminal A pattern.
- **Bug fix**: `xx_build_summary_DB.R`'s `hours_lookup` used
  `filter(entry_timestamp == max(entry_timestamp))` to select each
  checkpoint's latest hours batch. This silently dropped the *entire* group
  whenever a checkpoint with a NULL `entry_timestamp` (i.e., no hours data —
  true for all 15 DFW checkpoints) received a new correction row with a real
  timestamp, since `NA == max(c(NA, real))` evaluates to `NA` for every row
  in the group. Found while verifying the A12 insert would actually take
  effect — confirmed via a live test that the old expression zeroed out the
  group. Fixed to
  `filter(entry_timestamp == max(entry_timestamp, na.rm = TRUE) | all(is.na(entry_timestamp)))`,
  verified against three cases (mixed NA/real, single-NA-only group,
  multi-window same-timestamp batch).

## 2026-09-01

### Deploy — SFO Coverage-Note Banner Live on EC2
- Committed the SFO banner change (`6a1b756`) and pushed to `origin/main`.
- Deployed per the standard manual process (see `DEVELOPMENT.md`): SSH'd into
  the EC2 box, `git pull --ff-only origin main` (fast-forwarded from
  `f2d78de`, 2 commits behind), `sudo systemctl restart shiny-server`.
  Verified live on flyasap.app — SFO shows the new banner, LAX's existing
  banner unaffected.

### Dev Environment — Desktop Shiny App Deps Reinstalled for R 4.6.1
- Local `shiny::runApp()` failed to start (`rlang` DLL `LoadLibrary
  failure`), then failed to render charts ("Graphics API version mismatch"),
  while verifying the SFO banner visually before deploy. Root cause: the
  desktop's R runtime is 4.6.1, but `rlang`/`shiny`/`dplyr`/`ggplot2`'s
  graphics backend (`ragg`/`systemfonts`/`textshaping`) aren't tracked in
  `renv.lock` (app-only deps, not scraper deps), so R fell back to stale
  binaries left over in the personal library from before the R 4.5.1→4.6.1
  upgrade. Reinstalled the affected packages via plain `install.packages()`,
  which correctly targeted the renv project library. No change to the R
  version itself — purely a leftover-binary issue, confirmed app renders
  correctly afterward.

## 2026-08-31

### Data — SFO Live Feed Outage, Coverage-Note Banner Added
- Overnight validation (Check 2, row-count drop) flagged SFO: 246 rows on
  2026-08-30 vs. a 1576-row 7-day average (16%). Runlog showed
  `SFO_wait_times.R` failing every cycle since ~20:47 the prior evening with
  "no valid checkpoint rows parsed from table.flysfo-checkpoints-table."
  Confirmed via a live browser visit (Claude-in-Chrome, then corroborated by
  the user's own device) that `flysfo.com/passengers/flight-info/security-wait-times`
  itself now displays "No checkpoint wait time data is available at this
  time." — the site has stopped publishing the feed; no markup/selector
  change and no alternate XHR/API endpoint backs the block. Scraper's
  existing guard is behaving correctly (errors rather than writing
  empty/malformed rows), so no code fix was needed there.
- Added an `SFO` entry to `airport_coverage_notes` in `app.R` (same pattern
  as LAX's partial-coverage banner) explaining that historical data is
  unaffected and current wait times will resume once flySFO restores its
  feed. Tracked as an ongoing monitor item in `todo_list.txt`.

## 2026-08-28

### Data — SFO Checkpoint B Renamed to "Checkpoint B - Departure Level"
- Overnight scrape-validation email flagged a drop-off: `SFO Checkpoint B`
  present on 7/7 prior days, absent on 2026-08-26. Root cause: flysfo.com
  relabeled the checkpoint on its live page — `SFO_wait_times.R` reads the
  checkpoint name directly from the table's first cell with no hardcoded
  name map, so the rename flowed straight through as a "new" checkpoint,
  `Checkpoint B - Departure Level`, first appearing 2026-08-25 19:02:07,
  one clean cutover minute after the old name's last row (18:55:47) — same
  physical lane, no data actually missing, no overlap between the two eras.
- To keep 12-month aggregation from treating the same lane as two separate
  checkpoints, renamed all history rather than leaving both names in place
  (per [[project-clt-checkpoint-rename-completion]] pattern): stopped
  `tsa_app_quack_server`, direct-connected, ran a same-turn verified SELECT
  (8,875 matched) before the scoped `UPDATE tsa_wait_times SET
  checkpoint='Checkpoint B - Departure Level' WHERE airport='SFO' AND
  checkpoint='Checkpoint B'`, and the equivalent rename on the single
  matching `airport_checkpoint_hours` row so hours-based filtering carries
  over. Restarted the Quack server and verified the merge (9,672 rows,
  matching every other SFO checkpoint) from an independent client
  connection. Manually re-ran `xx_build_summary_DB.R` so the summary
  parquet reflects the merge immediately rather than at the 2am job.

## 2026-08-24

### Fix — Pi SD Card Near-Capacity (95%) from Leaked Chrome Temp Profiles
- Daily checkin found the Pi's SD card (`/dev/mmcblk0p2`, root) at 95-96%
  used (1.2GB free), up from ~70% at initial setup, despite no new package
  installs since the Pi cutover.
- Root cause: `zz_delete_temp_files.R` (run nightly at 03:14 via the
  already-correctly-installed `tsa_app_delete_temp_files` systemd timer)
  only ever matched `/tmp/Rtmp*`, based on a 2026-08-14 investigation that
  predates the arm64 chromote fix. On the Pi, chromote runs through the
  snap-confined chromium binary (no arm64 Chrome-for-Testing builds
  exist), which sandboxes its per-session profile dirs to
  `~/snap/chromium/common/chromium-headless/scoped_dir*` instead of
  `/tmp` — a path the script never targeted. 775 orphaned profile dirs
  (8.3GB) had accumulated there uncleaned since 2026-08-15.
- Fix: `zz_delete_temp_files.R` now scans both `/tmp/Rtmp*` and the snap
  chromium `scoped_dir*` path on Linux (Windows behavior unchanged).
  Manually cleared the existing backlog, then verified the fixed script
  live on the Pi — it correctly caught newly-created `scoped_dir*` folders
  from a subsequent test run.
- Also cleared ~7 disabled prior-revision snap packages (chromium,
  firefox, core22, core24, cups, gnome-42-2204, mesa-2404, snapd) via
  `sudo snap remove <name> --revision=<rev>`, freeing an additional
  ~1.2GB from `/var/lib/snapd/snaps`. This is expected periodic snap
  auto-refresh residue (retains 2 revisions per package, snapd's
  minimum), not a new leak — will recur gradually and isn't scripted.
- Net result: SD card usage 95-96% → 67% (9.4GB free), steady-state.
- Confirmed the DB (`tsa_app.duckdb`) and repo were already correctly
  located on the M.2 SSD (`/mnt/ssd`, 111GB free) — the bloat was
  entirely leaked temp data, not project data in the wrong place, so no
  file relocation was needed.

## 2026-08-23

### Fix — ATL Scraper Restored After atl.com Cloudflare-Protected Redesign
- 2026-08-22: atl.com relaunched its wait-times page behind a Cloudflare
  managed challenge, taking ATL fully offline (0 rows) for ~18 hours
  starting ~06:51 that morning — undetected until manually caught, since
  the watchdog only checks scraper freshness, not per-airport success.
- Root cause: a plain httr2/curl request cannot pass Cloudflare's managed
  challenge under any header set (confirmed 403 even with a full realistic
  Chrome header set) — only a real browser engine executing JS can compute
  the required proof-of-work token. chromote's raw default User-Agent
  contains the literal string "HeadlessChrome", which Cloudflare flags and
  blocks outright. rvest's `read_html_live()` already overrides this to a
  clean, non-Headless UA internally, so no manual UA/launch-arg spoofing
  was needed once confirmed (several attempts, e.g.
  `chromote::set_chrome_args()` with a custom `--user-agent`, never
  actually reached the spawned browser process — confirmed via `ps aux`).
- New page structure: Elementor-based `.atl-wt-card` blocks keyed by a
  stable `data-checkpoint` id (`main`, `north`, `lower_north`, `south`,
  `intl_main`), mapped directly onto the existing `tsa_wait_times`
  checkpoint names — same 5 checkpoints, no history reconciliation needed.
  Cards render via delayed client-side AJAX, so `parse_atl()` now polls
  for `.atl-wt-card` up to 20s instead of relying on the load event. No
  PreCheck-only lane exists on the new page (the old page occasionally ran
  DOMESTIC SOUTH PreCheck-only per historical data) — `wait_time_pre_check`
  is now always NA for ATL going forward, a legitimate source-driven
  behavior change, not a bug.
- Reliability: ATL's new page is noticeably less reliable than EWR/JFK/LGA
  and was observed hanging past chromote's own internal timeout with no
  error ever thrown. ATL now runs in its own `callr::r(..., timeout = 45)`
  subprocess inside `chromote_batch_wait_times.R`, isolated from the
  shared browser used for EWR/JFK/LGA, so a hung ATL attempt can never
  stall the rest of the batch. Confirmed live overnight: a ~70-minute
  cluster of ATL `callr` timeouts (02:06–03:13 on 2026-08-23) correctly
  degraded those cycles to `3/4 succeeded (still failed: ATL)` without
  affecting EWR/JFK/LGA, then self-recovered.
- Zombie-process cleanup: graceful `close()`, `processx` `kill_tree()`,
  and `ps::ps_kill_tree()` (wrong API — takes a marker string, not a
  handle) all left orphaned Chrome child processes behind on some runs,
  true even of the existing EWR/JFK/LGA `close_shared_browser()` pattern
  already in production. Settled on an outer-process PID diff (`ps aux`
  snapshot before/after the `callr::r()` call, `kill -9` on the diff)
  registered in `on.exit(..., add = TRUE)` so it fires on every exit path
  — success, thrown error, and timeout alike. Verified across ~20
  scratchpad trials and confirmed clean (0 leaked processes) through the
  overnight timeout cluster above.
- `callr` added to the package auto-install/load list in
  `scrape_data_automate.R`.
- `ATL_wait_times.R` (legacy, already excluded from execution by
  `SCRAPER_MODE=chromote_batch` via filename match) was briefly renamed
  to `ATL_wait_times_DISABLED.R` for clarity, then reverted back to the
  standard naming convention the same day once confirmed the rename was
  purely cosmetic and never affected which scraper actually runs.
- Deployed and pushed from the Pi (production host), pulled to desktop.
  See `project_atl_cloudflare_redesign_fix` memory for full debugging
  detail, and `04_Assets/chromote_scraper_transition.html` for a visual
  walkthrough of the before/after scraper architecture.

## 2026-08-21

### Housekeeping — Delete-Temp-Files Timer Rescheduled
- `tsa_app_delete_temp_files.timer` moved from 03:15 to 03:14 local time.
  Found via runlog diagnosis that the 03:15 cleanup could race a
  still-running scraper cycle and delete its live `Rtmp*` working dir out
  from under it (chromote nests its session inside R's own `Rtmp*` dir on
  the Pi) — caused a one-time 0/4 chromote batch failure (ATL/EWR/JFK/LGA)
  on 2026-08-21 that self-healed on the next cycle. Moving cleanup to
  :14 gives the prior scraper cycle a ~4-minute buffer to finish before
  cleanup runs (~25s), and finishes before the :15 cycle starts.

## 2026-08-20

### Housekeeping — README Rewritten for GitHub
- Replaced the 2-line README stub with a real project README: hero banner
  (hand-authored SVG at `00_Readme/assets/banner.svg`, using the app's own
  Navy/Teal brand palette and its in-app hero copy — "Know before you go."),
  factual badge row (R/Shiny/DuckDB + honest "no tests yet" placeholders),
  screenshot placeholders (`00_Readme/assets/screenshot-desktop.png` /
  `screenshot-mobile.png`, pending user-supplied images), architecture
  summary (Pi scrape -> DuckDB/Quack -> nightly parquet -> S3 -> EC2),
  tech stack, and current 22-airport coverage list (LAX flagged as
  temporarily down per the open outage item above, not a scraper bug).
- Closes the "Update and format README for GitHub" housekeeping todo item.

### Housekeeping — `renv.lock` Fully Reconciled with Pi (Closes Post-Cutover Tech Debt Item)
- Spot-checked `renv.lock` against the Pi (production host) for `duckdb` and
  `paws.analytics`/`paws.storage`. Found `duckdb` installed on Pi at `1.5.5`
  vs `1.5.4.2` recorded in `renv.lock`; updated the lockfile via
  `renv::record("duckdb@1.5.5")` to match Pi as ground truth.
- Confirmed `paws.storage` (the package actually used, in
  `xx_build_summary_DB.R` for the S3 parquet push) was already aligned at
  `0.10.0` on both Pi and in `renv.lock`.
- Followed up with a full `renv::snapshot()` pass run directly on the Pi
  against its live library, resolving the complete ~48-package drift noted
  in the post-cutover tech debt todo item: R version bumped `4.5.1 -> 4.6.1`
  to match installed, ~47 CRAN packages bumped to their installed versions
  (DBI, dbplyr, fs, ggplot2, httr, lubridate, Rcpp, readr, tibble, xml2,
  etc.), and the 12 unused `paws.*` sub-packages (`paws`, `paws.analytics`,
  `paws.compute`, `paws.database`, etc. — none installed, none referenced in
  code) dropped from the lockfile entirely. `renv::status()` on Pi now
  reports "No issues found."
- Committed directly from Pi (`/mnt/ssd/tsa_app`) and pulled back to
  desktop/GitHub same session. Todo item removed — fully resolved.

### Infrastructure — Pi Cutover Finalized, Desktop Decommissioned to Backup-Only
- Desktop's `tsa_app_scraper` stopped and disabled — the parallel-run
  comparison window (open since 2026-08-13) is closed. Chromote reliability
  monitoring on 2026-08-19 showed a full day (~180 cycles) with no sustained
  gaps, satisfying the bar set in `project_chromote_reliability_before_cutover`.
- `tsa_app_backup_pull_from_pi` enabled (trigger/logon-type were already
  switched to At-startup/Password via GUI on 2026-08-15).
- Desktop's `tsa_app_watchdog`, `tsa_app_scraper_validate`, and
  `tsa_app_nightly_summary_build` stopped and disabled — all 3 duplicated
  jobs already running on the Pi's own systemd timers since 2026-08-15.
- `tsa_app_quack_server` deliberately left running on the desktop (not
  disabled) for ad-hoc direct-write convenience — not part of the scheduled
  pipeline any more.
- Desktop's final footprint is now just `tsa_app_backup_pull_from_pi`
  (scheduled) + `tsa_app_quack_server` (left running, on-demand use only).
  Verified via `Get-ScheduledTask` from an independent read-only check.

## 2026-08-18

### Scraper — DEN Refactored from `httr` to `httr2`
- `DEN_wait_times.R` was the last live scraper on the legacy `httr` package
  (`GET`/`add_headers`/`content`+`fromJSON`); converted to `httr2`
  (`request`/`req_headers`/`req_perform`/`resp_body_json`), matching the
  convention used by all other 21 `*_wait_times.R` scrapers (e.g. DCA).
- Verified in scratchpad that `resp_body_json(simplifyVector = TRUE)`
  reproduces the same nested data-frame structure `fromJSON` produced, and
  that the existing `upper_bound()` range-parsing logic yields identical
  output against a live API pull. `dbAppendTable` write path/table/columns
  unchanged — no DB schema or write-logic risk in this change.
- Dropped the now-unused `jsonlite` library from the file's header comment.

### Data Quality — DTW Checkpoint Hours Populated (Desktop + Pi)
- Added 7 `airport_checkpoint_hours` rows (one window per day-of-week) for
  DTW's McNamara checkpoint, closing the backstop-hours gap left when the
  scraper shipped 2026-07-22. Evans left with no rows (24/7 unrestricted
  default) — see below.
- Data-first diagnosis (27 days of live `tsa_wait_times`, UTC `time`
  converted to `America/Detroit` — DTW is Eastern, not Central) directly
  contradicted the posted metroairport.com text. The site claims McNamara
  has "at least one checkpoint open 24/7" and Evans "closes daily from
  10:45pm until 2:45am." Live data showed the opposite: McNamara had a
  clean, repeatable 80–100% exact-zero-reading window every single night
  (≥75% zero-rate threshold, ~22:00–04:00, Wed/Sat ~21:00–04:00), while
  Evans's zero-readings were sparse and inconsistent (1–3hr, varying day to
  day, never exceeding ~95% zero-rate) — judged as ordinary low-traffic
  quiet periods (a handful of walk-ups reading `wait_time=0`) rather than a
  real closure, per user's read of the data.
- McNamara windows use the SLC-style floor/ceil 30-min buffer (open 03:30,
  close 22:30 most days; close 21:30 Wed/Sat) and mirror General into
  PreCheck, since DTW's scraper duplicates one shared reading into both
  fields (no distinct PreCheck signal, same convention as SLC/MCO/SFO). No
  CLEAR lane. Evans intentionally received zero rows rather than an explicit
  24/7 row, relying on the existing "no rows = unrestricted" schema default.
- Written via the JFK T1/IAH Terminal D/SLC multi-window schema
  (`window_seq`/`day_of_week`) to both desktop (localhost) and the Pi
  (192.168.1.207, live authoritative Quack server) in one batch, verified
  from an independent connection on both hosts.

### Data Quality — SLC Checkpoint Hours Populated (Desktop + Pi)
- Added 14 `airport_checkpoint_hours` rows (Checkpoint 1 + Checkpoint 2, one
  window per day-of-week each) for SLC, closing the backstop-hours gap left
  when the scraper shipped 2026-07-22.
- Data-first diagnosis (27 days of live `tsa_wait_times`, UTC `time` column
  converted to `America/Denver`) showed both checkpoints consistently
  closing ~20:00–22:00 nightly (Checkpoint 2 later on Mondays, ~23:00) —
  this doesn't match the posted TSA text (Checkpoint 1 "3:30am–1am",
  Checkpoint 2 "6am–5pm") on either open or close, for 27 straight days.
  User reviewed a derived per-day-of-week open/close table side-by-side with
  the posted hours and chose to trust the live data over the stale-looking
  posted text.
- Hours values are the per-day-of-week median open/close from the live data,
  rounded per user's instruction: open floored down to the prior 30-min
  mark, close ceiled up to the next 30-min mark (buffer margin). General and
  PreCheck windows are identical, since SLC's scraper duplicates one
  shared airport-wide reading into both fields (no distinct PreCheck
  signal) — same convention as MCO/SFO. No CLEAR lane at SLC.
- Written via the JFK T1/IAH Terminal D multi-window schema
  (`window_seq`/`day_of_week`), to both desktop (localhost) and the Pi
  (192.168.1.207, live authoritative Quack server) in one batch, verified
  from an independent connection on both hosts.

## 2026-08-15

### Data Quality — `tsa_wait_times` Duplicate Rows Deduped (Desktop + Pi)
- Root-caused and cleaned up the 10,649 duplicate-row groups (21,333 rows)
  found 2026-08-13 during Pi migration verification. Two distinct causes:
  - **ATL (8,900 groups, 2026-06-02 through 06-09 only, exact duplicates):**
    tied to a chromote teardown regression — commit `136286f` (2026-06-11)
    stripped ATL's `tryCatch`-wrapped session-close down to a bare
    `rm(page, session, url)`, and commit `7e4ba81` (2026-06-12) restored safe
    teardown. Duplicates stop dead on 06-09, the day before the fix window
    closed, confirming the teardown instability (not an active/ongoing bug)
    as the cause.
  - **IAH (1,747 groups, all ~2026-03-09, on the pre-JSON-migration chromote
    scraper):** 780 of these are *not* duplicate writes — they're two
    genuinely different `wait_time` readings colliding on the same
    `datetime` value, with no `entry_timestamp` column to disambiguate which
    came first. User decision: keep the lower `wait_time` per colliding pair
    (treated as the accurate live reading vs. a stale/pre-refresh value).
  - Both root causes are closed — ATL's teardown fix landed 2026-06-12, IAH
    moved off chromote entirely on 2026-07-14 — so this was a one-time
    cleanup of historical data, not a symptom of a live bug.
- Dedup rule (single query, handles both cases): `ROW_NUMBER() OVER
  (PARTITION BY airport, checkpoint, datetime ORDER BY wait_time ASC NULLS
  LAST, rowid ASC)`, delete every row after rank 1. Verified against a
  synthetic test DB before touching production (rowid-based DELETE isn't
  supported over Quack — `Binder Error: Can only delete from base table` —
  same restriction as the known UPDATE gap, so this required a direct file
  connection with each Quack server briefly stopped).
- Executed on **both** copies per CLAUDE.md's Verified-Facts Gate (SELECT
  with the DELETE's exact WHERE clause run first, matched count shown before
  executing, same turn): desktop `01_Data/tsa_app.duckdb` — 10,684 rows
  deleted (5,942,421 → 5,931,737), 0 dup groups remaining. Pi
  `/mnt/ssd/tsa_app/01_Data/tsa_app.duckdb` — same 10,684 rows deleted
  (5,948,002 → 5,937,318; Pi had accumulated the identical dup set via the
  2026-08-13 seed copy, unchanged since), 0 dup groups remaining. Both Quack
  servers stopped/restarted around the direct-connection window and verified
  serving again afterward. Closes the `todo_list.txt` "Data Quality —
  Duplicate Rows in `tsa_wait_times`" item.

### Data Quality — IAH Terminal D Split-Shift Hours Written (Multi-Window Schema)
- Wrote 11 `airport_checkpoint_hours` rows for `IAH Terminal D` General lane
  using the `window_seq`/`day_of_week` schema added earlier today for JFK
  Terminal 1 (see below): Sun/Mon/Wed/Fri get two windows each (07:00-11:30
  and 16:30-20:00), Tue/Thu/Sat get one continuous window (07:00-20:00) —
  matching fly2houston.com/iah/security/'s posted "IAH Terminal D TSA
  checkpoint hours" section, unchanged since first found 2026-07-14.
- Data-first check confirmed it: a 42-day `tsa_wait_times` profile, once
  correctly converted from the raw UTC `time` column to America/Chicago local
  time (an initial pass using the raw `datetime` column was off by IAH's 5hr
  UTC offset and wrongly looked continuous 24/7), showed hours with literal
  zero variance (always exactly the 5-min floor reading) lining up almost
  exactly with the posted closed windows, vs. real spread during posted-open
  hours — including the half-hour opening/closing transitions inside hours 11
  and 16. No PreCheck lane exists at Terminal D (100% NA the whole window),
  left NA on every row. Replaces the single continuous 07:00-22:30 placeholder
  row from the 2026-07-14 JSON migration (an outer-bound-only fix for an
  evening data-loss bug, never a real fix for the midday gap). Written to
  both desktop and Pi Quack servers, verified from an independent connection
  on each. Closes the `todo_list.txt` "IAH Terminal D Split-Shift Hours" item.

### Data Quality — BOS and LAS Checkpoint Hours Derived From Live Monitor Data, Monitors Retired
- Neither airport has a published checkpoint-hours schedule anywhere (airport
  site, TSA's schedule tool, CLEAR, general search) — that's why the
  `tsa_app_bos_hours_monitor`/`tsa_app_las_hours_monitor` polling
  infrastructure was built in the first place (see
  `project_bos_scraper_research`/`project_las_scraper_completion`). Analyzed
  26 days of BOS data (since 2026-07-20) and 24 days of LAS data (since
  2026-07-22), 15-min-interval `is_open` polls, aggregated by hour-of-day and
  cross-checked by day-of-week for consistency.
- **LAS**: all 4 checkpoints, both general and PreCheck lanes, are 24-hour
  operations — completely consistent across every day sampled, zero
  ambiguity. Wrote `airport_checkpoint_hours` rows for all 4 (00:00→+1d
  00:00).
- **BOS**: 6 of 7 checkpoints had a clean, repeatable daily pattern (early
  open, evening close) and got real hours rows, including Checkpoint 1 (real
  lane is standard-only despite a "precheck" field existing in the
  monitor data — Checkpoint 2 is the dedicated PreCheck-only checkpoint for
  the same gate area) and Checkpoint 7 (nearly 24hr, with a genuine ~2hr
  overnight closure ~01:30-04:30 consistent across all 7 days). **Checkpoint
  6 (All E Gates) was deliberately left with no hours row** — its open/closed
  pattern varies wildly by day of week with no repeatable schedule (e.g.
  Friday spikes to 100% open 16:00-19:00, Wednesday stays near-0% almost all
  day), which the schema's single open/close-pair-per-lane can't represent
  without risking hiding real wait-time data behind a wrong guess (same
  limitation already documented for IAH Terminal D).
- All 10 rows written via a direct Quack `INSERT` to **both** the desktop and
  Pi Quack servers (parallel-write, since it wasn't yet confirmed which one
  is the sole production source), verified identical from an independent
  connection on each host.
- Teardown completed per the original plan: both scheduled tasks deleted by
  the user via Task Scheduler GUI, `bos_hours_monitor` (29,332 rows) and
  `las_hours_monitor` (17,598 rows) dropped on desktop (never existed on the
  Pi), `02_Scripts/xx_bos_hours_monitor.R`/`xx_las_hours_monitor.R` deleted
  from the repo, diagnostic/insert/teardown scripts archived under
  `02_Scripts/archive/xx_20260815_bos_las_hours_*.R`.

### Fixed — `tsa_app_watchdog` Action Field Corruption (Blind Since 2026-08-13)
- Fixed via GUI re-edit (Actions tab → Edit): Arguments had a bled-over
  duplicate `Files\R\R-4.5.1\bin\Rscript.exe ` prefix ahead of the real
  quoted script path, and WorkingDirectory had extraneous embedded quotes —
  same corruption pattern as `project_windows_task_scheduler_gotchas` item
  19/22, caused by an earlier failed `Set-ScheduledTask` attempt. Verified
  fixed via raw XML (Command/Arguments/WorkingDirectory now match the
  healthy pattern used by `tsa_app_scraper`) and a manual
  `Start-ScheduledTask` test run: `LastTaskResult 0`, runlog shows real
  fresh output (jumped from a stale 2026-08-11 entry straight to today,
  both freshness and Quack-liveness checks OK).

### Pi Cutover — Backup-Pull Task Retimed to "At Startup", Left Disabled
- User applied the trigger/logon-type change via the Task Scheduler GUI
  (per the corruption risk documented in
  `project_20260812_scraper_task_command_corruption_outage`, this was
  intentionally not scripted): `tsa_app_backup_pull_from_pi` now uses a Boot
  trigger + `LogonType Password` instead of "At log on" + Interactive,
  matching the rest of the project's scheduled tasks. Left disabled
  pending desktop's scraper actually being stopped. Verified via raw task
  XML: `<BootTrigger />`, `<LogonType>Password</LogonType>`,
  `<Enabled>false</Enabled>`, Command/Arguments unchanged.

### Pi Cutover — Backup-Pull Script Reviewed, Confirmed Correct
- Read `xx_backup_pull_from_pi.R` in full for the first time this round.
  Confirmed it's a correct Pi→desktop delta pull (client to the Pi's Quack
  server, watermarked `tsa_wait_times` sync, full-replace
  `airport_checkpoint_hours` sync to sidestep NULL `entry_timestamp` rows) —
  no code changes needed. Also confirms desktop's own `tsa_app_quack_server`
  task will have no remaining consumer once desktop's scraper stops, since
  this script never touches it.
- Inspected the task's raw XML: Command/Arguments are clean (no corruption),
  currently `LogonType InteractiveToken` + "At log on" trigger, Enabled.
- While checking for Task Scheduler corruption risk before touching anything,
  reconfirmed `tsa_app_watchdog`'s Action field is still corrupted (same
  duplicated-path pattern first flagged 2026-08-13, `LastTaskResult
  2147942667`/`0x8007010B`) — not fixed yet. Desktop's watchdog has been
  silently blind since; Pi's own watchdog timer is healthy and unaffected.

### Pi Cutover — Enabled Remaining Timers, Fixed Merge-Introduced Production Regression
- Enabled all 5 Pi systemd timers (`quack_server`, `scraper`, `watchdog`,
  `scraper_validate`, `nightly_summary_build`), all confirmed clean.
- Committed the `paws.storage::s3()` fix + 8 archived diagnostic scripts from
  the prior session; reconciling desktop/Pi git histories to do so required a
  merge with conflict resolution.
- A `git checkout --theirs` resolution during that merge silently clobbered 3
  Pi-specific portable-path fixes in `scrape_data_automate.R` (reverted to
  hardcoded Windows paths), breaking `tsa_app_scraper.service` on the Pi for
  every 5-min cycle starting 08:10 EDT. Root-caused via diff against the Pi's
  pre-merge commit, restored the 3 fixes, verified via 2 consecutive clean
  live scrape cycles.
- The same merge pulled the Pi's env-var-based SMTP credential lookup onto
  desktop, which would have silently broken desktop's watchdog/validate email
  alerts (desktop's `.Renviron` has no `SMTP_PASSWORD` — it uses the Windows
  keyring instead). Fixed by branching credential lookup by `Sys.info()`
  sysname in `xx_watchdog_check.R` and `xx_validate_scrape.R`, so each
  platform uses its own working method from the same shared script.
- Set up SSH-key GitHub auth on the Pi (`~/.ssh/github_pi`, ed25519) since
  HTTPS password auth is disabled by GitHub and no PAT was available.

### Pi Temp-File Cleanup — Moved to a Systemd Timer
- `zz_delete_temp_files.R` was desktop-only manual scratch (gitignored, no
  scheduled trigger). Made it OS-aware (`Sys.info()` branch: Windows keeps
  the `HeadlessChrome|Rtmp` pattern under `AppData/Local/Temp`; Linux targets
  `/tmp` with just `Rtmp` — chromote nests its logs inside R's own `Rtmp*`
  session dir on the Pi, no separate `HeadlessChrome*` dirs exist there),
  untracked the `.gitignore` exclusion so it syncs via git, and added
  `tsa_app_delete_temp_files.service`/`.timer` (daily 03:15, after the
  nightly summary build). Verified via manual run: 32 items deleted, 0
  failed.

### Data Quality — JFK Terminal 1 PreCheck Double-Closure Fixed, LGA PreCheck Edge Cases Re-Verified
- Rechecked the two 2026-07-12 recheck todos (JFK Terminal 1's 24hr PreCheck
  judgment call, LGA's Terminal B early-open / Terminal A gap) against a full
  month of fresh `tsa_wait_times` data. First analysis pass was wrong: raw
  `datetime` is a genuine UTC instant (confirmed pre-existing finding, see
  `project_utc_timezone_storage_issue`), and extracting hour directly from it
  without converting to airport-local time shifted every reading by the
  airport's UTC offset (4hrs for Eastern in August) — caught mid-session and
  corrected via the same `force_tz(UTC) |> with_tz(timezone)` pattern already
  used in `xx_build_summary_DB.R`.
- **LGA Terminal B**: corrected data *confirms* the existing 03:00 PreCheck
  open (flatline-zero wait 8pm-2am, real transition starting exactly 3am,
  ramping to real traffic by 5-6am) — no change. **LGA Terminal A**: no fresh
  data exists past 2026-05-04 (Spirit Airlines shutdown, `is_active=FALSE`
  already set) — nothing to recheck, checkpoint is dormant.
- **JFK Terminal 1**: corrected data shows a real, highly consistent
  double-closure pattern — median `wait_time_pre_check` = 0 on 30-31 of 31
  days (both weekday and weekend, same shape) at local hours 1-3am and 6-7am.
  Calibrated against Terminal 8 (confirmed 4am-8pm hours), whose median
  cleanly transitions exactly at its real open/close boundaries, confirming
  the method works once the timezone bug is fixed. Pinned exact boundaries at
  15-min-bucket resolution: two PreCheck windows, **08:00-01:00** (wraps) and
  **03:30-06:00**, closed otherwise. General hours unchanged.
- `airport_checkpoint_hours` only supported one open/close pair per
  checkpoint per lane, so this also unblocks IAH Terminal D's known
  split-shift gap (`project_windows_task_scheduler_gotchas`... see the
  IAH Terminal D todo item) — added `window_seq INTEGER DEFAULT 1` and
  `day_of_week VARCHAR` columns (additive `ALTER TABLE`, both desktop and Pi
  copies, 123 rows unchanged on each, verified via `DESCRIBE`). The
  append-only "latest row wins" convention is now "latest *batch* wins" —
  multiple window rows sharing one `entry_timestamp` represent one
  checkpoint's current (possibly multi-window, possibly day-of-week-varying)
  hours.
- Rewrote `xx_build_summary_DB.R`'s hours-gating: `hours_lookup` now keeps
  every row in the latest batch instead of one row per checkpoint; each
  lane's non-NA windows are nested into a per-checkpoint list-column; the
  scalar `is_open()` was replaced with `is_open_lane(tod, weekday, windows)`
  (`purrr::pmap_lgl` across the three lanes), TRUE if the window list is
  empty (same "no known restriction" meaning as before) or any window whose
  `day_of_week` is NA or matches the row's weekday contains `tod`.
  **`app.R` needed zero changes** — it only ever consumed the pre-gated
  `avg_time_std`/`avg_time_tsa_precheck`/`avg_time_clear`/`is_active`
  columns from `tsa_wait_time_summ`, filtered by `weekday`/`bucket_time`,
  both already in the exact vocabulary the new schema uses.
- Regression-tested before going live: ran the original and rewritten logic
  against the same data snapshot (via scratch copies, not the production
  summary DB) — 75,194 rows, zero diffs across every checkpoint. Wrote JFK
  Terminal 1's 2-row batch via the standard dual-write pattern (localhost +
  Pi, before/after counts, independent-connection verify) — required
  stopping and restarting the Quack server on both hosts first, since Quack's
  ATTACH connection doesn't support `ALTER TABLE` (`Alter not implemented
  yet` — new finding, same restriction class as the already-known UPDATE
  block). Re-ran the live build afterward and confirmed JFK Terminal 1 now
  correctly NAs out 01:15-03:15 and 06:15-07:45 and shows real values
  everywhere else.
- Insert script archived at
  `02_Scripts/archive/xx_20260815_jfk_t1_hours_insert_EXECUTED.R`.

---

## 2026-08-14

### Pi Scraper — Found and Fixed a 24+ Hour Silent Data-Loss Bug (ATL/EWR/JFK/LGA)
- While checking the Pi vs. desktop parallel-run comparison ahead of a planned
  full cutover, found the Pi's `tsa_wait_times` had **zero rows for ATL/EWR/JFK/LGA
  since 2026-08-13 15:50** (~24h, ~289 cycles) and was also running at roughly
  1/5 the expected row volume for its other 17 airports.
- Root cause: `safe_read_html_live()` in `scrape_data_automate.R` called
  `quit(save="no", status=0)` when a page failed to load twice. Since all 21
  airport scripts run in one shared R session (not subprocesses), this killed
  the *entire* orchestrator mid-cycle, not just the failing airport — so
  whichever of the 4 chromote airports got randomly drawn first (execution
  order is shuffled each cycle) and hit a chromote hiccup would silently
  truncate every airport scheduled after it for that cycle. Reproduced live on
  the Pi under full 21-scraper load (chromote alone in isolation ran cleanly
  3/3 times; under full load it failed both attempts and killed the process
  twice in a row with two different underlying chromote error messages).
- Fix: replaced the `quit()` call with `stop()`, which the orchestrator's
  existing `tryCatch`/retry-pass logic already handles per-airport. Verified
  live against the Pi's production DB — a failing ATL now logs an error and
  the cycle continues normally for every other airport, retry pass included.
  Applied to both the desktop's committed copy and the Pi's local copy
  (which also carries its own uncommitted `here::here()` path fixes).
- Also discovered a smaller follow-up during the retry-pass run: ATL's failed
  session appears to close a chromote object shared with JFK's retry
  (`Chromote has been closed`), causing JFK's retry-pass attempt to fail too.
  Not yet root-caused or fixed — tracked in `todo_list.txt`.
- The Pi's missing 24h window for ATL/EWR/JFK/LGA (and the undercounted rows
  for the other 17 airports during that stretch) has **not** been backfilled
  yet — desktop has full data for the same window. Backfill approach (delta
  vs. full re-seed) tracked in `todo_list.txt`, pending a decision.

### Pi Scraper — Fixed "Chromote has been closed" Cross-Contamination Between Airports
- Root cause: ATL/EWR/JFK/LGA all only tore down their chromote session in a
  block at the *bottom* of their function, which the `quit()`-to-`stop()` fix
  above causes to be skipped entirely on a failed page load — leaving an
  orphaned default chromote object that the next chromote airport in the same
  shared R session could pick up broken, cascading into further failures that
  looked like site outages but were actually caused by our own teardown gap.
  Fixed by moving teardown into `on.exit()` at the top of each of the 4
  scripts, so it always runs. Verified live: with JFK's URL deliberately
  broken to force permanent failure, ATL/EWR/LGA all continued scraping and
  writing successfully across multiple cycles in the same run.
- Also removed `RSelenium` and `netstat` from the orchestrator's per-cycle
  package load — no active scraper uses either (confirmed via grep; only
  retired `archive/*_scrape_v1.R` versions do), so both were pure overhead on
  every 5-minute cycle right before the chromote scrapers run.

### Pi Scraper — Root-Caused the Widespread Silent Per-Cycle Gaps as the Same `quit()` Bug
- After the fixes above, a full audit of all 21 non-LAX airports' scrape
  history on the Pi found dozens of 20-210 minute gaps per airport, scattered
  across the whole cutover window, almost none with a matching `ERROR in`/
  `RETRY FAILED` runlog line. Confirmed this is the historical impact of the
  now-fixed `quit()`-cascade bug rather than a new or Linux/Pi-specific issue:
  per-airport kickoff rate across the full runlog history was ~30-40%, but
  97-100% (38-40/39 cycles) in the stabilized post-fix window. Also confirmed
  via a write/readback roundtrip test that duckdb's R driver writes a naive
  `TIMESTAMP` column's absolute UTC instant regardless of the value's display
  tzone — identical behavior on Windows and Linux — so an initial finding that
  looked like a Pi-specific 4-hour timestamp anomaly was this same known,
  already-handled convention (see `project_utc_timezone_storage_issue`), not a
  bug.

### Pi Scraper — Backfilled the 2026-08-13/14 Data Gap From the Desktop's Parallel Copy
- The desktop's parallel-run copy for the same window was independently
  confirmed clean (zero gaps >15 min across all 21 non-LAX airports, 287-288 of
  a possible 288 cycles each over the trailing 24h) — it was not affected by
  the `quit()` bug at any meaningful scale, so it was safe to use as the
  backfill source instead of a full wipe-and-reseed.
- Ran a dual-ATTACH anti-join (local `quack:localhost` for the desktop's own
  DB, remote `quack:192.168.1.207` for the Pi's) matched on
  `(airport, checkpoint, datetime)` for the window 2026-08-13 00:00 through
  2026-08-14 21:00. Quack can't stream a cross-remote `INSERT...SELECT` in one
  statement ("Multiple streaming scans... not currently supported") — worked
  around by materializing the anti-join result into an R dataframe via
  `dbGetQuery()`, then `dbAppendTable()`-ing it into the Pi.
- **31,744 rows inserted** across all 21 affected airports (LAX excluded — no
  data on either side, matches its known ongoing 403 outage). Verified from an
  independent connection: row counts matched the pre-write count exactly, zero
  duplicate `(airport, checkpoint, datetime)` groups introduced.
- Diagnostic/backfill scripts archived at `02_Scripts/archive/xx_20260814_*.R`
  for reference (gap-detection queries, tz roundtrip repro, anti-join count/
  spot-check/insert/verify).

### Nightly Summary Build — Fixed a `paws` Meta-Package renv Trap on the Pi
- `xx_build_summary_DB.R`'s S3 push called `paws::s3()` (the bare `paws`
  meta-package, which re-exports every AWS service's constructor). Loading its
  namespace requires R to resolve *all* of `paws`'s `Imports:` — all ~14 AWS
  service sub-packages — even though only S3 is ever used.
- On the Pi, this silently triggered a from-source rebuild of all 14 packages
  via renv on `tsa_app_nightly_summary_build`'s very first manual test run,
  even though `paws.storage`/`paws.common` (all that's actually needed) were
  already sitting in `/mnt/ssd/R/library` — renv's project-private library
  just didn't know about them, since they were never installed *through* renv.
  Matches the documented paws-meta-package trap from the Phase 0 spike
  (`feedback_pi_prefer_prebuilt_packages`), just triggered by a different
  script this time.
- Fixed by switching to `paws.storage::s3()` (exports `s3()` directly, only
  depends on `paws.common`) in both the desktop's committed copy and the Pi's
  local copy. `renv::hydrate()` then linked `paws.storage` in from the
  existing system library in 0.17 seconds — no compile needed.
- `tsa_app_watchdog.service` and `tsa_app_scraper_validate.service` (drafted
  earlier during the 2026-08-13 cutover but never enabled) were manually
  tested clean on the Pi — validate even confirmed it can send a real email
  from the Pi. `tsa_app_nightly_summary_build.service` confirmed clean after
  the paws fix. None of the three timers are enabled yet — tracked in
  `todo_list.txt`.

## 2026-08-13

### Quack Server — Task Scheduler Restart Outage Resolved
- `tsa_app_quack_server` restart (to pick up a lowered WAL `checkpoint_threshold`,
  5MB from 16MB default) triggered a multi-hour outage: an embedded-quote
  corruption in the task's Action fields (fixed via GUI retype), followed by a
  `STATUS_ACCESS_VIOLATION` (`0xC0000005`) crash on every launch attempt —
  Task Scheduler, direct launch, any filename, any port, with or without the
  quack extension involved. Root cause: the task's `Arguments` field held a
  bare relative script filename instead of a fully-qualified absolute path.
  Fixed by setting `Arguments` to the absolute path
  (`C:\Users\james\Documents\R\tsa_app\02_Scripts\zz_database.R`); confirmed
  stable across multiple scraper cycles afterward.
- `02_Scripts/zz_database.R` no longer runs `FORCE INSTALL quack` on every
  startup — now checks `duckdb_extensions()` and only installs if not already
  present, always `LOAD`s. Removes an unnecessary file-overwrite on every
  server start.

### Pi Migration — Systemd Units, Live Cutover, Backup Pull
- Added `02_Scripts/systemd/` unit files (service + timer) mirroring the
  desktop's Task Scheduler triggers for the Quack server, scraper (every
  5min), nightly summary build (02:03), and validate (02:18). Only the Quack
  server and scraper units were actually enabled/tested on the Pi today;
  build/validate/watchdog remain desktop-only for now.
- Fixed `zz_database.R`'s `quack_serve()` call: was bound to `localhost`,
  which can never accept remote connections regardless of hostname/DNS —
  changed to `0.0.0.0` with `allow_other_hostname := true` (Quack refuses
  non-localhost binds otherwise). Client connections from the desktop also
  need `DISABLE_SSL true` — Quack's HTTPS client fails TLS verification when
  connecting by raw LAN IP instead of a matching hostname cert. Traffic stays
  on the private home LAN, not the public internet, so plaintext (token auth
  still applies) is an accepted tradeoff here. Client should target the Pi's
  LAN IP directly (`192.168.1.207`, DHCP), not the `unbuntuserverpi` hostname
  — that resolves via Tailscale MagicDNS on the desktop, and this traffic is
  meant to stay on-LAN rather than depend on Tailscale being up.
- Executed the live DB cutover to the Pi (Phase 1 step 7): checkpointed the
  desktop's WAL, built a seed copy via the live Quack client (a raw file copy
  was blocked by DuckDB's OS-level exclusive lock — Quack's TCP protocol
  bypasses that), transferred to `/mnt/ssd/tsa_app/01_Data/` on the Pi
  (MD5-verified), ran delta-push convergence, then flipped: disabled the
  desktop's `tsa_app_scraper`, ran a final delta push (desktop/Pi matched
  exactly: 5,882,073 rows), and started the Pi's own scraper timer.
- Found `tidyverse` was never actually installed on the Pi — the scraper's
  auto-install fallback (`foo()`) triggered under `bspm`/D-Bus (r2u's binary
  package manager), which fails non-interactively under systemd (no session
  bus). Installed via a real interactive SSH session instead (succeeded,
  binary via r2u, no source compile). Also fixed hardcoded Windows paths
  (`sink()`, `list.files()`, `here::here()` calls) in `scrape_data_automate.R`
  and the runlog paths in `xx_build_summary_DB.R`/`xx_validate_scrape.R`/
  `xx_watchdog_check.R` — applied Pi-locally only (uncommitted, matching the
  existing SMTP `creds_envvar()` precedent), since the desktop's copies must
  stay hardcoded per the Phase 1 plan.
- Verified post-cutover: zero data loss (full anti-join, desktop's frozen
  5,882,073 rows all present on Pi), zero *new* duplicates from the migration
  itself — found 10,649 pre-existing duplicate groups (21,333 rows) in
  `tsa_wait_times`, confirmed present identically on both desktop and Pi
  (not introduced today), logged to `todo_list.txt` for cleanup. Pi ran 5+
  consecutive unattended 5-minute cycles cleanly after the fixes.
- Real-world tested `xx_backup_pull_from_pi.R` for the first time (previously
  drafted but unverified) and found/fixed a bug: `airport_checkpoint_hours`
  isn't append-only-safe like `tsa_wait_times` — 17 of 113 rows predate the
  `entry_timestamp` column and are `NULL`, which a `> watermark` comparison
  silently and permanently excludes. Switched that table to a full-replace
  snapshot each run instead. Scheduled via new Task Scheduler job
  `tsa_app_backup_pull_from_pi` ("At log on" trigger).
- Desktop's `tsa_app_scraper` was re-enabled by user request for a parallel
  comparison day (through 2026-08-14) before deciding desktop's final role
  (backup-only vs. fully retired) as part of the duplicate cleanup.

## 2026-08-12

### renv Step 6 — EC2 Rollout Complete
- EC2's app-scoped renv library (`03_App/tsa_wait_time_app/renv/`) is now
  functional and reproducible. Root cause of the prior day's stalled rollout
  wasn't resource exhaustion as first suspected — it was a permissions bug:
  renv had symlinked most packages into `/home/ubuntu/.cache/R/renv/cache/`,
  but Shiny Server runs the app as the `shiny` OS user, which had no
  traversal permission into `/home/ubuntu`. Fixed with a scoped `chmod`
  (execute-only traversal + read down the cache path). Also fixed
  `app_cache/sass` ownership (was `ubuntu:ubuntu`, blocking `shiny` from
  writing its own font cache).
- Generated the app-dir's first real `renv.lock` via `renv::snapshot()`
  (previously the nested project had a populated library but no lockfile —
  not reproducible). Snapshotted twice: once for `app.R`'s actual runtime
  deps, again with `type="all"` after installing `duckdb` and
  `paws.analytics` ahead of planned ads/login-freemium work, so the whole
  library (91 packages) is now pinned.
- Installed `duckdb` (prebuilt binary unavailable on Posit Package Manager
  for this snapshot; compiled from source successfully, ~50 min, stable
  memory/disk throughout — EC2's resources were not actually the blocker
  once the permissions bug was separately fixed) and `paws.analytics`
  (hung indefinitely on R's byte-compiler — a known pathology with its huge
  generated AWS SDK code; resolved with `--no-byte-compile`, completed in
  seconds).
- **Found and fixed a related bug**: the app-dir's new `renv.lock` caused
  `here::here()` to stop its upward root search at the app directory
  instead of the repo root (newer `{here}` versions treat a directory
  containing `renv.lock` as a valid project root), breaking the relative
  path to `01_Data/tsa_app_summ.parquet` and 500ing the live site. Fixed
  properly in `03_App/tsa_wait_time_app/app.R` via `here::i_am()`, which
  pins the root explicitly regardless of any other sentinel file —
  committed, pushed, and pulled onto EC2 rather than patched locally.
- Cleaned ~2.8GB of orphaned `/tmp/Rtmp*` directories left over from the
  prior day's failed compile attempts, plus a stray zero-byte artifact
  file. Removed a broken `paws.analytics` leftover directory (missing
  DESCRIPTION) before the fresh install.
- Verified end-to-end in-browser: site loads, chart renders live wait-time
  data, no console errors.

## 2026-08-08

### Investigation — LAX Scraper 0-Row Outage
- LAX returned 0 rows on 2026-08-07. Investigated `LAX_wait_times.R`'s source
  URL (`https://www.flylax.com/wait-times`) directly: page now returns HTTP
  403 with a genuine Drupal "Access denied" body, and is no longer listed in
  flylax.com's `sitemap.xml`. Ruled out bot-blocking (LAX homepage loads fine
  from the same client/UA) and ruled out a scraper-side issue (user
  independently confirmed "not authorized" visiting the page on their phone).
  Conclusion: LAX pulled/unpublished the page; no code fix applies. Logged as
  an outstanding outage to periodically recheck — see `todo_list.txt`.

## 2026-07-22

### New Scraper — PHX (Phoenix Sky Harbor International)
- Added `02_Scripts/PHX_wait_times.R`, a brand-new airport (no prior scraper
  or `airport_checkpoint_hours` rows existed). Plain JSON API confirmed via
  browser DevTools: `GET api.phx.aero/avn-wait-times/raw?Key=...` — no
  chromote needed. Envelope reports `success: false` even when `current`
  holds valid live readings; gated on the array being non-empty instead.
- 5 checkpoints (T3, T4 Checkpoint A/B/C/D). `projectedWaitTime` is in
  seconds (confirmed by cross-check against the payload's own min/max-minute
  fields: 360s/60=6=avg(4,8), 420s/60=7=avg(5,9)), converted to minutes for
  `wait_time`. No live open/closed flag and no distinct PreCheck field in the
  payload, so the single reading is mirrored into `wait_time_pre_check`, same
  "duplicate the only number that exists" convention as SLC/DTW. No CLEAR
  data. Timezone: `America/Phoenix` (no DST).
- `airport_checkpoint_hours` populated immediately from user-supplied
  skyharbor.com hours (same as SFO/LAS): T3 and T4 Checkpoint A are 24hr
  (NULL/NULL); T4 Checkpoint B 4:15a-8:30p; T4 Checkpoint C 3:15a-12:30a
  (wraps past midnight); T4 Checkpoint D 3:15a-7:30p. General and PreCheck
  columns set identically since it's a mirrored reading, not two live
  signals.
- No orchestrator wiring needed (auto-discovered by the `*_wait_times.R`
  glob); no `app.R` changes needed.
- Verified via two live single-cycle write tests against `tsa_wait_times`:
  5 rows landed each run with sane per-checkpoint values and correct
  `America/Phoenix` timestamps.

### New Scraper — LAS (Harry Reid International)
- Added `02_Scripts/LAS_wait_times.R`, a brand-new airport (no prior scraper
  or `airport_checkpoint_hours` rows existed). Same Zensors JSON-widget vendor
  as BOS — confirmed via a `chromote` network sniff of
  `harryreidairport.com/security-wait-times` (todo item speculated the data
  only appears after a dropdown interaction; in practice `waitTimeExplorer.init`
  fires on initial page load and returns all 4 checkpoints directly, same
  discovery as BOS, no browser needed for the production scraper itself).
- 4 checkpoints (T1 - A/B Gates, T1 - C Gates, T1 - C/D Gates, T3 - D/E Gates),
  all with both `standard` and `precheck` paths — no PreCheck-only/Standard-only
  edge cases like BOS, and no naming collisions requiring a disambiguating
  prefix. No CLEAR data. Timezone: `America/Los_Angeles`.
- No `airport_checkpoint_hours` rows added yet — no source gives concrete
  per-checkpoint hours (same as BOS). A temporary `tsa_app_las_hours_monitor`
  Task Scheduler job (every 15min, offset :05/:20/:35/:50) polls the live
  `open` flag into a new `las_hours_monitor` DuckDB table (direct Quack
  `CREATE TABLE`); see `todo_list.txt` for the ~2026-08-19 teardown plan.
  That task was registered with `LogonType Interactive` (not `Password`)
  because the tool shell used to create it wasn't admin-elevated — needs a
  one-time manual GUI switch, also tracked in `todo_list.txt`.
- No orchestrator wiring needed (auto-discovered by the `*_wait_times.R`
  glob, confirmed picked up on the very next cycle after rename); no `app.R`
  changes needed (airport dropdown derives from the DB).
- Verified via a live single-cycle write test against `tsa_wait_times`: 4
  rows landed with sane per-checkpoint values and correct
  `America/Los_Angeles` timestamps.

### New Scraper — SLC (Salt Lake City International)
- Added `02_Scripts/SLC_wait_times.R`, a brand-new airport (no prior scraper
  or `airport_checkpoint_hours` rows existed). Endpoint found via browser
  DevTools: `GET https://slcairport.com/ajaxtsa/waittimes`, plain JSON (server
  mislabels the response as `text/html`, so `resp_body_json(check_type =
  FALSE)` is required).
- The API gives one **airport-wide** current wait ("rightnow", minutes) and a
  live per-checkpoint Open/Closed flag under `precheck_checkpoints` — but no
  distinct measured PreCheck wait time, just an airport-level boolean that
  PreCheck exists. Per user decision, the single "rightnow" value is
  duplicated into both `wait_time` and `wait_time_pre_check` for each
  checkpoint currently marked Open (gated independently per checkpoint); a
  Closed checkpoint gets `NA` for both. No CLEAR lane.
- Only one terminal exists (`Terminal 1`), so checkpoints are stored bare as
  `Checkpoint 1` / `Checkpoint 2` (no terminal prefix), per the BOS/PHL
  "only disambiguate on actual collision" convention. Timezone:
  `America/Denver`.
- No `airport_checkpoint_hours` rows added — the live Open/Closed flag is
  used as the sole gate for now; a backstop can be added later if a
  stale-data failure mode is observed (same reasoning as IAH/PDX at launch).
- **Found during testing:** `slcairport.com`'s TLS certificate genuinely
  expired 2026-07-21 05:20 GMT on a subset of their load-balanced edge nodes
  — roughly 1 in 5 requests hits the stale node and fails with
  `SEC_E_CERT_EXPIRED`, the rest succeed normally against a renewed cert.
  This is a site-side infrastructure issue, not a scraper bug — no special
  handling was added since `scrape_data_automate.R`'s existing per-function
  try/retry pass already covers a single transient failure.
- No orchestrator wiring needed (auto-discovered by the `*_wait_times.R`
  glob); no `app.R` changes needed (airport dropdown derives from the DB).
- Verified via a scratchpad dry-run of the real sourced script (`dbAppendTable`
  stubbed to print) against the live endpoint: 2 rows, correct checkpoint
  names, correct duplicated wait values, correct Denver-local timestamps.

### New Scraper — DTW (Detroit Metropolitan)
- Added `02_Scripts/DTW_wait_times.R`, a brand-new airport (no prior scraper
  or `airport_checkpoint_hours` rows existed). Endpoint found via browser
  DevTools: `GET https://proxy.metroairport.com/SkyFiiTSAProxy.ashx`, plain
  JSON, correctly labeled `content-type: application/json` (no `check_type`
  override needed). No query params or auth required.
- Response is `[{"Name":"Evans","WaitTime":21},{"Name":"McNamara","WaitTime":5}]`
  — one wait-time reading per terminal/checkpoint, no live open/closed flag,
  no separate PreCheck figure. Per user decision, the single reading is
  mirrored into both `wait_time` and `wait_time_pre_check` (same "duplicate
  the only number that exists" convention as SLC). `wait_time_clear` is NA
  (no CLEAR signal). Timezone: `America/Detroit`.
- No `airport_checkpoint_hours` rows added yet (no live open/closed signal to
  gate against) — added to `todo_list.txt` to populate once enough live data
  has accumulated to confirm checkpoint hours from metroairport.com's own
  posted hours (same deferred pattern as BOS).
- No orchestrator wiring needed (auto-discovered by the `*_wait_times.R`
  glob, built under a dev filename and renamed only after a passing live
  test); no `app.R` changes needed (airport dropdown derives from the DB).
- Verified via a live run of the sourced script against the real Quack
  connection and endpoint: 2 rows appended, correct checkpoint names (`Evans`,
  `McNamara`), correctly mirrored wait values, correct Detroit-local
  timestamps — confirmed via `SELECT * FROM tsa_wait_times WHERE airport =
  'DTW' ORDER BY datetime DESC LIMIT 5`.
- Also added a `todo_list.txt` item flagging `DEN_wait_times.R` as the one
  remaining active scraper still on legacy `httr` (all others, including
  DTW, use `httr2`) — refactor queued as low priority, not done this session.

### New Scraper — SFO (San Francisco International)
- Added `02_Scripts/SFO_wait_times.R`, a brand-new airport (no prior scraper
  or `airport_checkpoint_hours` rows existed). Todo note guessed it might be
  similar to ATL's JS-rendered page, but a raw fetch (`curl` with a browser
  UA) confirmed `flysfo.com/passengers/flight-info/security-wait-times` is
  static, server-rendered HTML — closer to LAX's pattern. Table
  (`table.flysfo-checkpoints-table`) has real `<thead>`/`<th>` headers
  (Checkpoint / General / TSA PreCheck), so General and PreCheck are already
  separate `<td>`s per row — simpler than LAX, no long-to-wide pivot needed.
- 6 checkpoints (A, B, B - Mezzanine Level, D, F, G). No CLEAR lane, no
  priority lane. `readr::parse_number()` treats "Not Available" as the
  closed/no-data sentinel. Timezone: `America/Los_Angeles`.
- Added all 6 `airport_checkpoint_hours` rows immediately (unlike SLC/DTW's
  deferred approach) since the user supplied concrete hours from SFO's own
  site. Source data gives one open/close window per checkpoint, not split by
  lane — `open_time_prechk`/`close_time_prechk` set to match
  `open_time_gen`/`close_time_gen` as a judgment call (same convention as
  MCO), not a verified split-hours finding.
- No orchestrator wiring needed (auto-discovered by the `*_wait_times.R`
  glob, built under a dev filename and renamed only after a passing live
  test); no `app.R` changes needed (airport dropdown derives from the DB).
- Verified via a live run of the sourced script against the real Quack
  connection: 6 rows appended, correct checkpoint names matching the live
  page, correct NA handling, correct Pacific-local timestamps — confirmed via
  `SELECT * FROM tsa_wait_times WHERE airport = 'SFO' ORDER BY datetime DESC
  LIMIT 10`.

### Housekeeping — Removed Stale S3 TODO Comment in xx_build_summary_DB.R
- Removed `# TODO: replace bucket name and key path before deploying.` above the
  S3 push block. The bucket (`flyasap-app-data`) and key (`tsa_app_summ.parquet`)
  are the real, already-deployed values — the comment was stale from before launch.

## 2026-07-18

### Ops — 2026-07-17 Scraper Outage Root Cause + Fast-Detection Watchdog
- The 7/18 2:18 AM `xx_validate_scrape.R` alert flagged 16 of ~17 airports at
  30-39% of their 7-day baseline row count for 2026-07-17. The near-identical
  drop percentage across nearly every airport was the tell that this was one
  shared systemic outage, not per-scraper bugs.
- Root cause, confirmed via `runlog.txt` and the Windows
  `Microsoft-Windows-TaskScheduler/Operational` event log: `tsa_app_scraper`'s
  stored Task Scheduler credential (logon type "Password") failed to
  authenticate (`LogonUserExEx` / `ERROR_LOGON_FAILURE`, 0x8007052E) on every
  5-minute attempt from 6:40 AM to 10:40 PM (192 consecutive failures), then
  self-recovered with no visible remediating event. The R script never
  launched — not a scraper code bug, not a reboot/sleep (no such system events
  in that window), and not related to intermittent gaming sessions that day
  (ruled out — those were sporadic, the failure was continuous).
- Immediate fix: re-saved the stored password for `tsa_app_scraper` and
  `tsa_app_quack_server` to clear the stale/corrupted credential.
- Added `02_Scripts/xx_watchdog_check.R`, scheduled as `tsa_app_watchdog` every
  30 minutes: checks `runlog.txt` for a recent scraper "Start Run" and pings
  the Quack server for liveness, sending an immediate `blastula` email alert
  (reusing the existing SMTP setup) if either looks stalled. Logs to new
  `runlog_watchdog.txt`. Cuts detection time for a recurrence of this failure
  mode from ~20 hours (next nightly validation run) down to under an hour.
- Also nulled a single MIA checkpoint-8 implausible `wait_time` value (130 min
  at 2026-07-17 08:05:09, the checkpoint's first reading after opening —
  same opening-spike artifact pattern as the prior MIA checkpoint-8 fix).
  Quack's remote ATTACH only supports SELECT/INSERT, not UPDATE, so this
  required a direct (non-Quack) write: stopped `tsa_app_quack_server` in the
  safe post-cycle window, wrote directly against
  `01_Data/tsa_app.duckdb`, verified, and restarted immediately — confirmed
  clean with the next scraper cycle completing successfully.

## 2026-07-16

### App — LAX Partial-Coverage UI Banner
- Closed the `todo_list.txt` "LAX coverage note in app UI" item. flylax.com/wait-times
  only publishes live wait times for the TBIT (International) checkpoint, even though
  LAX has its own security checkpoint at nearly every terminal — without a note, the
  app's checkpoint list (TBIT-only) reads as "LAX has one checkpoint" rather than "we
  only have live data for one of LAX's checkpoints."
- Added `airport_coverage_notes` (`03_App/tsa_wait_time_app/app.R`), a named-vector
  lookup keyed by IATA code, built once at startup alongside the existing
  `checkpoints_by_airport` lookup. A `renderUI` reactive on `input$select_airport`
  shows a small teal-accented banner (`.asap-coverage-note` CSS class, styled with the
  app's existing navy/teal palette) between the Airport and Checkpoint dropdowns
  whenever the selected airport has an entry; disappears otherwise.
- Deliberately kept as a static in-app UI constant rather than a DB column/table — this
  is a fact about data coverage, not scraped checkpoint data, so it doesn't belong in
  `airport_checkpoint_hours` or the summary parquet pipeline. Adding/removing an
  airport's note is a one-line edit to the named vector, no other code changes needed.
- Verified locally (`Rscript -e "shiny::runApp(...)"`, browser-driven): LAX shows the
  banner and auto-selects TBIT; JFK (and other airports without an entry) shows no
  banner, with charts and checkpoint list rendering normally.

### Data — CLT Checkpoint Rename (Historical "Checkpoint 1" → "Checkpoint 2")
- Closed the `todo_list.txt` "CLT checkpoint rename" item. Historical rows
  from the old (frozen) `checkpoint-queues/current` endpoint stored
  `"Checkpoint 1"` for what is physically Checkpoint 2 on CLT's site — see
  CHANGELOG 2026-07-03 and
  `transcripts/clt-checkpoint-names-and-wait-times-mismatch-api.md` for the
  full diagnosis. The 2026-07-03 scraper rebuild writes correct names going
  forward; this entry canonicalizes the historical rows.
- Confirmed via Quack read client that `checkpoint = 'Checkpoint 1'` held two
  disjoint eras with a clean 14-month gap between them: 36,245 rows from
  `2024-11-27 15:14:51` to `2025-04-19 04:55:34` (old endpoint, mislabeled)
  and a separate post-2026-07-03 block (correctly labeled by the new
  scraper). No rows existed in the gap, so `date < '2026-07-03'` was a safe,
  unambiguous boundary.
- Stopped the `tsa_app_quack_server` scheduled task, direct-connected, and
  ran: `UPDATE tsa_wait_times SET checkpoint = 'Checkpoint 2' WHERE airport =
  'CLT' AND checkpoint = 'Checkpoint 1' AND date < '2026-07-03';` — matched
  and updated exactly 36,245 rows, verified against a same-turn `SELECT`
  before writing. The unscoped `UPDATE` originally sketched in the todo item
  would have also renamed the fresh, correctly-labeled post-2026-07-03 rows —
  the date filter was required to avoid that.
- Restarted `tsa_app_quack_server`, manually re-ran `xx_build_summary_DB.R`
  to rebuild `tsa_app_summ.parquet` and push to S3 immediately rather than
  waiting for the 2 AM nightly job (52,066 rows aggregated).
- CLT's `Checkpoint 2` series now spans a continuous history from
  `2024-11-27` to present; `Checkpoint 1` correctly reflects only the new
  scraper's July 2026-onward data; `Checkpoint 3` was already correctly
  labeled across both eras and untouched.

### Data Update — EWR General/CLEAR/PreCheck Hours Refreshed from User Research
- Closed the `todo_list.txt` "EWR General Hours Still Unverified" item: user
  personally researched current EWR hours (Newark Airport Twitter for General
  open/close, CLEAR+ site listings for CLEAR, airport-published TSA PreCheck
  hours) for all 5 EWR checkpoints (Terminal A, Terminal B 40-49/51-57/60-68,
  Terminal C).
- Pulled a 90-day hourly NA-rate/mean-wait profile from `tsa_wait_times` via
  Quack before writing, per project convention: confirmed Terminal A/C's
  Twitter-sourced ~12AM general close is consistent with the data (near-zero
  but real traffic through 22:00-02:00, small NA blips at Terminal C right at
  midnight). For Terminal B (all 3 splits), the data showed **zero NA readings
  at any hour across 90 days** — real traffic even at 2-4am — so "closes based
  on flight schedule" was resolved as "no fixed close": set to 24hr general
  hours (`00:00`-next-day-`00:00`, the existing JFK T1/SEA convention), not a
  synthesized close time.
- New values: Terminal A/C general 04:00-24:00 (unchanged open, close moved to
  midnight); Terminal A/C PreCheck 06:00-20:00 (was 04:00-20:00); Terminal
  A/B/C CLEAR added for the first time (Terminal A/C 04:30-20:00, Terminal B
  04:30-19:30) — CLEAR hours have a Sun-Fri vs. Sat split the schema can't
  store, so the wider Sun-Fri window was kept for all 7 days (see `todo_list.txt`).
  Terminal B 40-49 PreCheck (04:00-20:00) and 51-57/60-68 (NULL, no PreCheck
  lane) carried forward unchanged — no new PreCheck info was provided for
  Terminal B.
- Written as a plain append-only `INSERT` via the normal Quack client
  connection (`entry_timestamp`-based most-recent-row convention) — no schema
  change, so `tsa_app_quack_server` was never stopped; verified the next 2
  scraper cycles kept writing normally (`tsa_wait_times` row counts advanced)
  throughout.

---

## 2026-07-15 (2)

### Data Fix — EWR `airport_checkpoint_hours` Rows Added for the 3 Split Terminal B Checkpoints
- Closed the gap left by the 2026-07-13 Terminal B scraper fix: `tsa_wait_times`
  had 3 real checkpoints (`Terminal B 40-49`/`51-57`/`60-68`) but
  `airport_checkpoint_hours` still only had one old collapsed `"Terminal B"` row,
  so `xx_build_summary_DB.R`'s exact-name join left all 3 unmatched — silently
  disabling hours-based filtering for each (unmatched lookup = "no restriction").
- Queried live via a read-only Quack client to confirm current state before
  writing: EWR's existing Terminal A/B/C rows, per-checkpoint row counts in
  `tsa_wait_times` (105,099 each, consistent), and PreCheck non-NA rate for the 3
  splits (40-49: 99.5%, 51-57/60-68: 0.0% — confirms only 40-49 has a real
  PreCheck lane).
- Inserted 3 new rows via a normal Quack client `INSERT` (append, no schema
  change — Quack clients can run INSERT, so no need to stop
  `tsa_app_quack_server`): general hours (04:30-19:30) carried forward unchanged
  from the old collapsed row for all 3; PreCheck (04:00-20:00) set only on
  40-49, left NULL on 51-57/60-68; CLEAR left NULL (no CLEAR lane data at EWR).
  Verified with a `SELECT ... WHERE airport='EWR' AND checkpoint LIKE 'Terminal
  B%'` showing all 3 new rows with the newest `entry_timestamp`.
- No code changes required — `xx_build_summary_DB.R`'s join/lookup logic is
  generic and will pick up the new rows on the next nightly build.

## 2026-07-15 (1)

### Data Fix — MIA Checkpoint 8 Implausible Wait-Time Row Nulled
- `xx_validate_scrape.R` Check 4 alerted on a single MIA checkpoint 8 row
  from 2026-07-14 with `wait_time = 141` (ceiling 120). Diagnosed via direct
  Quack query: an isolated single-poll spike (`wait_time = 141`,
  `wait_time_priority = 55`) at 08:05:12, the very first reading after the
  checkpoint transitioned from closed (NA) to open, self-corrected to normal
  (15 min) by the next 5-min poll. No scraper parsing bug found in
  `MIA_wait_times.R`'s `parse_minutes()` — most likely the airport's live
  SITA queue-estimate API returning an inflated value right at the open
  transition, not a scraper defect.
- Nulled `wait_time` and `wait_time_priority` for that one row via a direct
  (non-Quack) write: stopped `tsa_app_quack_server`, verified exact 1-row
  match with a SELECT using the identical `UPDATE` WHERE clause, ran the
  `UPDATE`, verified post-write, restarted the Quack server.
  `wait_time_pre_check`/`wait_time_clear` were already normal (3/3) and
  untouched.
- Found two new Quack-restart gotchas during recovery (stray manual server
  process colliding with `Start-ScheduledTask`'s own launch; `Start-Job`
  processes dying when the launching shell session ends) — logged in memory
  for future Quack server restarts.

## 2026-07-14 (6)

### Refactor — MIA Scraper Migrated from RSelenium/Chromote to JSON API
- Replaced `MIA_wait_times.R`'s RSelenium/Firefox headless-browser scrape of the
  miami-airport.com rendered `ag-grid` table with a plain `httr2` GET against
  `waittime.api.aero/waittime/v2/current/MIA` (`x-apikey`/`Origin`/`Referer`
  headers) — endpoint confirmed via the user-supplied `MIA_in_progress.R` stub.
  Old RSelenium version archived to `02_Scripts/archive/MIA_scrape_v1.R` (first
  archive for MIA).
- The API returns a flat list of 28 checkpoint-lane objects keyed by
  `queueName` (`"<checkpoint> <lane>"`, e.g. `"8 TSA-Pre"`, `"FIS General"`),
  with a live `status` (Open/Closed) flag per lane and a `projectedWaitTime`
  (seconds) plus `projectedMin/MaxWaitMinutes` range. Checkpoint token (bare
  numeric `1`-`10` or `FIS`) and lane set (`General`/`Priority`/`TSA-Pre`/
  `Clear`) reproduce the DB's existing 11-checkpoint convention exactly —
  verified every checkpoint/lane combination present in the API against which
  `tsa_wait_times` columns are historically populated vs. NA for that
  checkpoint.
- Conservative wait parsing: prefer `max(projectedWaitTime / 60,
  projectedMaxWaitMinutes)`, same "never understate the wait" convention as
  DCA/IAH/MCO.
- Primary gate is the API's own live per-lane `status == "Open"` flag.
  Backstop gate is the pre-existing `airport_checkpoint_hours` time-of-day
  check (no corrections needed — data matched DB history), now deduped by
  `slice_max(entry_timestamp)` per checkpoint before use, since checkpoint
  `"2"` carries two rows from a prior same-day hours correction (see
  2026-07-12 entry) and a naive first-row lookup could otherwise pick the
  superseded close time. This backstop, now applied across all checkpoints,
  replaces the old RSelenium-era one-off patch that suppressed stale
  General-lane readings for checkpoints 4 and 10 specifically — the live
  `status` flag is the real protection against that now, same reasoning IAH
  used to retire its Terminal D patch.
- Verified end-to-end: scratchpad dry-run (write disabled, full tibble
  printed) matched an independent same-moment raw JSON fetch exactly across
  all 11 checkpoints; confirmed two consecutive live orchestrator cycles
  (4:10 and 4:15 PM) landed clean rows via a read-only Quack query, zero
  errors.

**JSON-API migration queue status:** SEA, DCA, IAH, PDX, MCO, MIA done — no
further airports currently staged in this series.

## 2026-07-14 (5)

### Refactor — MCO Scraper Migrated from RSelenium/Chromote to JSON API
- Replaced `MCO_wait_times.R`'s RSelenium/Firefox headless-browser scrape of the
  flymco.com rendered page with a plain `httr2` GET against
  `api.goaa.aero/wait-times/checkpoint/MCO` (`api-key`/`api-version`/`Origin`/
  `Referer` headers) — endpoint confirmed via the user-supplied
  `MCO_in_progress.R` stub and a live curl fetch. Old RSelenium version archived
  to `02_Scripts/archive/MCO_scrape_v1.R` (first archive for MCO).
- The API returns one per-lane object per `South|West|East` × `Standard|
  PreCheck` lane, with live `isOpen`/`isDisplayable` flags, `waitSeconds`/
  `minWaitSeconds`/`maxWaitSeconds`, and `attributes.minGate`/`maxGate`.
  Checkpoint naming is derived from each lane's own gate range as `"Gates
  {min} - {max}"` rather than the `Side` label — reproduces the DB's existing
  3-checkpoint convention exactly (`Gates 1 - 59`, `Gates 70 - 129`, `Gates
  C230 - C254`). No CLEAR lane in the payload, `wait_time_clear` stays NA as
  before.
- Conservative wait parsing reused verbatim from `IAH_wait_times.R`: prefer
  `max(waitSeconds, maxWaitSeconds)` over the bare `waitSeconds` value.
- Primary gate is the API's own live per-lane `isOpen`/`isDisplayable` flags.
  Unlike IAH/PDX, this API never populates `openTime`/`closeTime` (null on
  every lane observed), so the pre-existing `airport_checkpoint_hours`
  time-of-day gate (already correct from the 2026-07-12 MCO hours fix, no
  changes needed this time) serves as the sole backstop — no live Quack-server
  restart was required for this migration.
- Verified end-to-end: scratchpad dry-run (write disabled, full tibble
  printed) matched a same-moment raw JSON fetch exactly (6/5, 13/3, 13/4
  minutes across South/West/East General/PreCheck) before promoting the file
  between live orchestrator cycles.

## 2026-07-14 (4)

### Refactor — PDX Scraper Migrated from Chromote to JSON API
- Replaced `PDX_wait_times.R`'s chromote/rvest scrape of the flypdx.com rendered
  page with a plain `httr2` GET against `flypdx.com/TSAWaitTimesRefresh`
  (cache-busting `_` query param, `Referer`/`X-Requested-With` headers) — endpoint
  confirmed via the user-supplied `PDX_in_progress.R` stub. Old chromote version
  archived to `02_Scripts/archive/PDX_scrape_v1.R` (first archive for PDX).
- The API returns one `WaitTimes` entry per `North|South` × `General|Precheck`
  counter plus live per-checkpoint `NorthCheckpointClosed`/`SouthCheckpointClosed`
  booleans and open/close timestamps. `North` maps to `"Security checkpoint for
  gates DE"`, `South` to `"Security checkpoint for gates BC"` — matches the DB's
  existing checkpoint-naming convention exactly. No CLEAR field, `wait_time_clear`
  stays NA as before.
- Primary gate is the API's own live `Closed` booleans per checkpoint; the
  existing `airport_checkpoint_hours` time-of-day backstop gate was kept
  alongside it (unproven reliability of the new flag over time), same reasoning
  as the DCA/IAH migrations.
- Cross-referencing the JSON's live open/close times against `airport_checkpoint_hours`
  found `Security checkpoint for gates BC`'s `close_time_gen` stale (22:00 -> 21:00)
  and `Security checkpoint for gates DE`'s general hours entirely unpopulated
  (added: 03:00 -> 21:30). Corrected via a direct (non-Quack) connection, anchored
  off `open_time_gen`/`open_time_prechk`'s date per the IAH lesson. Required
  stopping/restarting `tsa_app_quack_server`.
- Verified end-to-end: scratchpad dry-run (write disabled) matched the live API
  response exactly for both checkpoints' General/PreCheck values; confirmed live
  in the 1:55 PM orchestrator cycle with correct rows landing for both checkpoints.
- Note: the Quack server restart took longer than the usual single scrape gap
  (a `Start-ScheduledTask` restart attempt silently failed, and a manual Git-Bash
  launch picked up the wrong token per the known `.Renviron`-under-Git-Bash gotcha)
  — caused ~6 missed 5-minute scrape cycles (~1:20-1:50 PM) across all 16 airports
  before the server came back up correctly. No lasting effect once fixed.

## 2026-07-14 (3)

### Refactor — IAH Scraper Migrated from Chromote to JSON API
- Replaced `IAH_wait_times.R`'s chromote/rvest scrape of `fly2houston.com/iah/security/`
  with a plain `httr2` GET against `api.houstonairports.mobi/wait-times/checkpoint/iah`
  (`api-key`/`api-version`/`Origin`/`Referer` headers) — endpoint discovered via browser
  network inspection. Old chromote version archived to `02_Scripts/archive/IAH_scrape_v2.R`
  (v1 was already archived from an earlier iteration).
- The API returns one object per checkpoint-lane with `name` ("IAH Terminal A North
  Standard"), `openTime`/`closeTime`, `isOpen`, `isDisplayable`, `waitSeconds`, and
  `min`/`maxWaitSeconds`. Physical checkpoint = `name` with the trailing
  `Standard`/`PreCheck`/`Premier` token stripped, same 6-checkpoint convention already in
  the DB. `wait_time_clear` remains NA — no CLEAR-specific field exists in the payload.
- The payload also includes an `"Int'l Arrivals Customs Checkpoint"` (FIS/CBP) entry.
  Confirmed via the live rendered page that it was never part of what this scraper
  collects (only the 9 TSA lane-cards render there) — excluded per explicit instruction
  to change *how* the data is fetched, not *what* is fetched.
- Primary gate is now the API's own live per-lane `isOpen`/`isDisplayable` flags; the
  existing `airport_checkpoint_hours` time-of-day backstop gate (scoped to `IAH Terminal
  A South`'s Standard lane, for the known overnight stale-reading issue) was kept
  alongside it, not removed.
- Cross-referencing the JSON's live `openTime`/`closeTime` against both the existing
  `airport_checkpoint_hours` table and the live page's own "Hours:" text found 3 stale
  rows and corrected them via a direct (non-Quack) connection: `IAH Terminal A South`
  `close_time_gen` 00:00 -> 23:00, `IAH Terminal D` `close_time_gen` 20:00 -> 22:30 (was
  incorrectly nulling real evening wait data), `IAH Terminal E` `close_time_prechk` 20:00
  -> 19:30. Required stopping/restarting `tsa_app_quack_server` since Quack clients can't
  run `UPDATE`. A first-pass UPDATE for A South anchored the new close time off the old
  (already midnight-rolled) date instead of `open_time_gen`'s date, producing a one-day-off
  timestamp; caught before restarting the server and corrected with a second UPDATE.
- Terminal D's published hours actually run a split shift 4 of 7 days (see
  `todo_list.txt`) — the single open/close pair can't represent that gap, so the live
  `isOpen`/`isDisplayable` flags (not the hours table) are what protect against it now.
- Verified end-to-end: scratchpad dry-run (write disabled) matched the live page exactly
  across all 9 lane readings; promoted between orchestrator cycles; multiple consecutive
  live cycles (12:25 PM - 12:45 PM) confirmed via Quack with all 6 expected checkpoint
  names and plausible values; `airport_checkpoint_hours` corrections confirmed via
  before/after `SELECT`s and a final Quack read-only check post-restart.

## 2026-07-14 (2)

### Refactor — DCA Scraper Migrated from Chromote to JSON API
- Replaced `DCA_wait_times.R`'s chromote/rvest HTML scrape with a plain `httr2` GET
  against `flyreagan.com/security-wait-times` — discovered via browser network
  inspection of the rendered security-information page (the old file's approach was
  chromote-based; no JSON endpoint had been identified before this session). Old
  chromote version archived to `02_Scripts/archive/DCA_scrape_v2.R` (v1 was already
  archived from an earlier iteration).
- The API returns one flat object per checkpoint (keyed `A`/`B`/`D`, not stable
  airport-side identifiers) with `location`, `gates`, `waittime` (General), `pre`
  (TSA PreCheck), `isDisabled`, and `pre_disabled` — no CLEAR data, and no per-lane
  or per-checkpoint timestamp field (the "Last updated" shown on the rendered page is
  a page-render artifact, not part of the API payload). Checkpoint name is built as
  `str_squish(paste(location, gates))`, which reproduces the existing DB convention
  exactly (`"Terminal 1 ( A Gates)"`, etc.) with no transformation needed.
- Occasionally the API returns a wait-time range (e.g. `"4-7 mins"`) instead of a
  single value. Parsing now extracts every number present and takes the max —
  a conservative choice so a range never understates the wait. Validated live: the
  page showed `"4-7 mins"` for Terminal 2 North during testing and the scraper
  correctly recorded 7.
- Kept the pre-existing `airport_checkpoint_hours` time-of-day gate (forces NA
  outside published hours) in addition to honoring `isDisabled`/`pre_disabled` from
  the API — the original file's gate exists because flyreagan.com doesn't reliably
  clear a stale reading after a checkpoint closes for the night, and that risk isn't
  known to be fully covered by the new API's own disabled flags yet.
- Verified end-to-end: scratchpad dry-run against the live API (write disabled,
  full tibble printed and cross-checked against the rendered page) before promoting
  the file, then confirmed the very next live orchestrator cycle (10:25 AM) picked up
  the renamed file automatically and appended clean rows for all 3 checkpoints with
  no errors, confirmed via a Quack read-only query.

## 2026-07-14

### Fix — Checkpoint Whitespace Normalization (Validator False-Positive + Scraper Hardening)
- Root-caused a scrape validation alert for PDX (2 checkpoints flagged as dropped on
  2026-07-13): a prior formatting fix had changed the stored checkpoint string from an
  embedded literal newline to a plain space. Data collection never actually stopped —
  the validator's day-over-day exact string match just saw it as one checkpoint
  vanishing and a new one appearing.
- Hardened `xx_validate_scrape.R`: checkpoint names are now whitespace-normalized once
  at read time, so a pure scraper formatting change no longer trips a false drop-off
  alert.
- Audited all `*_wait_times.R` scrapers for the same class of risk and added
  whitespace normalization to the 13 that were missing it (all except PDX, which
  already had it, and DFW/PHL, which are immune by construction). Each was verified
  with a live scratchpad dry-run against the real site/API before being applied to
  the production file, then confirmed clean in a full live orchestrator cycle and a
  follow-up DB query (zero rows with embedded/irregular whitespace).

## 2026-07-13 (3)

### New Airport — SEA (Seattle-Tacoma) Scraper Live
- Added `SEA_wait_times.R`. Turned out not to need chromote (contrary to the original
  todo note) — `portseattle.org/api/cwt/wait-times` is a plain JSON API, no auth
  required. General/PreCheck/CLEAR all share one `WaitTimeMinutes` value per
  checkpoint; a lane only gets that value when the API's live `Options` list marks it
  `"Available"`, otherwise NA (matches the rendered page's lane badges 1:1, verified
  in-browser against all 6 checkpoints).
- Populated `airport_checkpoint_hours` for SEA's 6 checkpoints (hours + lane
  capability from Port of Seattle's published checkpoint info); Checkpoint 4 (open 24
  hours) uses the existing midnight-to-midnight convention already used for JFK
  Terminal 1 PreCheck.
- Verified end-to-end: ran the orchestrator manually, confirmed it auto-discovered
  the new `*_wait_times.R` file and wrote real rows to `tsa_wait_times` via Quack.

## 2026-07-13 (2)

### Feature — LGA Terminal A "Not Currently in Use" Status (Spirit Airlines Shutdown)
- Spirit Airlines ceased all operations at 3:00 AM ET on 2026-05-02, vacating LGA's
  Marine Air Terminal (Terminal A) entirely. LGA's live wait-time site stopped listing
  the checkpoint shortly after — the scraper's last real Terminal A row is
  2026-05-04 20:25 (a two-day-stale "1 min" ghost reading before the row disappeared
  from the site). There's no current plan to permanently close the terminal, so this
  needed to be a reversible status flag, not a deletion.
- Added `is_active` (BOOLEAN, default TRUE) to `airport_checkpoint_hours`. Inserted a
  new LGA Terminal A row with `is_active = FALSE`, carrying forward its existing
  general/PreCheck/CLEAR hours unchanged (append-only convention — no UPDATE).
- `xx_build_summary_DB.R`: when a checkpoint's latest `airport_checkpoint_hours` row
  has `is_active = FALSE`, all three wait-time columns are forced to NA for every
  bucket regardless of time-of-day (bypasses the hours-of-day check entirely — this
  is a different situation from a nightly closure). `is_active` is carried through
  into `tsa_wait_time_summ` (constant per airport/checkpoint) so the app can read it
  without a second lookup.
- `app.R`: `build_chart()` now takes a `checkpoint_active` flag and shows
  "This checkpoint is not currently in use." — checked *before* the existing
  `lane_exists_elsewhere` check, since an inactive checkpoint has no data anywhere
  (not just the selected window), which would otherwise trip the "no lane at this
  checkpoint" / "no wait time data" messages instead. Terminal A stays selectable in
  the dropdown rather than disappearing.
- Verified live: ran `xx_build_summary_DB.R` manually, confirmed all 672 LGA Terminal A
  buckets NA with `is_active = FALSE` in the parquet, then ran the app locally and
  confirmed both Standard and PreCheck panels show the new message for Terminal A
  while Terminal B/C render normally with real data (no regression).
- **Reactivation**: when Terminal A returns to service, insert one new
  `airport_checkpoint_hours` row with `is_active = TRUE` — no code change needed.

## 2026-07-13 (1)

### Data Quality — EWR: Data-First Analysis, Terminal B Scraper Bug Found and Fixed, PreCheck Hours Set
- Changed methodology per explicit user direction: instead of the JFK/LGA approach of
  bouncing between site-listed hours, Google-search hours, and scraper data, did EWR
  data-first — pulled a 45-day hourly profile (`pct_na`, `pct_zero`, mean wait) per
  checkpoint/lane via Quack, then sanity-checked the method itself against JFK Terminal
  7 (confirmed open 05:00-23:00) before touching any online source. That calibration
  revealed the method has a real blind spot: JFK T7's PreCheck field is 100% NA at
  *every* hour despite the checkpoint being open (a scraper coverage gap, not a status
  signal), and its genuinely-closed overnight hours (0-4am) still read as 0% NA / 0%
  zero — indistinguishable from a real-but-quiet open period. So the NA/zero-cliff
  method can detect a checkpoint that goes fully silent (worked cleanly for EWR
  Terminal A) but can't distinguish "24hr with low overnight traffic" from "closed but
  still emitting a low baseline reading" for EWR Terminal B/C.
- User then redirected away from `tsa.gov/precheck/schedule` entirely (used for
  JFK/LGA) back to Google search + `04_Assets/tsa_checkpoint_hours.html`, citing it as
  a likely source of the JFK/LGA back-and-forth. Confirmed the html file's existing EWR
  general hours already match the current `airport_checkpoint_hours` DB values exactly
  (both ultimately sourced from the same prior research) — no PreCheck data existed in
  either.
- **Root cause found for a long-standing EWR data quality issue**: newarkairport.com's
  live wait-time table has 4 columns — `Terminal | Gates | General | TSA Pre✓` — with 5
  rows every scrape (Terminal A/All Gates, Terminal B/40-49, Terminal B/51-57, Terminal
  B/60-68, Terminal C/All Gates). `EWR_wait_times.R` was doing `rename(checkpoint =
  Terminal)`, which kept the Terminal column but silently dropped Gates, collapsing all
  3 Terminal B rows into identical `checkpoint = "Terminal B"` values on every single
  scrape since the scraper's inception. This explains both the 3x row-count ratio
  (313,458 EWR Terminal B rows vs 104,494 each for A/C) and the flat 66.7%-NA-at-every-
  hour PreCheck artifact found during the JFK-T7-calibrated sanity check (2 of every 3
  gate groups never carry PreCheck at all — confirmed against the live official page,
  where only 40-49 shows a `TSA Pre✓` value and 51-57/60-68 show `-`).
- Verified the fix was safe before applying: across the full history (104,485 distinct
  scrape timestamps), Terminal B rows came in groups of exactly 3 with zero exceptions,
  in a stable scan order confirmed by running the same query 3 times with identical
  results, and position 1 carried a non-NA PreCheck reading 99.5% of the time (position
  2/3: 0.01-0.02%) — strong confirmation that position 1=40-49, 2=51-57, 3=60-68.
- Stopped `tsa_app_quack_server` (explicit user authorization, "sacrifice a few
  scrapes") and ran a direct `UPDATE ... FROM` keyed on DuckDB's `rowid` plus
  `row_number() OVER (PARTITION BY datetime ORDER BY rowid)` to relabel all 313,458
  historical "Terminal B" rows into `Terminal B 40-49`/`Terminal B 51-57`/`Terminal B
  60-68`. Post-update counts: 104,494 rows each, exactly matching A and C. Fixed
  `EWR_wait_times.R` to capture the Gates column going forward (`checkpoint =
  if_else(Gates == "All Gates", Terminal, paste(Terminal, Gates))`).
- Also found (official newarkairport.com Terminal B page) that the html file's
  existing "Terminal B general hours" (4:30am-7:30pm Sun-Fri / 4:30am-6pm Sat) is
  actually **CLEAR hours for gates 40-49 specifically**, mislabeled as general hours by
  the prior research — left as-is per explicit user instruction not to adjust backend
  data on this task, but noting the mislabel for future reference. An official
  EWRairport X/Twitter post found via search: "TSA security checkpoint hours at
  Terminals A and C offer from 4 AM to 12 [AM], while Terminal B operates based on
  flight schedules" (i.e. no fixed hours for B) — consistent with the data-first
  finding that Terminal B's standard lane never goes to zero/NA at any hour.
- Per explicit user instruction (no further analysis/hedging): inserted new
  `airport_checkpoint_hours` rows for EWR Terminal A/B/C with `open_time_prechk` =
  04:00, `close_time_prechk` = 20:00, carrying forward each checkpoint's existing
  general hours unchanged, `clear` columns left NULL.
- **Known follow-up gap**: `xx_build_summary_DB.R`'s hours-based filtering joins
  `tsa_wait_times.checkpoint` to `airport_checkpoint_hours.checkpoint` by exact name.
  Since `airport_checkpoint_hours` still has only one "Terminal B" row, the 3 newly-
  split checkpoints won't match it — `is_open()` treats an unmatched (NA) lookup as
  unrestricted, so no hours-based filtering applies to any of the 3 EWR Terminal B
  checkpoints until matching rows are added. See `todo_list.txt`.

## 2026-07-12 (6)

### Data Quality — JFK and LGA PreCheck/CLEAR Hours Populated from TSA's Own Schedule Tool
- Discovered `tsa.gov/precheck/schedule` publishes per-checkpoint PreCheck hours for
  JFK and LGA even though neither airport's own site does — walked through every
  time window on a single representative day (Monday) for both airports via
  claude-in-chrome to build each checkpoint's open/close pattern.
- **JFK**: added `open_time_prechk`/`close_time_prechk` for all 5 checkpoints.
  Terminal 4's "Terminal 4 Main Checkpoint" and "Checkpoint 96/Terminal 4 Delta 1"
  are tracked as one `Terminal 4` row in `tsa_wait_times`, so their PreCheck hours
  were reconciled to the general-hours window (04:30-23:00) rather than either raw
  reading. Terminal 1 set to 24hr PreCheck as a judgment call after the schedule
  tool's claimed overnight closures conflicted with its own general hours — see the
  new `todo_list.txt` item for the planned 1-month recheck. `open_time_gen`/
  `close_time_gen` left as-is for all 5 checkpoints (matches
  `04_Assets/tsa_checkpoint_hours.html`, the verified general-hours source).
- **LGA**: added `open_time_prechk`/`close_time_prechk` and `open_time_clear`/
  `close_time_clear` (CLEAR mirrors PreCheck at LGA) for all 3 checkpoints, using a
  4am-8pm default with two exceptions found via the schedule tool: Terminal B opens
  at 3am (confirmed at the exact hour boundary), and Terminal A has no dedicated
  PreCheck listing in the tool at all despite having general hours — defaulted to
  4am-8pm anyway as a judgment call. Both exceptions flagged in `todo_list.txt` for a
  1-month recheck.
- **Real bug found and fixed**: an initial JFK insert used `as.POSIXct(..., tz =
  "America/New_York")`, which the DBI/duckdb write path silently converted to UTC on
  write (this table's `TIMESTAMP` columns are naive local time, not tz-aware) —
  shifted every value +4 hours. Caught before it reached the app, but the bad rows'
  `entry_timestamp` was also shifted forward, meaning `slice_max` would have picked
  the *wrong* row over the corrected fix. Deleted the 5 bad rows via direct
  connection (`epoch(entry_timestamp)::BIGINT` match — plain `epoch()` returns a
  fractional value, so an unqualified integer comparison silently matched nothing on
  the first attempt). Rewrote the write path to construct all datetimes with `tz =
  "UTC"` (a literal copy of the intended wall-clock value, since the column doesn't
  actually store UTC) instead of the airport's real timezone — avoids the driver's
  implicit conversion. LGA's write used this corrected pattern from the start with no
  issue.
- Stopping `tsa_app_quack_server` for the JFK DELETE briefly interrupted two 5-minute
  scraper cycles (9:40pm and 9:45pm) — both simply skipped writing that cycle, no
  data corruption; scraper resumed normally the next cycle. LGA's write needed no
  server restart (append-only INSERT works fine through a Quack client).
- Investigated whether ~21 days of scraped `tsa_wait_times` data could settle JFK
  Terminal 1's overnight-closure question independently of either published source.
  Inconclusive: `wait_time_pre_check` turned out to be non-NA at 100% of readings for
  4 of JFK's 5 checkpoints across every hour of the day regardless of the schedule
  tool's claimed closures, while the 5th checkpoint (Terminal 7) was 0% non-NA at
  every hour including its own confirmed-open hours — the field doesn't reliably
  track true open/closed status, so real usage data was not used to override the
  published schedule for this decision.
- Updated the stale `todo_list.txt` item claiming JFK/EWR/LGA have no official
  checkpoint-hours source — narrowed to EWR only, noting the schedule-tool approach
  to try there next (planned for 2026-07-13).

## 2026-07-12 (5)

### Data Quality — MCO Standard-Screening/CLEAR Hours Populated
- Closed the `todo_list.txt` item "MCO Standard-Screening/CLEAR Hours Unrecorded".
  flymco.com/security/ confirmed standard checkpoints and PreCheck lanes both operate
  4:00 AM – 8:30 PM, and CLEAR is available at the same hours as standard/PreCheck at
  all three checkpoints. Set `open_time_gen`/`close_time_gen` and
  `open_time_clear`/`close_time_clear` to match the existing `prechk` window
  (04:00:00–20:30:00) for all three MCO checkpoints (`Gates 1 - 59`, `Gates 70 - 129`,
  `Gates C230 - C254`) in `airport_checkpoint_hours`. MCO's separate "Reserve" slot
  program (5:00 AM–5:00 PM booking window for 6:30 AM–8:30 PM departures) is a
  reservation system, not a checkpoint operating window, so it was not applied here.
- Update required a direct (non-Quack) connection since Quack clients can't run
  `UPDATE`: stopped `tsa_app_quack_server` after confirming the 7:00 PM scraper run
  finished, ran the `UPDATE` directly, verified before/after via `SELECT`, then
  restarted the task and re-verified through a Quack client read.

## 2026-07-12 (4)

### Data Quality — Checkpoint Hours Re-Verified Against Official Sources
- Closed the `todo_list.txt` item "Data Quality — Checkpoint Hours Need Re-Verification".
  Researched official/authoritative sources for all flagged checkpoints: JFK (Terminal
  1/4/5/7/8), EWR (Terminal A/B/C), LGA (Terminal A/B/C), MIA (checkpoints 2 and 7), DEN
  (East/West Security), ATL (`INT'L MAIN`), IAH (Terminal C South and D), and LAX (TBIT).
  - **JFK, EWR, LGA**: no official airport or terminal-operator page publishes
    checkpoint-level operating hours at all (only live/average wait times) — remain
    unverifiable against a primary source; current DB values left as-is since nothing
    contradicts them and no better source exists.
  - **ATL `INT'L MAIN`, IAH Terminal C South/D, LAX TBIT**: matched the airport's own
    official source (ATL, IAH) or consistent secondary sources (LAX — flylax.com blocks
    non-browser fetches, so still medium-confidence but no longer contradicted). No
    changes needed.
  - **MIA checkpoint 2**: DB had close time 11:45 pm; official
    miami-airport.com/airport-security.asp states 10:45 pm. Corrected (1-hour conflict).
  - **DEN East/West Security**: DB had asymmetric hours (East 3:00a–8:00p, West
    3:30a–1:00a); flydenver.com/security states both checkpoints share identical hours,
    3:00a–1:00a standard / 4:00a–8:45p PreCheck. Corrected both to match.
- **Found and fixed a real bug** in the append-only-history design for
  `airport_checkpoint_hours` while preparing the MIA/DEN corrections: the table's
  `TIMESTAMP_S` columns' date part is only an entry-date anchor with no time-of-day
  meaning, so a same-day correction ties with the row it's meant to replace —
  `xx_build_summary_DB.R`'s "take the most recent row per checkpoint" join had no way
  to break that tie and, verified via a dry-run simulation, would have silently kept
  the *old* (wrong) row. Added a dedicated `entry_timestamp TIMESTAMP` column (real
  write-time, distinct from the schedule's own open/close columns); backfilled existing
  rows to midnight of their anchor date and set new correction rows to
  `CURRENT_TIMESTAMP`, so ranking is now unambiguous. Updated `hours_lookup` in
  `xx_build_summary_DB.R` to dedupe on `entry_timestamp` via `slice_max(..., n = 1,
  with_ties = FALSE)` per `(airport, checkpoint)` instead of the old derived-date
  approach. Verified `slice_max` correctly keeps single-row groups even when
  `entry_timestamp` is NULL (checkpoints with no hours data at all, e.g. all 15 DFW
  checkpoints — `is_open()` already treats NA open/close as "no restriction" either way).
- Schema change and corrective INSERTs required a direct (non-Quack) connection —
  `ALTER TABLE` isn't supported through the Quack remote connection. Stopped
  `tsa_app_quack_server` ~2 minutes after a scheduled scraper run, applied the changes,
  verified row counts (73 → 76) and the dedup logic against real data, then restarted
  the task and confirmed the next scraper run (5:35 PM) wrote successfully with
  `LastTaskResult = 0`.
- **MCO Gates 70-129** standard/CLEAR hours remain genuinely unresolved — flymco.com's
  security page has no gate-specific breakdown, only an airport-wide PreCheck window and
  a blanket CLEAR-availability note. Left open in `todo_list.txt` as it needs a phone
  call or another source, not further web research.
- No forced parquet rebuild needed — `xx_build_summary_DB.R` runs nightly and rebuilds
  from scratch each time, so the corrected hours automatically apply starting with
  tonight's run.

## 2026-07-12 (3)

### Data Quality — Stale Overnight Wait-Time Values Fixed (scraper-level)
- Closed the `todo_list.txt` item "Data Quality — Stale Overnight Wait-Time Values",
  fixing all 5 checkpoints/airports the 2026-07-12 systematic overnight audit flagged as
  showing the same single flat number during their published closed hours, confirmed via
  a fresh 7-day hour-by-hour query against each checkpoint before touching any scraper:
  - **DCA** — all 3 terminals flatlined around 4-5 min for the whole 9pm/11pm–4am closed
    window (confirmed real variation 3-11+ min during open hours). Added an
    `airport_checkpoint_hours` lookup gating `wait_time`/`wait_time_pre_check` per
    checkpoint (three different close times: 9pm/11pm/9pm), same pattern as PHL A-West 1
  - **IAH Terminal A South** — flatlined at 3 min from midnight to its 3:30am open.
    Gated *only* this checkpoint (not IAH-wide): IAH's C South and D terminals are
    separately flagged as possibly having too-conservative researched hours, so an
    airport-wide gate risked nulling real data there instead of stale data
  - **MIA checkpoints 4 and 10** — checkpoint 4 is a genuinely low-traffic checkpoint
    (~0 min nearly all day) with only a brief stale-carryover tail past its 8:15pm close;
    checkpoint 10 flatlined at 3 min for roughly an hour past its 7:15pm close before the
    site itself eventually nulled it. Gated only checkpoints 4 and 10 (not MIA-wide) for
    the same reason as IAH — checkpoints 2 and 7 are separately flagged as possibly
    under-researched hours
  - **MSP T2 Checkpoints 1 and 2** — both held a stale ~5 min reading (the site's own
    minimum display tier) in the hour before their shared 4am open. Gated both against
    their published 4am–10pm window
  - **PHL Terminal A-East and Terminal F** — both flatlined at ~3 min for the entirety of
    their closed hours (confirmed via the live `/phllivereach/metrics` feed's zone IDs),
    while still showing real variation mixed with occasional low (~3 min) readings during
    open hours. Gated only these two zones from the feed, not the other live-feed
    checkpoints (D/E, A-West 2, B, C), which weren't flagged
- Fix shape is uniform across all 5: a per-checkpoint (never airport-wide) lookup against
  `airport_checkpoint_hours`, reducing the stored `TIMESTAMP_S` open/close to
  time-of-day + an overnight-wrap check, nulling the affected wait-time column(s) when
  outside the published window — same pattern established by the PHL A-West 1 fix.
  Verified each gate's open/closed boundary against real data before editing, and
  re-verified the implemented logic against synthetic timestamps (midnight, boundary
  minutes, midday) after editing, before considering any checkpoint done
- Checked `Get-ScheduledTask` state for `tsa_app_scraper` (Ready, not mid-run) before
  editing any of the 4 live scraper scripts (`DCA_wait_times.R`, `IAH_wait_times.R`,
  `MIA_wait_times.R`, `MSP_wait_times.R`, `PHL_wait_times.R`)
- Deliberately did not touch the separate "Checkpoint Hours Need Re-Verification" item
  (JFK, EWR, LGA, MIA 2 & 7, DEN, ATL `INT'L MAIN`, IAH C South & D, LAX) — those need
  hours-table corrections, not scraper-level gates, and weren't part of this pass

## 2026-07-12 (2)

### Data Quality — Checkpoint Hours of Operation Populated + Hours-Based Chart Filtering
- Closed both `todo_list.txt` items "Data Quality — Checkpoint Hours of Operation" and
  "Overnight Wait Time Data — Validity Check" in a single coordinated pass, per the
  project's stated preference to treat checkpoint-hours as one fix across all airports
  rather than airport-by-airport
- `airport_checkpoint_hours` schema: added `open_time_clear`/`close_time_clear`
  (`ALTER TABLE`, run directly against the DB file with the `tsa_app_quack_server`
  scheduled task briefly stopped — Quack clients can't run DDL, confirmed live via
  `Alter not implemented yet` error)
- Populated `airport_checkpoint_hours` for all 14 active airports (66 new rows; PHL's
  7 rows already existed from its own onboarding) via a one-time checkpoint-name
  crosswalk mapping the `04_Assets/tsa_checkpoint_hours.html` research file's display
  names to the actual canonical `tsa_wait_times.checkpoint` strings (e.g. ATL's
  `Domestic — Main` → `DOMESTIC MAIN`, MIA's `Concourse D — Checkpoint 1` → `1`) — a
  one-time documentation exercise, not a pipeline step; new airports are expected to
  write canonical checkpoint names from the start, as PHL/DFW/LAX already do
- Added IAH (13th airport, previously missing entirely from the hours research) and
  researched hours for the three newly-live airports (DFW, PHL[already done], LAX) into
  the HTML asset and the DB table
- **DFW correction**: confirmed via a live fetch of the LocusLabs `dynamic-poi` endpoint
  that it has no hours/schedule fields at all (only live queue state + `isClosed` flags)
  — the HTML file's prior recommendation to "pull hours from the DFW API" was checked
  and isn't possible. DFW's 15 checkpoints are intentionally left NULL in
  `airport_checkpoint_hours`; its scraper already nulls `wait_time` in real time via
  `isClosed`/`isTemporarilyClosed`, so no static table is needed there
- Two pre-existing checkpoint-name data-hygiene bugs fixed so they don't silently break
  the new hours join: `DCA_wait_times.R` now drops rows with a blank checkpoint name
  (a rare divider-row artifact); `PDX_wait_times.R` now collapses the embedded `\n`
  that `html_text2()` was leaving in `.checkpoint-name` (from a `<br>` in the source
  markup) into a single space
- `xx_build_summary_DB.R`: added an hours-based filter before aggregation — each raw
  row's `wait_time`/`wait_time_pre_check`/`wait_time_clear` is nulled individually if
  local time-of-day falls outside that lane's `airport_checkpoint_hours` window
  (open/close reduced to time-of-day + an overnight-wrap flag, since the table's
  `TIMESTAMP_S` date part is just an entry-date anchor, not meaningful for comparison).
  **NULL open/close on a checkpoint/lane means "no known restriction" and is never
  filtered** — this is what makes DFW and MCO's missing-standard-hours rows behave
  correctly with no special-casing
- `app.R` `build_chart()`: bars for closed time slots are now `na.rm`-dropped (no bar,
  not a zero bar); when the entire selected ±1hr window is closed, the chart now shows
  "This checkpoint is not open during this time window" instead of the previous generic
  "no data" message — a `lane_exists_elsewhere` check (does this lane have data
  *anywhere* for this checkpoint, not just this window) keeps that message from being
  shown for checkpoints that simply have no PreCheck/CLEAR lane at all, which still get
  their prior "No TSA Pre✓/CLEAR lane" message. Verified live in-browser: ATL
  `DOMESTIC NORTH` (closed 9pm–4am) at 2:00 AM Sunday correctly renders the new message
- `PHL_wait_times.R`'s hardcoded 3:00pm–5:30pm clock gate for Terminal A-West 1 (added
  when the hours table didn't exist yet) replaced with a live lookup against
  `airport_checkpoint_hours` — verified the new logic reproduces the old hardcoded
  window exactly (open at 3:30pm/5:29pm, closed at 2pm/5:31pm/8pm) before deploying
- Ran the updated nightly build once live (ahead of its normal 2 AM schedule, with the
  user's confirmation) — 39,611 rows aggregated and pushed to S3 successfully

### Data Quality — Systematic Overnight Validity Audit
- Ran a 7-day audit joining every airport/checkpoint's raw scraped data against its new
  operating hours to check for non-null `wait_time` during known-closed windows —
  surfaced two genuinely distinct problems that had been bundled under one todo item:
  - **Real stale-cache bugs** (the exact same single number every time during closed
    hours, matching the pattern PHL's A-West 1 had before its own fix): DCA (all 3
    terminals, flat at 4 min), IAH Terminal A South (flat at 3), MIA checkpoints 4 and
    10 (flat at 0 and 3), MSP T2 Checkpoints 1 and 2 (flat at 5), PHL Terminal A-East
    and Terminal F (flat at 3) — these need scraper-level investigation, filed as a new
    todo item rather than fixed in this pass
  - **Hours data that's likely too conservative, not a scraper bug** — real, varying
    wait times (10–30+ minute swings, not a repeated number) during "closed" hours at
    JFK (all 5 terminals), EWR (all 3), LGA, MIA (checkpoints 2 and 7), DEN, ATL
    `INT'L MAIN`, IAH (C South and D), and LAX — mostly the airports the original
    research already flagged as medium-confidence/secondary-source estimates. This
    suggests those checkpoints are genuinely open later than researched, not that the
    scrapers are malfunctioning — filed as a separate todo item to re-verify hours
    rather than conflating it with the stale-cache bugs above
  - A hand-verified 3-checkpoint spot check earlier in this session (ATL `DOMESTIC
    NORTH`, DEN `East Security`, MIA checkpoint `9`) had already suggested the
    2026-07-12 UTC/local timezone fix (see below) resolved most of the "every airport
    shows overnight activity" symptom; this systematic audit confirms that theory for
    the majority of checkpoints while isolating the genuine remaining exceptions above

---

## 2026-07-12

### Data Quality Fix — Charts Now Show Airport-Local Time, Not UTC
- Root-caused the open todo item flagging that `tsa_wait_times.time` (`TIMESTAMP_S`,
  a naive/non-timezone-aware DuckDB column type) silently stores a UTC instant on
  write, not the airport-local wall clock each scraper builds it as — the DuckDB R
  driver drops the `tzone` attribute from a tz-aware `POSIXct` when writing into a
  naive timestamp column via `dbAppendTable`, with no explicit conversion code
  anywhere doing this
- Neither `xx_build_summary_DB.R` (nightly parquet build) nor `app.R` (`filtered_data()`)
  did any timezone conversion before this fix — both treated the raw `time` value as
  if it were already airport-local, so every airport's chart was shifted by that
  airport's UTC offset (varying with DST); e.g. ATL's Sunday `DOMESTIC LOWER NORTH`
  peak wait time appeared at noon-2pm instead of the true 7:30-9:00am rush
- No backfill/UPDATE of historical `tsa_wait_times` data was needed: R's `POSIXct`
  always stores seconds-since-epoch-UTC internally regardless of the `tzone` label
  used to construct it, and `floor_date(unit = "minute")` is timezone-invariant, so
  every scraper's `time` column has always held a genuinely correct UTC instant —
  confirmed via live-DB query (`attr(result$time, "tzone")` returns `"UTC"`) and via
  a value-level before/after comparison showing the peak wait-time bucket shift into
  a plausible daytime window
- Fix is a single change in `xx_build_summary_DB.R`: force-tag `time` as UTC, then
  `group_by(timezone) |> with_tz(time, tzone = first(timezone))` to convert each
  row to its true airport-local wall clock (grouped by timezone since a single
  `POSIXct` vector can only carry one `tzone` attribute at a time) before deriving
  `bucket_time`/`weekday` for the parquet — `app.R` needed no changes, since it
  already just compares `bucket_time` at face value
- Verified DST-correctness (not just a fixed-offset shift) across the 2025-03-09
  spring-forward transition for both an Eastern-time airport (ATL: -5 → -4) and a
  Pacific-time airport (PDX: -8 → -7) — `with_tz()` against an Olson/IANA zone name
  (e.g. `"America/New_York"`) automatically applies the correct historical DST rule
  for any date, so this fix is retroactively correct back to whenever each airport's
  scraping began, with no DST-boundary-specific code required
- CLT/JFK's separate, pre-existing bug where `datetime`/`date` are built from a
  fixed-offset `'EST'` literal (no DST) was confirmed to never touch `time`/`timezone`
  (both correctly use `America/New_York`), so it did not taint this fix; still an
  open cleanup item for a future pass
- Debugging/verification queries archived at `02_Scripts/archive/xx_utc_local_time_fix_verification.R`

### Infra Fix — EC2 S3 Pull Cron Replaced with Timezone-Aware systemd Timer
- Root-caused why DFW/PHL/LAX (and by extension every airport, every night)
  consistently appeared in the app a full day later than the overnight build
  actually produced fresh data: the EC2 crontab entry (`CRON_TZ=America/New_York`
  + `0 3 * * * aws s3 cp ... && systemctl restart shiny-server`) was silently
  ignoring `CRON_TZ` and firing at 03:00 UTC (server's system time) instead of
  03:00 America/New_York (07:00/08:00 UTC depending on DST) — i.e. ~4 hours
  *before* the Windows-side 2:03 AM ET nightly build had even run, so the pull
  always grabbed the previous night's parquet from S3
- Confirmed via `aws s3api head-object` (S3 object `LastModified` matched the
  correct/current nightly build time) vs. the downloaded file's mtime on EC2
  (matched the *prior* night's build) — proved the push (`paws::s3()` in
  `xx_build_summary_DB.R`) was working correctly and the bug was entirely in
  the EC2-side pull scheduling, not the Windows-side build/push
- Replaced the crontab entry with `tsa-parquet-pull.service` +
  `tsa-parquet-pull.timer` (systemd), using `OnCalendar=*-*-* 03:00:00
  America/New_York` — note the timezone is a *trailing* field per
  `systemd.time(7)`, not a prefix; systemd 255 on this box supports
  timezone-qualified `OnCalendar=` natively (added in systemd v239), so DST
  transitions are now handled automatically with no manual re-tuning twice a
  year
- Old `crontab -e` entry removed entirely; verified via
  `systemctl list-timers` that `NEXT` correctly resolved to 07:00 UTC (3 AM
  EDT) for the current DST period
- Gotcha for future debugging: `aws s3 cp` on this box stamps the downloaded
  file's local mtime to match the **S3 object's own `LastModified`**, not the
  wall-clock download time — don't use local mtime alone to judge whether a
  manual pull test actually ran; compare file size/`ETag` against
  `head-object` instead

### Housekeeping
- Fixed `zz_delete_temp_files.R`: `n_success`/`n_fail` reporting was broken
  because `unlink()` returns a single 0/1 result for the whole call, not a
  per-file vector like `file.remove()` does — `sum(results == 0)` was
  checking one scalar, not counting actual deletions, so `n_success` always
  printed 0
- Fix: capture the total file count before deleting, then after `unlink()`
  check `file.exists()` on the original list to count real failures
  (still-locked files), and derive `n_success` by subtraction
- Verified against the live temp folder: 500 items deleted, 3 failed
  (locked by an active Chrome/scraper process)

## 2026-07-11

### New Airport — LAX Live and Verified
- New `LAX_wait_times.R` (function `scrape_tsa_data_lax`), auto-discovered by
  `scrape_data_automate.R`'s `_wait_times.R` glob — no orchestrator changes
  needed
- Confirmed via claude-in-chrome that `flylax.com/wait-times` is genuinely
  static, server-rendered HTML (a raw `fetch()` with no JS execution already
  returns the populated table; no API/XHR call backs it) — `rvest::read_html()`
  is sufficient, no chromote required, as originally scoped in `todo_list.txt`
- Parses `table.wait-time-table`'s `<tbody>` rows directly rather than via
  `rvest::html_table()` — the table's `<thead>` has a merged "Security Wait
  Times" title row above the real column-header row, which breaks
  `html_table()`'s header detection and also picks up the `<tfoot>` "Data
  Last Updated" row as a phantom data row
- Only 2 rows currently published, both `TBIT` (General Boarding, TSA
  PreCheck) — despite LAX physically having its own security checkpoint at
  nearly every terminal (1–8, T8 sharing T7's), flylax.com's own site does not
  surface live wait data for those terminals on this page. Parser doesn't
  hardcode "TBIT" as the only possible checkpoint — it reshapes whatever rows
  are present, so it won't need changes if LAX adds more terminals to the
  page later
- Guard added: errors if any row's Boarding Type text doesn't map to
  `wait_time`/`wait_time_pre_check`, matching the schema-change guard pattern
  used in CLT/DFW/PHL
- Investigated an apparent ~3 hour discrepancy between flylax.com's wait time
  and news.delta.com/airport-wait-times' displayed LAX wait time — not a data
  quality issue: Delta's page shows a single site-wide "Last updated"
  timestamp (Eastern time, Delta/Atlanta) rather than a per-airport one, and
  the gap lines up exactly with the ET/PT offset. Both sources reflect
  essentially the same moment, just labeled in different timezones
- Live production write confirmed: `scrape_tsa_data_lax()` validated
  end-to-end against `01_Data/tsa_app_test.duckdb` (production `tsa_app.duckdb`
  was unavailable for direct testing — held open by the live Quack server
  process, as expected); 1 row inserted for `airport = 'LAX'`, checkpoint
  `TBIT`, matching schema/types of existing CLT/DFW/PHL rows; test rows
  deleted from the test DB afterward
- Follow-ups filed in `todo_list.txt`: an app-UI note that LAX only publishes
  TBIT wait times (not "LAX has one checkpoint total"), and a lower-priority
  research item to scope the TSA's own Android/mobile wait-times app as a
  potential backup data source for airports with partial official-site
  coverage

## 2026-07-10

### New Airport — DFW Live and Verified
- Replaced the drafted-but-blocked `DFW_in_progress.R` with a working
  `DFW_wait_times.R` (function `scrape_tsa_data_dfw`), auto-discovered by
  `scrape_data_automate.R`'s `_wait_times.R` glob — no orchestrator changes
  needed
- New endpoint: `marketplace.locuslabs.com/venueId/dfw/dynamic-poi`
  (`Origin`/`Referer`/`x-account-id` headers), replacing the old draft's
  non-working `rest.locuslabs.com/.../get-all-dynamic-pois/` URL and its
  incorrect `upperBoundSeconds / 60` field assumption — the real feed
  already reports wait time in minutes
- Filters checkpoint POIs dynamically by `category == "security.checkpoint"`
  instead of a hardcoded POI ID list; the old draft's 24-ID list was already
  stale (missing 4 newer TSA PreCheck POIs added since it was written)
- Maps LocusLabs' `queue.queueSubtype` (`general`/`tsapre`/`priority`) onto
  `wait_time`/`wait_time_pre_check`/`wait_time_priority` — DFW is the first
  airport in the app to populate `wait_time_priority` with real data
  (DFW's "Priority" lane, distinct from TSA PreCheck)
  and nulls out wait time for any POI with `isClosed`/`isTemporarilyClosed`
  true
- Verified against the live `dfwairport.com/security/` page via
  claude-in-chrome: confirmed the JSON endpoint is the same underlying
  LocusLabs data source the site renders, not a mismatched field — apparent
  drift on busy checkpoints is ordinary 5-minute-poll sampling noise
  (consistent with every other airport in this app), not a scraper bug
- Live production write confirmed: 15 checkpoint rows inserted for `airport
  = 'DFW'` via `dbAppendTable` through the Quack client connection

### Data Quality — LGA Mislabeled as JFK (FIXED)
- Root cause found for the "LGA stale timestamp" issue flagged during the
  2026-07-09 Quack cutover verification: not a scraper failure, but a
  copy-paste bug. Two distinct phases:
  - **2026-05-04 → 2026-05-13**: LGA's website changed its checkpoint table
    markup; `LGA_wait_times.R`'s old CSS selector degraded (Terminal A
    stopped 05-04, Terminal B/C stopped 05-13) — a genuine data gap, nothing
    to backfill
  - **2026-06-10 → 2026-07-10**: commit `a4657e8` fixed the scraper for the
    new 2026 website by copy-pasting `JFK_wait_times.R`'s transform block,
    including the literal `airport = 'JFK'`; a same-day follow-up
    (`6779fb2`) renamed the local variable `JFK_data` → `LGA_data` but
    missed the `airport` literal. Every LGA scrape since then ran
    successfully but wrote its rows to `tsa_wait_times` under `airport =
    'JFK'` instead of `'LGA'` — also meant the JFK checkpoint chart in the
    live app was showing 7 checkpoints instead of 5, 2 of which were
    actually LGA data
- Fixed the one-line bug in `LGA_wait_times.R` (`airport = 'JFK'` →
  `airport = 'LGA'`)
- Backfilled 16,388 mislabeled rows in production
  (`UPDATE tsa_wait_times SET airport = 'LGA' WHERE airport = 'JFK' AND
  checkpoint IN ('Terminal B', 'Terminal C') AND datetime >= TIMESTAMP
  '2026-06-10 22:01:15'`), run directly against `con_write` inside the
  Quack server process (Quack clients can't run `UPDATE`) — required a
  brief stop/restart of the `tsa_app_quack_server` task
- Re-ran `xx_build_summary_DB.R` to rebuild `tsa_app_summ.duckdb` /
  `tsa_app_summ.parquet` from the corrected data and pushed to S3

### New Airport — PHL Live and Verified
- New `PHL_wait_times.R` (function `scrape_tsa_data_phl`), auto-discovered by
  `scrape_data_automate.R`'s `_wait_times.R` glob — no orchestrator changes
  needed
- Combines two sources per scrape: a plain JSON GET against
  `phl.org/phllivereach/metrics` (no auth/headers required, unlike CLT/DFW)
  for 6 of 7 checkpoints, plus a static `rvest::read_html()` scrape of the
  `checkpoint-hours` page for Terminal A-West 1, whose wait value is
  manually-maintained static markup with no live feed at all
- Zone ID → checkpoint/lane-type mapping (`3971`/`4126` → Terminal D/E,
  `4368`/`4386` → Terminal A-East, `4377` → Terminal A-West 2, `5047` →
  Terminal B, `5052` → Terminal C, `5068` → Terminal F) sourced directly from
  `wait-api.js`'s own hardcoded `if/else` chain and its accompanying
  `//DE-Precheck: 4126` etc. comment block — verified live against the
  current file at `phl.org/modules/custom/phl_wait_api/js/wait-api.js`, not
  inferred; the feed carries ~14 additional unrelated zone IDs, ignored by
  design. Terminal C's span is misleadingly named `cGen` in the JS but maps
  to `wait_time_pre_check` (Terminal C is PreCheck-only, per the page's own
  text) based on its actual HTML label, not the variable name
- Guard added: errors if any of the 8 expected zone IDs go missing from the
  metrics response (PHL retiring/renaming a zone), rather than erroring on
  the ~14 unmapped extras, which are expected noise
- Terminal A-West 1 gated on a hardcoded 3:00pm–5:30pm clock check (its own
  operating hours) since `wait-api.js` never nulls that value itself outside
  those hours — flagged in `todo_list.txt` to replace with a lookup against
  `airport_checkpoint_hours` once the coordinated hours-of-operation fix
  lands, so no scraper needs a hardcoded window
- Checkpoints written in alphabetical order (`dplyr::arrange(checkpoint)`),
  matching the sort convention used across the project's other scraper
  scripts
- Populated `airport_checkpoint_hours` for PHL's 7 checkpoints from
  `wait-api.js`'s `tHours`/`tAepre`/`tDEpre` objects (cross-checked against
  the page's displayed hours text). First-ever population of this
  previously-empty table — established the convention that the `TIMESTAMP_S`
  date part is the entry date, not a dummy anchor, so future hours changes
  get a new dated row instead of an in-place update, preserving history
- Live production write confirmed: 7 checkpoint rows inserted for `airport =
  'PHL'` via `dbAppendTable`, and 7 rows inserted into
  `airport_checkpoint_hours`, both through the Quack client connection

## 2026-07-09

### Infrastructure — Quack Concurrent DB Access Test (PASSED)
- Goal: eliminate the 4-minute dev windows caused by DuckDB's exclusive
  read-write file lock, which blocks even read-only connections from other
  processes while the scrape orchestrator holds `con_write` open
- Built a standalone test against a throwaway copy of the DB
  (`01_Data/tsa_app_quack_test.duckdb`): `zz_test_duckdb_quack.R` runs the
  Quack server, `xx_test_orchestrator_quack.R` runs 3 lightweight airport
  scrapers (DEN, MSP, CLT — chosen to avoid chromote/RSelenium browser
  overhead) as Quack clients, `xx_test_quack_reader_queries.R` runs
  concurrent reads from a separate session
- Root cause found and fixed along the way: local `duckdb` R package was
  serving DuckDB engine v1.4.3; Quack requires 1.5.3+ (shipped via the core
  extension repository). Updated to current CRAN release (1.5.4.2, engine
  v1.5.4) via `remove.packages("duckdb"); install.packages("duckdb")`
- Result: dry run (write-only) and full concurrency run both completed
  clean — reads returned live rows via `ATTACH 'quack:localhost' AS
  remote_db` while the orchestrator was actively writing, no lock errors
- Not yet rolled out to production `tsa_app.duckdb` or the 12 real airport
  scripts — see `00_Readme/todo_list.txt` for the scoped follow-up work

### Infrastructure — Quack Rolled Out to Production (COMPLETE)
- Confirmed `USE remote_db;` after `ATTACH` makes unqualified table names
  resolve automatically — only `zz_database.R`, `scrape_data_automate.R`,
  `xx_build_summary_DB.R`, and `xx_validate_scrape.R` needed connection-block
  changes; all 12 airport scraper scripts and the build-summary/validate
  query lines were untouched
- `zz_database.R` converted into the persistent Quack server: holds
  `01_Data/tsa_app.duckdb` open, calls `quack_serve()`, and ends in a
  `repeat { Sys.sleep(30) }` keep-alive instead of disconnecting; one-time
  `CREATE TABLE` statements commented out as historical documentation
- Switched all three Task Scheduler jobs (`tsa_app_scraper`,
  `tsa_app_nightly_summary_build`, `tsa_app_scraper_validate`) to run under
  R-4.5.1 instead of R-4.4.3, since R-4.4.3's `duckdb` package (v1.3.2) was
  below Quack's 1.5.3 engine floor; confirmed R-4.5.1 already had every
  package the scraper needs (including RSelenium/chromote) before switching
- Created a new `tsa_app_quack_server` Task Scheduler job for `zz_database.R`
  (Password logon type — "run whether user is logged on or not" — restart
  3x/5min, `ExecutionTimeLimit` unlimited, `DisallowHardTerminate` set)
- Cutover: paused `tsa_app_scraper`, started the Quack server against the
  real database, manually verified a clean write cycle (all 12 airports)
  and a concurrent read against live data, then re-enabled the scraper —
  confirmed working on its regular 5-minute schedule afterward
- Gotchas hit during rollout (see also `DEVELOPMENT.md` if updated):
  Task Scheduler actions need an explicit `WorkingDirectory` or `here::here()`
  resolves against the wrong folder; `Set-ScheduledTask` with only `-Action`
  silently drops other settings objects — always re-supply the full settings
  set; a task registered with "Interactive" logon type gets killed ~30s after
  a manual `Start-ScheduledTask` — needs "Password" logon type to run stably
  the same way the other three jobs do; Git Bash's overridden `HOME` means
  any script run from a Bash shell won't find `.Renviron` in
  `Documents/` and silently falls back to a default token — use PowerShell
  (or native Windows launch) for anything that needs the real
  `DUCKDB_QUACK_TOKEN`
- One live incident during the session: a draft edit was briefly applied to
  the live `scrape_data_automate.R` before the pause window, causing a
  ~20-minute scrape gap (no data loss, no bad rows) — caught via the runlog
  going silent and reverted immediately
- Found in passing, not yet fixed: `LGA` writes report success each cycle but
  `MAX(datetime)` for LGA has been stuck at 2026-05-13 — added to
  `00_Readme/todo_list.txt` for investigation

---

## 2026-07-04

### Infrastructure — EC2 Cron Timezone Bug (CLT Missing from App)
- Investigated: CLT absent from airport dropdown in live app despite confirmed
  fresh scraper data (Checkpoint 1/2/3) in `tsa_wait_times` for Jul 3–4
- Ruled out via diagnostics, in order: source table (data present), nightly
  aggregation in `xx_build_summary_DB.R` (CLT rows present and correct in
  `tsa_wait_time_summ`), S3 push (confirmed via `runlog_appdata_xfer.txt`,
  no errors on Jul 2/3/4 builds)
- Root cause: EC2 root crontab entry (`0 3 * * * aws s3 cp ... && systemctl
  restart shiny-server`) has no `CRON_TZ` set; `timedatectl` confirmed instance
  runs `Etc/UTC`, so the job fired at 3:00 AM UTC (11:00 PM ET the prior night) —
  three hours *before* that night's 2:03 AM ET build even wrote to S3
- Effect: EC2 was permanently serving a parquet one full build-cycle stale,
  every day, since deployment — not specific to CLT, affects all airports'
  freshness by one day, but only became visible once CLT had a full day
  of live data to compare against
- Fix: added `CRON_TZ=America/New_York` above the cron entry so the schedule
  tracks Eastern time (and DST) automatically instead of a fixed UTC offset
- Verified: manual `sudo aws s3 cp` + `sudo systemctl restart shiny-server`
  confirmed CLT displays correctly in app once a fresh parquet is loaded
- No changes required to any R script — `xx_build_summary_DB.R`, `app.R`, and
  `CLT_wait_times.R` all behaved correctly throughout
  
---

## 2026-07-03

### Scraper — CLT Complete Rebuild
- Investigated active bug: CLT checkpoint names and wait times not aligning
  between API response and page display
- Discovered root cause: original `checkpoint-queues/current` endpoint had been
  returning a frozen payload since `2025-04-19T01:20:02Z` — over 14 months of
  stale data written to DB on every scrape cycle; `generatedAt` field confirmed freeze
- Identified new endpoint: `api.cltairport.mobi/wait-times/checkpoint/CLT` —
  no-auth, 200 response, live data confirmed across multiple independent pulls
- New endpoint returns 6 rows; 2 are orphaned legacy records (`isDisplayable = FALSE`,
  stale `lastUpdatedTimestamp`); 4 are live lanes across Checkpoint 1, 2, and 3
- `CLT_wait_times.R` fully rebuilt against new endpoint using `httr2`:
  - Filters on `isDisplayable == TRUE` to drop orphaned legacy rows
  - Maps `attributes.general` / `attributes.preCheck` flags to `wait_time` /
    `wait_time_pre_check` columns via `case_when()` + `pivot_wider()`
  - Sets `wait_time = NA` when `isOpen == FALSE` regardless of `waitSeconds` value,
    preventing stale closed-checkpoint values from being recorded as real waits
  - `round()` applied to both wait time columns before DB write
  - Explicit `stop()` guard before `pivot_wider()`: fires if any `isDisplayable = TRUE`
    row has neither `attributes.general` nor `attributes.preCheck` set — surfaces
    future CLT API schema changes loudly rather than silently writing a malformed column
  - `print(paste("HTTP Status Code:", status))` removed from production function
- `httr2` added to `foo()` package loader in `scrape_data_automate.R` — CLT is
  the only airport currently using `httr2`; `httr` remains for other airports

### Data — CLT Database Cleanup
- Backed up DB as `tsa_app_backup_pre_clt_cleanup_20260702.duckdb` before any writes
- Deleted 234,888 frozen rows: `airport = 'CLT' AND date >= DATE '2025-04-19'`
- Deleted 36,245 all-NA rows: `airport = 'CLT' AND checkpoint = 'Checkpoint A'` —
  this orphaned row was returned by the old API on every cycle but never contained
  real data for its entire recorded history (Nov 2024 – Apr 2025)
- Remaining CLT data: `Checkpoint 1` and `Checkpoint 3`, Nov 27 2024 – Apr 18 2025,
  36,245 rows each — represents the only period of real, non-frozen CLT data
- Note: historical `"Checkpoint 1"` rows physically represent Checkpoint 2 due to
  a CLT backend naming discrepancy introduced when the new checkpoint opened Nov 2023;
  rename deferred until fresh data accumulates — tracked in TODO

---

## 2026-06-28

### Data — IAH Checkpoint Name Normalization
- Investigated IAH checkpoint name variants accumulated across three scraper eras
- Era 1 (Dec 2024 – Mar 2026): old scraper wrote names without "IAH" prefix (`Terminal A North` etc.)
- Era 2 (Mar 2026 – present): current scraper correctly writes `IAH Terminal X` canonical names
- Era 3 (Mar 2026 blip): strip-and-pivot logic temporarily failed; lane suffix left in checkpoint name
- Renamed 5 Era 1 checkpoints to canonical `IAH Terminal X` format (~25K rows each)
- Renamed 5 Era 3 blip checkpoints to canonical format (1–1,294 rows each)
- Deleted 2,684 unrecoverable rows: `Loading`, concatenation glitch, all-null Terminal E blip, ambiguous `Terminal E Pre-check`
- Terminal B retained as-is (historical record, outside 365-day aggregation window)
- Final state: 7 clean checkpoints — `Terminal B` plus 6 canonical `IAH Terminal X` names
- Rebuilt `tsa_app_summ.parquet` and pushed to S3
- Cleanup documented in `zz_iah_database_cleanup.R`

### Data — DCA Junk Checkpoint Cleanup
- Investigated `"Opens 4am"` junk value appearing in DCA checkpoint dropdown
- Root cause: earlier version of flyreagan.com security page rendered the
  hours-of-operation notice inside the same `.resp-table-row` CSS class as
  the wait times table; scraper captured it as a checkpoint name
- Page has since been updated — hours text now lives in `<li>` elements and
  is no longer captured by the scraper; no scraper changes required
- Deleted 68 rows where `airport = 'DCA' AND checkpoint = 'Opens 4am'`
- Rebuilt `tsa_app_summ.parquet` and pushed to S3; DCA dropdown confirmed clean
- Cleanup documented in `zz_dca_database_cleanup.R`

### Data Pipeline — Nightly Validation Script
- Created `xx_validate_scrape.R`: nightly data quality check that runs ~15 min
  after `xx_build_summary_DB.R` and queries yesterday's raw rows from `tsa_app.duckdb`
- Runs five independent checks each night:
  1. Airport total absence — zero rows for any known airport
  2. Row count drop — yesterday's count below 50% of 7-day rolling average
  3. Checkpoint drop-off — checkpoint absent yesterday but present 5+ of prior 7 days
  4. Implausible wait time values — any value outside 0–120 min range
  5. All-NA standard lane — scraper ran but returned no usable wait time data
- Logs result to `runlog_validate.txt` on every run (pass or fail)
- Sends HTML email alert via blastula when any check fails; skips silently if
  credentials missing
- Email credentials: `SMTP_USER` and `ALERT_EMAIL_TO` in `.Renviron`;
  sending credential stored in Windows keystore via `blastula::create_smtp_creds_key()`
- Scheduled in Windows Task Scheduler; task imported from existing working task
  XML to inherit correct user account context

---

## 2026-06-27

### Data — DEN Checkpoint Cleanup
- Investigated two DEN TODO items: Pre✓ missing early morning data and 
  South checkpoint weekday sparsity
- Root cause: Great Hall Project renamed North/South → East/West checkpoints;
  CSS scraper wrote corrupt/null checkpoint names Dec 2024 – Jun 2026 during
  transition; API scraper (live since Jul 2025) captures East/West correctly
- Deleted 158,465 rows where `checkpoint IS NULL` (only 1,122 had non-null
  wait times, all Dec 2024 – Feb 2025, too sparse to salvage)
- Renamed checkpoint variants to canonical API names via three UPDATE statements:
  `West` → `East Security` (35,922 rows)
  `South Security` → `West Security` (35,922 rows)
  `South` → `West Security` (1,803 rows)
- `Bridge Security` (2,021 rows, last seen 2024-12-05) left as-is — outside
  rolling 365-day window, never surfaces in app
- Parquet rebuilt manually and pushed to S3; EC2 pulled and Shiny Server restarted
- Added `rm(s3)` to cleanup block in `xx_build_summary_DB.R`
- Saved investigation script as `zz_den_database_cleanup.R` in `02_Scripts/`

---

## 2026-06-26

### App — UI/UX
- `build_chart()` refactored to accept `lane_label` parameter (`"standard"`, `"precheck"`, `"clear"`); all-NA empty state now renders a lane-specific message instead of the generic fallback — Pre✓ chart displays "No TSA Pre✓ lane at this checkpoint." and CLEAR chart case is pre-wired for when that chart is added
- Both `renderPlot()` call sites updated to pass explicit `lane_label` argument

### AWS Infrastructure
- `flyasap-windows` IAM user scoped to `flyasap-app-data` bucket only via inline policy `flyasap-windows-s3-scoped`; policy grants `s3:PutObject` on `arn:aws:s3:::flyasap-app-data/*` and `s3:ListBucket` on `arn:aws:s3:::flyasap-app-data`; any previously attached broad S3 managed policies removed
- AWS Budget alert configured (`flyasap-monthly-budget`): monthly cost budget with email notification at 85% forecasted and 100% actual spend
- CloudWatch billing alarm configured (`flyasap-billing-alarm`): fires on `EstimatedCharges` exceeding threshold; SNS topic `flyasap-billing-alarm` delivers email notification; billing alerts opt-in enabled at account level (requires root); alarm scoped to us-east-1 (required region for billing metrics)

---

## 2026-06-25

### App — UI/UX
- Replaced invalid `shield-check` icon (FA Pro only) in TSA Pre✓ card header with `plane-circle-check` (FA6 Free); was generating warnings in Shiny Server logs on every session
- Chart x-axis AM/PM label overflow identified — fix pending (labels spilling into adjacent time slots on mobile)

---

## 2026-06-24

### App — Performance
- `bindCache()` added to both `renderPlot()` calls in `app.R` using default `cache = "app"` — app-scoped in-memory cache shared across sessions; nightly Shiny Server restart clears stale cache automatically
- Note: earlier attempt used `cache = cache_mem()` without `cachem::` namespace, which crashed the app on startup; correct call is `cachem::cache_mem()` but unnecessary here since `bindCache()` default behavior is equivalent

### Infrastructure
- AWS EC2 t3.medium (`flyasap-app`) provisioned on Ubuntu 24.04 in us-east-2
- Shiny Server + nginx configured; Let's Encrypt SSL live for `flyasap.app` (.app TLD mandates HTTPS)
- Cloudflare DNS A record pointing to Elastic IP `3.21.184.42`
- IAM users `flyasap-admin` and `flyasap-windows` created; IAM role `flyasap-ec2-s3-read` attached to EC2
- S3 bucket `flyasap-app-data` created in us-east-2
- AWS credentials stored in `.Renviron` on Windows desktop (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_DEFAULT_REGION`)
- EC2 nightly cron job configured (3 AM) — pulls parquet from S3, restarts Shiny Server
- **App is live at https://flyasap.app**

### Data Pipeline
- Windows Task Scheduler nightly job configured (2 AM) to run `xx_build_summary_DB.R`
- Parquet export added to `xx_build_summary_DB.R` via `nanoparquet::write_parquet()`
- S3 push added to `xx_build_summary_DB.R` via `paws` (called inline to avoid `glue` 1.8.0 conflict); wrapped in `tryCatch`; bucket `flyasap-app-data`
- `app.R` updated to read `tsa_app_summ.parquet` via `nanoparquet::read_parquet()` at startup, replacing DuckDB/DBI read
- `app_sidebar.R` renamed to `app.R` for Shiny Server compatibility

---

## 2026-06-23

### App — Performance
- `bucket_label` display format changed from 24-hour to 12-hour (`%I:%M %p`) at render time; underlying `bucket_time` filter key preserved as `"HH:MM:SS"` character

---

## 2026-06-19

### Branding
- Domain `flyasap.app` purchased through Cloudflare (`.app` TLD)
- Social handles `@flyasapapp` secured across X, Instagram, TikTok, and Threads
- App name confirmed as ASAP; brand descriptor "Know before you go."
- Confirmed that descriptive use of "TSA" in copy/metadata is legally safe; TSA logo and government affiliation claims are not

---

## 2026-06-17

### Housekeeping
- `xx_cleanup_temp_files.R` written using `unlink(recursive = TRUE, force = TRUE)` to remove `HeadlessChrome*` and `Rtmp*` temp folders generated by headless Chrome on Windows; filed in `02_Scripts/`

---

## 2026-06-15

### App — UI/UX
- Settings offcanvas drawer (dark mode + color toggle) removed for MVP
- Fixed theme: Navy `#2C3E7F` primary, Teal `#18BC9C` accent
- Inter + DM Serif Display loaded via Google Fonts
- Hero band added below navbar with headline "Know before you go." and one-line descriptor
- Smart defaults: day and time selectors auto-set from `Sys.time()` on session start
- Day + time selectors displayed side-by-side on mobile via `layout_columns(col_widths = c(6, 6))`
- Donate prompt changed from pinned footer to 30-second delayed Bootstrap 5 toast
- `selectizeInput` replaced with `selectInput(..., selectize = FALSE)` across all four dropdowns to prevent mobile virtual keyboard from triggering on dropdown interaction
- Chart text and dot sizing increased for mobile readability
- `annotate("text", fontface = "bold")` replaced with `geom_text()` on `data[1, ]` — `annotate()` silently ignores `fontface` in ggplot2

---

## 2026-06-12

### App — Architecture
- `xx_build_summary_DB.R` written: nightly ETL reads `tsa_app.duckdb`, aggregates into 15-minute buckets by airport/checkpoint/weekday, writes `tsa_app_summ.duckdb` and exports `tsa_app_summ.parquet`
- `bucket_time` stored as `"HH:MM:SS"` character in DuckDB (not raw `hms` seconds) to prevent comparison failures on read; parsed back to `hms` in app
- Two-database architecture adopted: `tsa_app.duckdb` for scraping writes, `tsa_app_summ.duckdb` for app reads — avoids DuckDB concurrent read/write constraint without requiring beta Quack protocol
- `app.R` built on bslib/Bootstrap 5 with `page_fillable()`, `layout_columns()`, `breakpoints(sm = 12, lg = c(3, 9))`, and custom `tags$nav` navbar
- Checkpoint dropdown dynamically populated from selected airport via pre-computed lookup at startup; `updateSelectInput()` used at runtime
- `build_chart()` helper renders both standard and TSA Pre✓ lane charts with `ggrounded` rounded bars, avg bar labels, and max wait dot annotation
- Double newlines in `runlog.txt` fixed: replaced `print(glue(...))` with `cat(glue(...), "\n")` inside `sink()`

### Scraper Fixes
- All 12 active airport scrapers passing in orchestrator run (~1 min 39 sec per cycle)
- ATL: fixed terminal/checkpoint name building; handled closed checkpoints marked as `"X"`
- DCA: rewrote scraping to use `purrr::map_chr` pulling cells by position from `.resp-table-row` — eliminated `stri_list2matrix` ragged matrix failures
- JFK + LGA: updated to new Port Authority Chakra UI selector; `"No Wait"` → `0` conversion added
- EWR: updated selector; concatenated `Terminal + Gates` columns for granular checkpoint names; `"No Wait"` → `0` conversion added

---

## 2026-06-11

### Scraper Fixes
- DEN: pivoted from Cloudflare-blocked chromote scrape to backend API at `app.flyfruition.com/api/public/tsa`; `upper_bound()` helper parses range strings (e.g., `"9-13"`) conservatively
- JFK, LGA, EWR (Port Authority): updated CSS selectors from `.av-responsive-table` to `.chakra-table__root.Table_tableContainer__Hwsqp` following 2026 site redesign

---

## 2026-06-10

### Scraper Fixes
- IAH: rewrote `IAH_error.R` → `IAH_wait_times.R`; single-pass scrape replaces old two-pass tab-click; `pivot_wider()` splits Standard/PreCheck/Premier lane types into schema columns; June 2026 `tryCatch` teardown pattern applied
- `chrome-headless-shell` binary (`chromote::local_chrome_version(version = "latest-stable", binary = "chrome-headless-shell")`) added inside all chromote scrape functions — eliminates `HeadlessChrome*` temp file accumulation (was generating 100GB+ per day)
- Teardown pattern standardized across all chromote scripts: `page$session$close()` → `page$session$parent$close(wait = 3)` → `chromote::set_default_chromote_object(NULL)` guard, wrapped in `tryCatch`
- `reset_chromote()` helper added to `scrape_data_automate.R` — clears lingering default chromote object before each airport function call
- `safe_read_html_live()` rewritten to throw catchable errors instead of calling `quit()` — enables `tryCatch` isolation in orchestrator

---

## 2026-06-09

### New Airports (Research)
- BOS: Zensors tRPC API reverse-engineered; `BOS_wait_times.R` drafted using `purrr::pmap()` over checkpoint map; needs live test
- LAX: `flylax.com/wait-times` confirmed as static HTML; `LAX_wait_times.R` drafted using `read_html()` + `html_table()`; needs live test
- SEA, SLC, DTW: domain-blocked from static fetch; require live DevTools investigation before scripting

---

## 2026-06-06

### Scraper — Orchestrator
- `tryCatch` error isolation added to `lapply` in `run_all_functions()` — individual airport failures no longer kill the entire orchestrator run
- Single retry pass added for failed airports after primary run completes
- `bitops` package identified as missing RSelenium transitive dependency; resolved with `install.packages("bitops")`

---

## 2026-05-31

### Project Setup
- R project initialized: `01_Data/` / `02_Scripts/` / `03_App/` folder structure
- DuckDB schema created (`tsa_wait_times`, `airports`, `airport_sites`, `airport_checkpoint_hours` tables)
- Initial airport scrapers operational: ATL, CLT, DCA, DEN, EWR, IAH, JFK, LGA, MCO, MIA, MSP, PDX
- `scrape_data_automate.R` orchestrator written with `foo()` package management and `sink()` run logging
- `here::here()` adopted for path portability across RStudio and Positron
- GitHub repo created at `github.com/amurtha80/tsa_app`; `01_Data/` gitignored
- Custom coding style and conventions finalized (pipe usage, scraper function pattern, DuckDB style, Shiny preferences)

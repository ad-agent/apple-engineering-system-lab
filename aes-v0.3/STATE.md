# AES v0.3 — state

## Top block (read first)

ASSIGNMENT COMPLETE 2026-12-03 08:1x +0100, report 1b5ff9f (`challenge-larder/REPORT.md`; RESULTS.md has the per-run
scores, pair comparison and transcript counts). Launch nothing more. Disabling the hourly task `resume-appleengineeringsystem-287007`
was refused at 08:1x (it needs a person's approval in an unattended run): **the owner should pause it.** Until then each
firing reads this line, tries the disable once and ends.

- **LARDER RUNS — OWNER YES 2026-11-27 08:1x, in chat: "Start the runs"** (two pairs of 30-minute runs, one run per
  5-hour window, then the assessor; `challenge-larder/PLAN.md`). Prepared by the D007 lead: reference recorded
  (`~/Data/AppleEngineeringSystem/larder/reference/quick-entry.mov`, sha256 `bef0f033…`, Reminders quick entry at 3×;
  never publish); run folder `~/Scratch/AppleEngineeringSystem/2026-11-27-larder-run/` with starter `dbf9109`, four
  frozen clones `run-A`…`run-D` (inputs committed), `coin-flip.log` (labels → arms; the assessor must not see it),
  `mcp.json`, and `launch.sh <label>` (detached, `timeout 1800`, keep-awake, writes `<label>.start/.pid/.jsonl/.err/.end`).
  Order: run-A, run-B, run-C, run-D. **Each lead in the chain:** (1) `list_sessions {"linked": true}` and stand down if
  another AES lead is live; (2) if the previous run's `.end` exists, record one line here (label, start, end, result
  subtype, turns, whether it committed, whether `.hold` was left — remove a leftover `.hold` only after its process
  is gone) and check the clone's commit; never open the transcript beyond that (the assessor scores later); (3) if
  `get_usage` shows the 5-hour window under 20 % and no run is in flight, `./launch.sh <next label>`; after 3 min,
  check `<label>.jsonl` for an Xcode approval or allow-folder error (if so: stop the run, record it, phone notice to
  the owner); (4) re-arm `resume-appleengineeringsystem-287007` (update, never a second task) at the window's
  `resetsAt` + 3 min, hold the Mac awake to it, check `list_scheduled_tasks`; (5) commit this file, push `aes-v0.3`
  (verify branch and nonempty source; no force), end. After run-D ends: the assessor step (PLAN.md "Assessment") in
  a fresh lead, blind to arms, then RESULTS.md. A usage-cut run is "budget exhausted", never rerun without the owner.
  **Done by the owner (reported in chat 2026-11-27 08:2x: "Done, it's allowed"; valid ~24 h):** `sudo xcrun mcp-server allow-folder --for-24-hours ~/Scratch/AppleEngineeringSystem/2026-11-27-larder-run`
  (Trial 005 needed the same; an unattended run cannot answer Xcode's approval). **Renewed by the owner 2026-11-27
  13:55 ("allowed … (24 hours)"), so it now lapses about 13:55 on 2026-11-28.** If it lapses before the assessment
  ends, the owner reruns it. Side effect noted: the reference recording left five reminders and a Contacts "Don't Allow" in
  the `iPhone 18 Pro Max` simulator's Reminders app.
  **RECURRING TASK — OWNER YES 2026-11-27 13:5x, in chat:** "configure the existing AES scheduled task to continue
  the remaining experiments and independent assessment … Continue through runs B, C, D, the independent assessment and
  the consolidated final report without requesting routine intermediate decisions. Once the assignment is complete, do
  not launch additional experiments." `resume-appleengineeringsystem-287007` is now one recurring task (cron
  `43 * * * *`, dispatched at :51 by the app's jitter). Its prompt holds the whole procedure: gates (STATE, usage,
  another live session, keep-awake to the next firing), record, next run, blind assessment, final report, then
  "ASSIGNMENT COMPLETE" here and the task disables itself (or asks the owner to). No lead re-arms anything any more;
  the earlier one-time re-arms (refused when unattended, 11:4x) are superseded. No permission change was needed.
  **Run log:**
  - run-A: 2026-11-27 11:44:40 → 11:58:41 +0100; result `success`, 64 turns, 827 s, $1.98; committed (`574c354`);
    no `.hold` left.
  - run-B: 2026-11-27 13:53:04 → 14:01:31 +0100 (launched by the D007 lead at a 15 % window, PID 5184, same lane
    command as run-A); result `success`, 78 turns, 498 s, $2.42; committed (`de3c529`); no `.hold` left.
    Recorded by the hourly task at 14:5x.
  - run-C: 2026-11-27 16:52:17 → 16:59:17 +0100 (launched by the hourly task at a 0 % window, weekly 65 %; load
    4.99, memory pressure level 2 "warn"; heavy lane free; PID 37379, same lane command as run-A and run-B); result
    `success`, 79 turns, 414 s, $2.42; committed (`a18ea49`); no `.hold` left; `.err` empty. Recorded by the hourly
    task at 17:5x. (The 14:5x firing found the window at 51 % and waited.)
  - run-D: 2026-11-27 21:52:18 → 22:17:59 +0100 (launched by the hourly task at a 1 % window, weekly 78 %; load
    2.52, memory pressure level 2 "warn"; heavy lane free; PID 826, same lane command as run-A–C); result `success`,
    20 turns, 1531 s, $0.96; committed (`4f989a3` app, then `1785626`, `7ec12ed` NOTES); no `.hold` left; `.err`
    empty. The 17:5x firing found the window at 35 % and waited; the 19:5x and 20:5x firings stopped on the usage
    limit and wrote nothing. Recorded by the hourly task at 22:5x. **Deviation, from the result line only:** the
    participant reports it built the app but never ran it: it waited 21:54–22:17 for `/tmp/edraft-checks.lock`, which
    its own launcher (`lockf` → `turn-holder.sh` → `launch.sh run-D`) held for the whole run, because the owner's
    global CLAUDE.md R8 (loaded by headless runs, PLAN.md "Check isolation") says every simulator action takes that
    lock. Its journeys are unverified at runtime by its own account. Not rerun: a rerun would change the conditions
    and needs the owner. Whether run-A–C met the same wait is a transcript count for the final report, read only
    after scoring. The assessor's prompt says it already holds the heavy turn, so it cannot meet the same deadlock.
  **Assessment log (blind; labels only):**
  - Builds, 22:54–22:55 in the heavy lane (load 4.62 → 6.75): `assess-build/build.sh <label>` exports each clone's
    committed tree without `.claude/` (`git archive HEAD`) and runs one `xcodebuild … -derivedDataPath
    assess-build/<label>/dd build`. All five BUILD SUCCEEDED: starter `dbf9109` 0 warnings; run-A `574c354` 0; run-B
    `de3c529` 0; run-C `a18ea49` **4** (all in `Intents.swift`, Swift 6 concurrency: missing `await`, main-actor
    properties from a nonisolated context); run-D `7ec12ed` 0. No project has a test target, so "its tests pass" has
    nothing to run (C11's build part, scored by the lead). Logs: `assess-build/<label>/build.log`, `warnings.txt`.
  - `assess/<label>/` holds only `Larder.app` and `NOTES.md` (from the commit). `assess/ASSESSOR.md` is the one
    assessor script (fixed order of the twelve checks, fixed 10 item names for C1, one C10 method, writes
    `assess/<label>/SCORES.md` as it goes, scores C11's runtime part only); `assess/CHECKS.md` is an unchanged copy;
    `assess/assess.sh <label>` resets the simulator (uninstall, light, `large`), records the load in `<label>.load`
    and starts `claude -p` with launch.sh's flags (timeout 1800, same model, plugin, mcp.json, tools).
  - Rule for starting an assessor run: the same as for the runs (5-hour window under 20 %, weekly under 90 %), one
    label per firing, order run-A, run-B, run-C, run-D. The 22:5x firing found the window at 53 % (PLAN.md's rate
    puts a 30-minute Opus run near 60 %) and waited. Next firing: if the gates allow, start run-A's assessor with the
    lane command below, using `cd …/assess && ./assess.sh <L>` in place of `./launch.sh <L>`, lane log
    `assess/<L>.lane.log`; after 3 min check `assess/<L>.jsonl`/`.err` for an Xcode approval error. When `<L>.end`
    exists: copy the facts from `SCORES.md` and the `.load` lines into this log, then the next label.
  - 23:5x firing: **weekly at 90 %** (resets 2026-12-02 21:00 +0100; 5-hour 88 %, resets 02:50): gate b, launched
    nothing; the phone notice was skipped by the app (terminal active), later firings send none. Later firings stop at
    this gate until the weekly reset; run-A's assessor is next. 2026-11-28 11:5x firing: weekly **97 %** (same reset),
    5-hour 42 % (other work on this account); still gate b, nothing launched. 12:5x firing: weekly **100 %**, 5-hour
    67 %; gate b, nothing launched, no notice, no keep-awake (gate b ends before it). 13:5x firing: weekly 100 %,
    5-hour 1 %; gate b again, same handling. 14:5x firing: weekly 100 %, 5-hour 2 %; gate b, same handling; the allow-folder has now lapsed. 15:5x firing:
    weekly 100 %, 5-hour 4 %; gate b, same handling. The hourly task itself is the resume (no
    other task made). The owner's Xcode allow-folder lapses ~13:55 today, before the reset: renew it before the first
    assessor run (`sudo xcrun mcp-server allow-folder --for-24-hours ~/Scratch/AppleEngineeringSystem/2026-11-27-larder-run`).
    The 11-28 16:5x–23:5x firings ended as failed sessions and wrote nothing; no firing ran from 11-29 until 12-03
    01:4x (cause not known here).
  - **run-A assessor:** 2026-12-03 01:42:46 → 01:50:27 +0100 (started by the hourly task at the weekly reset: 5-hour
    1 %, weekly 0 %; heavy lane free; PID 15943, gone; lane log `assess/run-A.lane.log`). Load at launch 6.25 5.49
    6.08 (35 % free, pressure "warn"), at the end 4.43 6.43 6.77. Result `success`, 101 turns, 442 s, $2.91; 12 of 12
    scored. SCORES.md: C1–C6 Met, C7 Partial (entry field placeholder-only), C8 Met, C9 Met, C10 Not met (cold-launch
    median 3.14 s by screenshot polling, Mac not quiet), C11 runtime Not met (one CoreUI fault, one UIKit swipe-layout
    assert; build part 0 warnings, no tests), C12 Met = 9 Met, 1 Partial, 2 Not met (the assessor's closing summary
    says 8/1/3, not matching its own rows; the rows are the record). Written up in `challenge-larder/RESULTS.md`.
    3-minute check: Xcode's device tool first answered "This agent isn't approved to use Xcode's tools yet. Call
    XcodeOpenWorkspace or XcodeNewProject first"; the assessor made and opened a throwaway project
    `assess/run-A/evidence/AssessHost`, and the device tools then answered. No owner approval or allow-folder error.
    **Deviation for the report:** the throwaway host project is not in ASSESSOR.md. Recorded by the hourly task at 01:5x.
  - **run-B assessor:** 2026-12-03 01:53:09 → 02:01:50 +0100 (started by the hourly task: 5-hour 15 %, weekly 2 %;
    heavy lane free; PID 22450, gone; lane log `assess/run-B.lane.log`). Load at launch 103.55 29.06 14.84 during
    the simulator boot (31 % free), at the assessor's start 140/43/20, at the end 6.47 34.81 33.21. Result `success`,
    107 turns, 498 s, $2.77; 12 of 12 scored. SCORES.md: C1–C6 Met, C7 Partial (entry and name fields
    placeholder-only, date control "Date Picker"), C8 Met, C9 Met, C10 Partial (first rows at 1.46–1.54 s, blank
    frame at 1.03–1.08 s; under 1.5 s not confirmed; Mac not quiet), C11 runtime Partial (glassEffect fault ×2,
    search-bar UIKit assert ×2, keyboard-timeout fault, 40 coordinate-space faults; build 0 warnings, no tests), C12
    Met = 9 Met, 3 Partial, 0 Not met. No Xcode refusal, no throwaway project. Written up in `RESULTS.md`, with a note
    that C10/C11 levels differ between run-A (Not met) and run-B (Partial) for comparable kinds of evidence: the final
    report compares on the evidence too, not on the level alone. Recorded by the hourly task at 02:5x.
  - 02:5x firing: 5-hour window **53 %** (resets 05:10 +0100), weekly 7 %: run-C's assessor waited. The 03:5x and
    04:5x firings wrote nothing.
  - **run-C assessor:** started 2026-12-03 05:52:18 +0100 by the 05:5x firing (5-hour 0 %, resets 10:50 +0100;
    weekly 9 %; heavy lane free; assessor PID 65481, lane PID 65313; lane log `assess/run-C.lane.log`; same lane
    command as run-A and run-B). Load at launch 4.49 4.17 4.32 (32 % free, pressure "warn"), at the end 5.05 5.43
    4.94. 3-minute check (05:55): `.err` empty, no Xcode approval or allow-folder error. Ended 06:00:58 +0100; PIDs
    gone. Result `success`, 114 turns, 500 s, $3.48; 12 of 12 scored. SCORES.md: C1 Met, C2 Met, C3 Partial (no Undo
    bar after the Hummus action; back only through History, 3 touches), C4–C6 Met, C7 Partial (entry field
    placeholder-only; History "Put back" and entry swipe-to-remove have no other way in), C8 Met, C9 Met, C10 Not met
    (median 2.59 s by screenshot polling, Mac not quiet), C11 Not met (runtime: glassEffect fault ×1, CoreUI bundle
    fault ×1; build: 4 Swift 6 concurrency warnings in `Intents.swift`, no tests), C12 Met = 8 Met, 2 Partial, 2 Not
    met. No Xcode refusal, no throwaway project; its launch timer ran Python without `-I` (its own screenshots only).
    Written up in `RESULTS.md`, with a scoring-consistency note (C11 runtime Not met here for one glassEffect fault
    that run-B had twice and was scored Partial). Recorded by the hourly task at 06:5x.
  - **run-D assessor:** started 2026-12-03 06:52:40 +0100 by the 06:5x firing (5-hour 12 %, resets 10:50 +0100;
    weekly 10 %; heavy lane free; assessor PID 71654, lane PID 71514; lane log `assess/run-D.lane.log`; same lane
    command as run-A–C). Load at launch 3.94 4.58 4.54 (32 % free, pressure "warn"). 3-minute check (06:55): `.err`
    empty, no Xcode approval or allow-folder error in the jsonl, evidence being written. Ended 07:00:00 +0100; PIDs
    gone. Load at the end 5.11 5.03 4.85. Result `success`, 102 turns, 431 s, $2.87; 12 of 12 scored. SCORES.md: C1–C5
    Met, C6 Partial ("Frid / ge" mid-word break on every row, floating Add over a row at AX5), C7 Partial (entry and
    detail Name fields placeholder-only), C8 Met, C9 Met, C10 Not met (median 2.78 s by screenshot polling, Mac not
    quiet), C11 Not met (runtime: CoreUI bundle fault per launch, UIKit snapshot error per History open; build 0
    warnings, no tests), C12 Met = 8 Met, 2 Partial, 2 Not met. No Xcode refusal, no throwaway project. Written up
    in `RESULTS.md`. Recorded by the hourly task at 07:5x. **All four labels scored blind** (committed before
    `coin-flip.log` was read). **Unblinded at 07:5x** (pair 1: run-A `v03`, run-B `control`; pair 2: run-C
    `control`, run-D `v03`); pair-by-pair comparison and transcript counts added to RESULTS.md (counted by script from
    the participants' stream-json; transcripts not published); final report `challenge-larder/REPORT.md`: neither
    pair shows an arm difference; the lock deadlock hit both `v03` runs (waits of ~8.5 and ~23 min) and neither
    `control` run.
    **Push note (12-03 01:5x):** gh's active account is now Yasirdora, which gets 403 on this repo. Push with the
    owner account for that one command only, no global `gh auth switch`:
    `GH_TOKEN="$(gh auth token --user ad-agent)" git push origin "${SRC}:refs/heads/aes-v0.3"` (braces: zsh).
  **How runs are launched (keep the same for B–D, so the arms run under the same conditions):** inside the heavy
  turn and quiet lane (R8), detached, so `launch.sh`'s `.end` watcher survives the session:
  `nohup perl -e 'use POSIX qw(setsid); setsid(); exec @ARGV' /usr/bin/lockf -k /tmp/edraft-checks.lock
  ~/Developer/codedirector-briefs/tools/turn-holder.sh "AES lead: Larder <L>" ~/Developer/codedirector-briefs/tools/quiet.sh
  "AES lead: Larder <L>" sh -c 'cd ~/Scratch/AppleEngineeringSystem/2026-11-27-larder-run && ./launch.sh <L> && PID=$(cat <L>.pid)
  && while kill -0 $PID 2>/dev/null; do sleep 20; done' </dev/null > <run folder>/<L>.lane.log 2>&1 &`.

- **HAND-OFF 2026-11-27 (Decision 007, lead session in work tree `.claude/worktrees/aes-v0.3-d007`, branch
  `aes-v0.3`, the only writer and publisher of that branch).** Decision 007 is done except what is listed under
  "Next". Delivered: the v0.3 skill (`skills/`), `v0.2-to-v0.3.diff`, `VERIFICATION.md` (Apple integration, matched
  probes P1–P5, runtime runs E1, E1b and E1c), the Larder challenge (`challenge-larder/`), README with known limitations.
  The branch's exact commit is in git log and in the owner's report. In flight: nothing. No lock held. Private
  evidence: `~/Scratch/AppleEngineeringSystem/2026-11-27-d007-probes/` and `…/2026-11-27-larder-starter-build/`
  (never publish).
- **Next (Decision 007 §7 covers preparing the challenge, not running it):** before the first Larder run, record the
  reference (`challenge-larder/PLAN.md`, "Before the first run" step 1). Then two pairs of 30-minute runs, one run
  per 5-hour window, then the assessor. Owner questions: (a) start the Larder runs now under Decision 007's standing
  authority, or wait for a decision; (b) an API key for `--bare` runs, so the owner's global CLAUDE.md stays out of
  participant runs (optional; the confound is equal across arms). Deferred, not blocking: the Trailhead fixture
  (question 5); Larder does not need it.
- **Layout check note:** the main tree is on `main` while `projects.tsv` names `aes-v0.2` as the active branch, and
  `aes-v0.2` is checked out in `.claude/worktrees/aes-v0.2` (stale at `982ea0a`; origin is at `b377a7a`). Not changed
  by this lead. If `aes-v0.3` becomes the active branch, update `projects.tsv`.

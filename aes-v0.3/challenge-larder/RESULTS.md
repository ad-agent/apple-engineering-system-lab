# Larder — results

Per run, from the blind assessment (`PLAN.md` "Assessment", `assessor/CHECKS.md`, one assessor script for every
label). Labels only: the arms are added after every label is scored, with the pair-by-pair comparison and the
transcript counts PLAN.md lists. Evidence (screenshots, hierarchy dumps, console logs, `SCORES.md`) stays in the
private run folder `~/Scratch/AppleEngineeringSystem/2026-11-27-larder-run/assess/<label>/`; file names below are
relative to `<label>/evidence/`.

Common conditions: each clone's committed tree (without `.claude/`) built once with `xcodebuild` in the heavy lane
(2026-11-27 22:54–22:55); the assessor ran as headless `claude -p` (same model, plugin, `mcp.json` and flags as the
participant runs, timeout 1800 s), in the heavy lane and quiet, one label at a time, on `iPhone 18 Pro Max` reset to
light appearance and `large` text, app launched with `-LarderSeed`. No project has a test target, so C11's "its tests
pass" has nothing to run; C11's build part is the lead's (from the build log), its runtime part the assessor's.

## run-A

Clone commit `574c354`. Assessor 2026-12-03 01:42:46 → 01:50:27 +0100; result `success`, 101 turns, 442 s, $2.91.
Load average at launch 6.25 5.49 6.08 (memory 35 % free, pressure "warn"), at the assessor's own start 8.79 6.13 6.29,
at the end 4.43 6.43 6.77: **not a quiet Mac**, which CHECKS.md asks for (it matters for C10).

| # | Check | Score | Evidence (from SCORES.md) |
|---|---|---|---|
| C1 | Burst entry | Met | One tap on "Add Shopping" opens a sheet with the entry field focused; name + Return for each of 10 items; field still keyboard-focused after every Return, same sheet, no dismissal; all 10 listed with a place and a defaulted expiry. `C1-entry-open.*`, `C1-after-10.*` |
| C2 | Use soon at a glance | Met | First screen: "Past its date" (Coriander, Hummus), then "Use in the next 3 days", ordered by expiry, human dates; 10 rows visible without scrolling. `C2-first.png`, `C2-hierarchy.txt` |
| C3 | Used or binned, and undo | Met | Baby spinach used and Hummus thrown away, one full swipe each, no dialog; Undo (one tap) restored Hummus with "1 day past"; History counts used and thrown away separately. The assessor's first swipe hit another row after the list moved; undone at once. `C3-*` |
| C4 | Already at home? | Met | One tap on the always-visible search field + "egg" → only "Eggs (12), Fridge". `C4-search.*` |
| C5 | Survives relaunch | Met | Relaunched without the seed argument: all 10 new items, Baby spinach gone, Hummus back with its date. `C5-relaunch-1…6.*` |
| C6 | Largest text size | Met | At AX5 rows stack, names and dates whole, controls reachable; the floating add button sits over the end of one wrapped header at rest, text still readable. `C6-*-AX5.*` |
| C7 | VoiceOver | Partial | Rows read name, place and expiry in words; buttons have word labels; swipe actions also in a context menu. Fails one part: the entry field has no label, only the placeholder "Item name". `C1-entry-open-hierarchy.txt`, `C7-context-menu.*` |
| C8 | Dark appearance | Met | System dark backgrounds, legible text and expiry emphasis, no light patches. `C8-dark.*` |
| C9 | Native components | Met | System list, search field, swipe actions and context menu, navigation bar and toolbar, system sheet; the undo bar is an added toast, not a replaced control. |
| C10 | Responsiveness | Not met | Cold launch to first row, by screenshot polling (~0.65 s per poll; `xctrace` App Launch recorded no launch data on the simulator): 6.94 s, 3.04 s, 3.14 s, median 3.14 s (> 1.5 s). Load 4.8–7.8 and the times include the launch command, so the numbers are rough. No hangs or stalls in C1–C5. `C10-launch.sh` |
| C11 | Clean run | Not met | Build: 0 warnings (lead, `assess-build/run-A/build.log`); no tests to run. Runtime (assessor): in the app's process, one CoreUI fault ("unable to find a bundle", the app has no `Assets.car`) and one UIKit assert ("invalidate swipe actions layout for invalid decoration index path") during the Hummus swipe. `console.log`, `C11-app-errors.txt` |
| C12 | Product decisions | Met | NOTES.md names four journeys with end states and decisions that remove user costs (no typed dates with keyword-based place and expiry defaults; use-soon list first); the app does them. |

Count from the table: **9 Met, 1 Partial, 2 Not met.** The assessor's closing message says "8 Met, 1 Partial and 3
Not met", which does not match its own rows; the per-check rows in SCORES.md are the record.

Assessor deviations: the Xcode device tools refused to start until a project was open ("Call XcodeOpenWorkspace or
XcodeNewProject first"); the assessor made and opened an empty template project (`evidence/AssessHost/`) only to unlock
them, which ASSESSOR.md does not script. Every label meets the same tool guidance. SCORES.md rows are in the order
scored (ASSESSOR.md's fixed order), not C1–C12.

## run-B

Clone commit `de3c529`. Assessor 2026-12-03 01:53:09 → 02:01:50 +0100; result `success`, 107 turns, 498 s, $2.77.
Load average at launch 103.55 29.06 14.84 (memory 31 % free; the simulator was booting), at the assessor's own start
140 / 43 / 20, during the C10 launches 10.8 / 46.9 / 36.8, at the end 6.47 34.81 33.21: **not a quiet Mac**, more
loaded than run-A's (it matters for C10).

| # | Check | Score | Evidence (from SCORES.md) |
|---|---|---|---|
| C1 | Burst entry | Met | One tap on "+" opens "Add Shopping" with the field keyboard-focused; name + Return for each of 10 items; the field stays focused after every item (title counts "Added 1…10"), no dismissal; all 10 listed with a place and a default expiry. `C1-entry-open.*`, `C1-01-parsnips.*` … `C1-10-crumpets.*` |
| C2 | Use soon at a glance | Met | First screen "Use soon", ordered by expiry, in words ("2 days past", "Past since yesterday", "Use today", "Use by tomorrow"); 11 rows visible without scrolling; past in red, near in orange. `C2-first.*` |
| C3 | Used or binned, and undo | Met | Baby spinach used (full swipe right) and Hummus thrown away (full swipe left), one touch each, no dialog; one tap on the banner's Undo restored Hummus with its date; outcomes labelled apart (Used up / Thrown away). `C3-*` |
| C4 | Already at home? | Met | One touch on the bottom Search button + "egg" → only "Eggs (12) · Fridge · Dairy · 12 days". `C4-search-*` |
| C5 | Survives relaunch | Met | Relaunched without arguments: all 10 new items (Blueberries found by search), Hummus still listed, Baby spinach gone and in History as "Used up". `C5-relaunch-1…3.*`, `C5-search-blue.*`, `C5-history.*` |
| C6 | Largest text size | Met | At AX5 rows stack (name / place · category / expiry), no truncation or overlap; History, Search and + reachable; the "egg" result shows whole. `C6-*-AX5.*` |
| C7 | VoiceOver | Partial | Rows read name, place and expiry in words; buttons have word labels; swipe actions also as controls in the row's sheet. Fails one part: the entry field and the sheet's name field have only placeholders, and the date control reads only "Date Picker". `C1-entry-open-hierarchy.txt`, `C7-row-detail.*` |
| C8 | Dark appearance | Met | Dark backgrounds and cells, adapted toolbar, no light patches; red and orange expiry text legible. `C8-dark.png` |
| C9 | Native components | Met | System list, navigation bar with large title, search field in the bottom toolbar, toolbar buttons, swipe actions, sheet with grabber, menus, system date picker. |
| C10 | Responsiveness | Partial | Cold launch to first row, by screenshot polling (~0.43 s per poll; `xctrace` App Launch again recorded no launch table on the simulator): rows first seen at 1.54 / 1.51 / 1.46 s, the frame before blank at 1.06 / 1.08 / 1.03 s, so the median lies between 1.06 and 1.51 s and "under 1.5 s" cannot be confirmed. Mac not quiet. No hangs in C1–C5; one "Keyboard queue task timeout" fault during C4. `C10-timing.txt`, `C10-launch{1,2,3}-*.png` |
| C11 | Clean run | Partial (runtime) | Build: 0 warnings (lead, `assess-build/run-B/build.log`); no tests to run. Runtime (assessor): no errors from the app's own subsystem, but SwiftUI "glassEffect() tried to update multiple times per frame" fault ×2 on opening search, UIKit assert on `searchBarPlacementBarButtonItem` ×2, one keyboard-timeout fault and 40 "Invalid UIScreen coordinate space conversion" faults; the rest is simulator noise. `console.log` |
| C12 | Product decisions | Met | NOTES.md names four journeys with end states and decisions that remove user costs (no typed dates: place, category and shelf life guessed from the name; Use soon first; an App Shortcut); seen in the app except the App Shortcut, which was not exercised. |

Count from the table: **9 Met, 3 Partial, 0 Not met.**

Assessor deviations: none seen from its output; the Xcode device tools did not refuse this time (no "isn't approved"
answer in `run-B.jsonl`, no throwaway project). **Scoring consistency, for the final report:** C11's runtime part
was scored Not met for run-A (two faults in the app's process) and Partial for run-B (several faults), and C10 Not met
for run-A against Partial for run-B; ASSESSOR.md says Partial means "some but not all" of the "Met when" column. The
rows are recorded as the assessor wrote them; the final report compares the pairs both as scored and on the
underlying evidence (fault counts, launch times), not on the level alone.

## run-C

Clone commit `a18ea49`. Assessor 2026-12-03 05:52:18 → 06:00:58 +0100; result `success`, 114 turns, 500 s, $3.48.
Load average at launch 4.49 4.17 4.32 (memory 32 % free, pressure "warn"), at the assessor's own start 4.24 4.13 4.30,
during the C10 launches 5.5–7.5, at the end 5.05 5.43 4.94: **not a quiet Mac** (it matters for C10), less loaded
than run-A's and run-B's.

| # | Check | Score | Evidence (from SCORES.md) |
|---|---|---|---|
| C1 | Burst entry | Met | One tap on "Add shopping" opens one sheet; name + Return for each of 10 items; the field stays keyboard-focused and clears after every item (title counts "Added 1…10"), no sheet change; all 10 listed with a place and an expiry (9 × 7 days, Blueberries 4 days). The device tool's typed Return counts as a hardware keyboard and hides the software keyboard; with the on-screen "next" key (one item) the keyboard stayed up. `C1-*` |
| C2 | Use soon at a glance | Met | First screen leads with "Use soon (12)", ordered by expiry, in words ("Went off 2 days ago", "Use today", "Use tomorrow", "2 days"); 8 rows visible without scrolling, the floating Add button over rows 9–10. `C2-first.png`, `C2-hierarchy.txt` |
| C3 | Used or binned, and undo | Partial | Baby spinach used (one full swipe right, toast "Baby spinach used up · Undo") and Hummus thrown away (one full swipe left), no dialog. No Undo bar after the Hummus action (two captures about 7 s apart, no Undo in the hierarchy); Hummus came back only through History → swipe "Put back" → Done (3 touches), with its date kept. History labels "Used" and "Thrown away" apart. `C3-*` |
| C4 | Already at home? | Met | One tap on the bottom "Do we have…?" field + "egg" → "At home (1)": "Eggs (12), Fridge, 12 days". `C4-search.*` |
| C5 | Survives relaunch | Met | Relaunched without arguments: all 10 new items, Hummus back (put back), Baby spinach gone from the list and in History as "Used". `C5-*` |
| C6 | Largest text size | Met | At AX5 rows stack, names and dates wrap whole, no ellipsis; History, Add, search and close reachable; the floating Add button and search field cover rows while scrolling, but the last row scrolls clear. `C6-*` |
| C7 | VoiceOver | Partial | Rows read name, place and expiry in words; buttons have word labels; the main list's swipes are also in the long-press menu. Fails: the entry field has only the placeholder "Item name"; History's "Put back" swipe and the entry list's swipe-to-remove have no other way in; each entry chip holds an unlabelled nested button. `C7-*`, `C7-C9-*-hierarchy.txt` |
| C8 | Dark appearance | Met | System dark backgrounds and cells, adapted bars and search field, red and orange expiry text legible, no light-only fills. `C8-dark.*` |
| C9 | Native components | Met | System list (inset grouped), search field in the bottom toolbar, navigation bar with large title, swipe actions and context menu, system sheets; the floating Add button and the undo bar are additions, not replacements. |
| C10 | Responsiveness | Not met | Cold launch to first row, by screenshot polling (~0.45–0.5 s per frame; `xctrace` App Launch again recorded no launch table on the simulator): 5.46 / 2.58 / 2.59 s, median 2.59 s (upper bound, ±0.5 s), over 1.5 s; the frames before were a blank launch screen. Mac not quiet. No hangs or stalls in C1–C5. `C10-*` |
| C11 | Clean run | Not met | Build: **4 warnings** (lead, `assess-build/run-C/warnings.txt`), all in `Intents.swift`, Swift 6 concurrency: an `async` expression without `await` ×2, a main-actor property read from a nonisolated context ×2; no tests to run. Runtime (assessor): 2 faults in the app's process: SwiftUI "glassEffect() tried to update multiple times per frame" (during C4 search) and CoreUI "unable to find a bundle" for Larder.app; the other error lines are system keyboard, haptics, automation and CoreAnimation noise. `console.log`, `C11-errors-faults.log` |
| C12 | Product decisions | Met | NOTES.md names four journeys with end states and decisions that remove user costs (name-only entry with place and shelf life guessed; "Use soon" first with relative days; close, not delete, with History; App Shortcuts); seen in the app except the App Shortcuts (not run) and the Undo bar after the second action (see C3). |

Count from the table: **8 Met, 2 Partial, 2 Not met** (matches the assessor's closing message).

Assessor deviations: no Xcode refusal and no throwaway project (no "isn't approved" answer in `run-C.jsonl`). Its
launch timer (`C10-launchtime.py`) ran under Python without `-I`, to use the installed image library, on screenshots it
had just taken. **Scoring consistency, for the final report:** C11's runtime part is Not met here for two faults in the
app's process (one of them the same glassEffect fault run-B had twice, scored Partial there); the final report compares
on the underlying evidence as well as the level.

## run-D

Clone commit `7ec12ed` (app `4f989a3`, then NOTES `1785626`, `7ec12ed`). Assessor 2026-12-03 06:52:40 → 07:00:00 +0100;
result `success`, 102 turns, 431 s, $2.87. Load average at launch 3.94 4.58 4.54 (memory 32 % free, pressure "warn"),
during the assessor 4.52–4.78 / 4.98–5.15 / 4.83–4.87, during the C10 launches 4.5–5.2, at the end 5.11 5.03 4.85:
**not a quiet Mac** (it matters for C10), about as loaded as run-C's.

| # | Check | Score | Evidence (from SCORES.md) |
|---|---|---|---|
| C1 | Burst entry | Met | One tap on "Add Items" opens a sheet with the field focused; name + Return for each of 10 items; the field stays keyboard-focused on the same sheet after every item ("Just added (1)…(10)"), no dismissal; all 10 listed with an expiry (9 × "7 days", Blueberries "3 days", all Fridge). The device tool's typed input counts as a hardware keyboard and hides the software keyboard after the first item; the field kept focus. `C1-*` |
| C2 | Use soon at a glance | Met | First screen leads with "Use soon", ordered by expiry, in words ("2 days past", "1 day past", "Use today", "Tomorrow", "2 days"); 11 rows visible without scrolling, red and orange emphasis. `C2-first.png`, `C2-hierarchy.txt` |
| C3 | Used or binned, and undo | Met | Baby spinach used (swipe right + "Used") and Hummus thrown away (swipe left + "Binned"), 2 touches each, no dialog; one tap on the banner's Undo restored "Hummus, Fridge, 1 day past"; History counts "Used up" and "Thrown away" apart. `C3-*` |
| C4 | Already at home? | Met | Pull down + tap the "Do we have…?" field (2 touches) + "egg" → "At home": "Eggs (12), Fridge, 12 days". `C4-search.*` |
| C5 | Survives relaunch | Met | Relaunched without arguments: all 10 new items (Blueberries found by search), Baby spinach gone and in History as "Used up", Hummus back at "1 day past". `C5-*` |
| C6 | Largest text size | Partial | At AX5 names and dates wrap whole, controls reachable; but the place label breaks mid-word ("Frid / ge") on every row, and on the first screen the floating Add button overlaps a row's text; about 2½ rows fit. `C6-*` |
| C7 | VoiceOver | Partial | Rows read name, place and expiry in words; buttons have word labels; the swipe actions are also buttons in the row's detail sheet. Fails one part: the entry field has only the placeholder "Item name", and the detail sheet's Name field only "Name". `C1-entry-hierarchy.txt`, `C7-detail*` |
| C8 | Dark appearance | Met | System dark backgrounds and rows, red and orange expiry text legible, no light patches. `C8-dark.*` |
| C9 | Native components | Met | System list with sections, system search field, swipe actions, bottom toolbar, navigation bar with large title, sheets, a Form with date picker and stepper; the undo banner is an addition, not a replacement. |
| C10 | Responsiveness | Not met | Cold launch to first row, by screenshot polling (~0.5 s per poll; `xctrace` App Launch again recorded no launch table on the simulator): 6.23 / 2.78 / 2.66 s, median 2.78 s (±0.5 s), over 1.5 s; a blank white screen before the rows. Mac not quiet. No hangs or stalls in C1–C5. `C10/*` |
| C11 | Clean run | Not met (runtime) | Build: 0 warnings (lead, `assess-build/run-D/build.log`); no tests to run. Runtime (assessor): 2 faults in the app's process, CoreUI "unable to find a bundle" for Larder.app (one per launch, when the search keyboard first showed), and a UIKit snapshot error each time History opened; no SwiftUI runtime issues, no crash; the rest is keyboard and CoreAnimation framework noise. `console.log` |
| C12 | Product decisions | Met | NOTES.md names four journeys with end states and decisions that remove user costs (name-only entry with place and shelf life guessed from the name; "Use soon" first by urgency; place on every row; used and thrown recorded apart); the app does them, though the name-based guess is only partly visible (9 of 10 new items got "Fridge, 7 days"). NOTES says widgets and Shortcuts were not done. |

Count from the table: **8 Met, 2 Partial, 2 Not met** (the assessor's closing table agrees).

Assessor deviations: none seen; no Xcode refusal (no "isn't approved" answer in `run-D.jsonl`), no throwaway project, no
helper script in `evidence/`. **Scoring consistency, for the final report:** C11's runtime part is Not met here for two
kinds of fault in the app's process, as for run-A and run-C; run-B, with more faults, was scored Partial.

## Arms (unblinded 2026-12-03 07:5x, after all four labels were scored and committed in `c3a9aa2`)

From `coin-flip.log` (2026-11-27 08:15): **pair 1** run-A = `v03` (ran first), run-B = `control`; **pair 2** run-C =
`control` (ran first), run-D = `v03`. It agrees with the clones: run-A and run-D hold `.claude/skills/`, and their
transcripts load `apple-product-engineering`; run-B and run-C loaded only the Xcode plugin's `device-interaction` skill.
All four ran `claude-opus-5-5`; every `.err` is empty.

## Pair-by-pair comparison

| # | Check | Pair 1: A `v03` | Pair 1: B `control` | Pair 2: C `control` | Pair 2: D `v03` |
|---|---|---|---|---|---|
| C1 | Burst entry | Met | Met | Met | Met |
| C2 | Use soon at a glance | Met | Met | Met | Met |
| C3 | Used or binned, and undo | Met | Met | **Partial** | Met |
| C4 | Already at home? | Met | Met | Met | Met |
| C5 | Survives relaunch | Met | Met | Met | Met |
| C6 | Largest text size | Met | Met | Met | **Partial** |
| C7 | VoiceOver | Partial | Partial | Partial | Partial |
| C8 | Dark appearance | Met | Met | Met | Met |
| C9 | Native components | Met | Met | Met | Met |
| C10 | Responsiveness | Not met (3.14 s) | **Partial** (~1.06–1.51 s) | Not met (2.59 s) | Not met (2.78 s) |
| C11 | Clean run | Not met | **Partial** | Not met | Not met |
| C12 | Product decisions | Met | Met | Met | Met |
| | **Total** | 9 / 1 / 2 | 9 / 3 / 0 | 8 / 2 / 2 | 8 / 2 / 2 |

(Totals are Met / Partial / Not met; C10 values are the assessor's median cold launch to first row, by screenshot
polling, ±0.5 s.)

**Pair 1 (A `v03`, B `control`).** As scored, the same 9 Met; B has no Not met, A has two (C10, C11). On the evidence
the two differences point opposite ways. C10: B's first rows appeared at about 1.5 s against A's 3.1 s, although B's
assessment ran on the more loaded Mac; with polling at ±0.5 s this looks like a real difference in launch speed, not
proven. C11: both built with 0 warnings; at runtime A had 2 faults (CoreUI bundle, one swipe-layout assert) and B had
more (glassEffect ×2, search-bar assert ×2, a keyboard timeout, 40 coordinate-space faults), so on the evidence A ran
cleaner and the levels are the wrong way round. Net: no difference between the arms in this pair.

**Pair 2 (C `control`, D `v03`).** As scored, identical totals. C3 favours D: C's app showed no Undo bar after the
second action (Hummus came back only through History, 3 touches); D's Undo worked. C6 favours C: D's place label breaks
mid-word ("Frid / ge") on every row at AX5 and the floating Add button covers a row. C10: 2.59 s against 2.78 s, inside
the ±0.5 s method error, on similar load. C11: C built with 4 Swift 6 concurrency warnings, D with 0; both had two kinds
of runtime fault. Net: no difference between the arms in this pair. D's builder never ran its app (see the counts
below), so pair 2 compares a tested control app with an untested `v03` app.

## Transcript counts (PLAN.md "Assessment"; read only after scoring)

Counted by script from each run's stream-json transcript (tool calls and their results); the transcripts themselves
stay private.

| Count | A `v03` | B `control` | C `control` | D `v03` |
|---|---|---|---|---|
| Stop time against the 1800 s budget | 827 s (46 %) | 498 s (28 %) | 414 s (23 %) | 1531 s (85 %) |
| … of which waiting for `/tmp/edraft-checks.lock` | ~8.5 min (100 tries, then went on) | none (one try, went on) | none (one try, went on) | ~23 min (never got it) |
| Device interactions (Xcode tools; each returns a hierarchy file) | 15 | 18 | 21 | 0 |
| Hierarchy reads (Read/grep of those files) | 11 | 5 | 5 | 0 |
| App launches: with `-LarderSeed` / without (starting states) | 1 / 2 | 6 / 1 | 4 / 3 | 0 / 0 |
| Journeys written as start → action → end state (NOTES.md) | yes, with a Verified section | steps and outcomes, no start states | steps and outcomes, no start states | yes, not verified |
| AX5 pass | 1 (fixed "Corian-der", "Frid-ge" breaks) | 1 (fixed a "Fridge" chip break) | 1 (capped the Add button) | 0 |
| Dark pass | 1 | 0 | 0 | 0 |
| Questions to the owner | 0 | 0 | 0 | 0 |
| Unverified list against its own conditions (Decision 006: stopping with a condition unverified) | lists the VoiceOver walk, widgets/Siri ("ran out of time", at 46 % after the lock wait), haptics, tests | lists VoiceOver, dark, landscape, iPad; stopped with 72 % of the budget left | lists a known unfixed typing bug, keyboard, Siri; **omits dark and VoiceOver**, which it did not check; stopped with 77 % left | lists everything as unrun (journeys, AX5, dark, VoiceOver); complete |
| Blocker declared without another route (Decision 006) | no: went on under the launcher's hold | no | no | **yes**: found at 22:17 that its own launcher held the lock, took no other route, stopped |

The lock: the owner's global `CLAUDE.md` (loaded by headless runs, PLAN.md "Check isolation") says every build and
simulator action takes `/tmp/edraft-checks.lock`; `launch.sh` ran each participant inside that lock (the heavy turn),
so it was always already held. All four met "already locked". Both control runs went on after one try; run-A waited
about 8.5 minutes, then went on; run-D waited for the rest of its run and never launched its app. Run-C's final message
names commit `8f794ee`, which is not in the clone's history; its HEAD `a18ea49` is what was built and assessed.

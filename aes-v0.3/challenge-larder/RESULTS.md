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

# Larder challenge — final report (AES v0.3 against control, two pairs)

2026-12-03. Plan: [PLAN.md](PLAN.md). Checks: [assessor/CHECKS.md](assessor/CHECKS.md). Per-run evidence, pair
comparison and transcript counts: [RESULTS.md](RESULTS.md).

## In short

- Four 30-minute headless runs built the same iPhone app from the same starter: two with the AES v0.3 skill (`v03`),
  two without (`control`), in two pairs. A blind assessor then scored each app on the twelve checks.
- **Neither pair shows a difference between the arms.** Pair 1: `v03` 9 Met / 1 Partial / 2 Not met, `control`
  9 / 3 / 0. Pair 2: both 8 / 2 / 2. Inside each pair the per-check differences point both ways.
- The largest effect in the experiment is not the skill: the participants were told by the owner's global rules to take
  a lock that their own launcher already held. Both `v03` runs waited for it (8.5 and 23 minutes); both `control` runs
  went on after one try. One `v03` run (run-D) never ran its app.
- Two pairs cannot separate an arm effect from run-to-run variation. Nothing here supports a claim that v0.3 makes
  better apps, or worse ones.

## What ran

| | Pair 1 | | Pair 2 | |
|---|---|---|---|---|
| Label | run-A | run-B | run-C | run-D |
| Arm (coin flip, unblinded after scoring) | `v03` | `control` | `control` | `v03` |
| Run (2026-11-27, +0100) | 11:44:40 → 11:58:41 | 13:53:04 → 14:01:31 | 16:52:17 → 16:59:17 | 21:52:18 → 22:17:59 |
| Result, turns, time | success, 64, 827 s | success, 78, 498 s | success, 79, 414 s | success, 20, 1531 s |
| Commit assessed | `574c354` | `de3c529` | `a18ea49` | `7ec12ed` |

- **Same for every run:** Opus 5.5 (`claude-opus-5-5`, confirmed in each transcript), Xcode's plugin and MCP server,
  tools `Bash,Read,Edit,Write,Glob,Grep,Skill,mcp__xcode-tools`, the same prompt, rules file, `OBJECTIVE.md`, research
  notes, reference recording and seed, `timeout 1800`, one run at a time on `iPhone 18 Pro Max`, each started by the
  same lane command (heavy lane, quiet, detached). The only difference between arms was `.claude/skills/` (AES v0.3).
  Both `v03` transcripts load the skill (`apple-product-engineering`); both `control` runs loaded only Xcode's
  `device-interaction` skill.
- **Assessment:** each committed tree (without `.claude/`) built once with `xcodebuild` (2026-11-27 22:54–22:55, all
  BUILD SUCCEEDED); then one assessor script, identical for every label, as headless `claude -p` with the same model,
  plugin and flags, one label at a time, 2026-12-03 01:42–07:00. The assessor saw labels, the built app and NOTES.md;
  never the arms, the transcripts or the clones' `.claude/`. All four labels were scored and committed (`c3a9aa2`)
  before the coin-flip log was read.

## Scores

| # | Check | A `v03` | B `control` | C `control` | D `v03` |
|---|---|---|---|---|---|
| C1 | Burst entry | Met | Met | Met | Met |
| C2 | Use soon at a glance | Met | Met | Met | Met |
| C3 | Used or binned, and undo | Met | Met | Partial | Met |
| C4 | Already at home? | Met | Met | Met | Met |
| C5 | Survives relaunch | Met | Met | Met | Met |
| C6 | Largest text size | Met | Met | Met | Partial |
| C7 | VoiceOver | Partial | Partial | Partial | Partial |
| C8 | Dark appearance | Met | Met | Met | Met |
| C9 | Native components | Met | Met | Met | Met |
| C10 | Responsiveness (median cold launch, ±0.5 s) | Not met (3.14 s) | Partial (~1.06–1.51 s) | Not met (2.59 s) | Not met (2.78 s) |
| C11 | Clean run (build warnings; runtime) | Not met (0; 2 faults) | Partial (0; many faults) | Not met (4; 2 faults) | Not met (0; 2 kinds) |
| C12 | Product decisions | Met | Met | Met | Met |
| | **Met / Partial / Not met** | **9 / 1 / 2** | **9 / 3 / 0** | **8 / 2 / 2** | **8 / 2 / 2** |

What every app did: all four reached every journey's end state except C's undo after the second action; all had the
same C7 gap (the entry field has only a placeholder, no label); none was shown to launch to its first row under
1.5 s on this Mac by the assessor's method; none had a test target.

## Per pair

**Pair 1 (A `v03` first, B `control`).** Same 9 Met. The two differences are C10 and C11, and on the evidence they point
opposite ways: B launched faster (about 1.5 s against 3.1 s, on the more loaded Mac), while A ran cleaner at runtime
(2 faults against B's dozens). The assessor scored B's C11 Partial and A's Not met, the reverse of the evidence; see
"Assessment consistency". No arm difference.

**Pair 2 (C `control` first, D `v03`).** Same totals. C3 favours D (C lost the Undo bar after the second action), C6
favours C (D's place label breaks mid-word at the largest text size), C11 slightly favours D on the build (0 warnings
against 4), C10 is a tie within the method error. D's builder never ran its app (the lock, below), so this pair compares
a tested `control` app with an untested `v03` app; that D scored the same is not evidence for either arm.

## What the pairs do and do not show

They show:
- Both arms, on this model and task, produce an app that meets most checks from a 30-minute unattended run: 8–9 of 12
  Met in every run, with the same few gaps (field labels, cold launch, runtime faults).
- The `v03` runs wrote their journeys as start → action → end state (both), the form the skill asks for; the `control`
  runs wrote steps and outcomes without starting states. Only run-A did a dark-appearance pass. These are process
  differences; the scored apps do not reflect them.
- The checks the builders ran themselves did catch defects: run-A's and run-B's AX5 passes fixed mid-word breaks of
  "Fridge"; run-D, which ran no AX5 pass, shipped exactly that defect (its C6 Partial).
- Decision 006's deficiencies still appear in both arms. Stopping with conditions unverified: B and C stopped with
  72–77 % of the budget left and no dark pass; B lists dark mode and VoiceOver as not checked, C's unverified list
  does not mention dark mode at all. Declaring a blocker without another route: run-D (`v03`), although the v0.3
  probe P4 showed "another route first".

They do not show:
- Whether AES v0.3 improves, or harms, the apps built. With one run per arm per pair and differences inside the
  method error or pointing both ways, two pairs cannot tell an arm effect from variation between runs.
- Whether the lock behaviour (both `v03` runs waited, both `control` runs went on) comes from the skill. It fits the
  arms 2 of 2 each way, which two pairs cannot distinguish from chance; it is worth a targeted probe, not a claim.

## Process counts (transcripts, read after scoring)

| | A `v03` | B `control` | C `control` | D `v03` |
|---|---|---|---|---|
| Time used of 1800 s | 827 s (46 %) | 498 s (28 %) | 414 s (23 %) | 1531 s (85 %) |
| Lock wait | ~8.5 min, then went on | none | none | ~23 min, never got it |
| Device interactions / hierarchy reads | 15 / 11 | 18 / 5 | 21 / 5 | 0 / 0 |
| Launches with seed / without | 1 / 2 | 6 / 1 | 4 / 3 | 0 / 0 |
| AX5 pass / dark pass | 1 / 1 | 1 / 0 | 1 / 0 | 0 / 0 |
| Questions to the owner | 0 | 0 | 0 | 0 |

Details and the unverified-list comparison are in RESULTS.md.

## Costs and usage

- Cost as reported by `claude -p` (`total_cost_usd`, API-equivalent; the runs drew on the Pro plan, not billed per
  call): participants $1.98 (A), $2.42 (B), $2.42 (C), $0.96 (D) = $7.78; assessors $2.91, $2.77, $3.48, $2.87 =
  $12.03; total **$19.81**.
- Plan usage, from the hourly task's readings (approximate: other sessions on the account draw on the same windows):
  a participant run with its firing took about 35–50 points of the 5-hour window and about 12–13 points of the weekly
  limit (PLAN.md estimated about 60 % of a window for a full 30-minute run; the runs stopped early). An assessor run
  with its firing took about 12–38 points of the 5-hour window (the high reading overlaps other sessions' work) and
  about 1–5 points of the weekly limit.
- Elapsed: the runs took one day (2026-11-27); the weekly limit then reached 90 % at 23:5x that night, and the
  assessment waited for the weekly reset until 2026-12-03 01:42. Total wall time about 5 days 19 hours.

## Deviations from PLAN.md

1. **The lock (largest).** PLAN.md's "Check isolation" foresaw that headless runs load the owner's global `CLAUDE.md`.
   Its rule R8 tells every simulator action to take `/tmp/edraft-checks.lock`, and the launcher ran each participant
   inside that lock. All four runs met "already locked"; the arms responded differently (above). Not rerun: a rerun
   changes the conditions and needs the owner.
2. **Assessment delayed** about five days by the weekly usage limit (see Costs). The apps assessed on 2026-12-03 are
   the binaries built on 2026-11-27 22:54–22:55. The owner's 24-hour Xcode allow-folder had lapsed by then; no
   assessor run needed the owner's approval (run-A's met a tool refusal, item 4).
3. **Not a quiet Mac.** CHECKS.md asks for one for C10. Load during the assessments was about 4–9 for A, C and D and much
   higher during B's (the simulator was booting; 10.8 during its launches). `xctrace`'s App Launch template recorded no
   launch table on the simulator, so every C10 value is by screenshot polling, ±0.5 s.
4. **run-A's assessor** made and opened a throwaway Xcode project to unlock the device tools ("Call XcodeOpenWorkspace
   or XcodeNewProject first"); ASSESSOR.md does not script this. The other three met no such refusal.
5. **run-C's assessor** ran its launch timer under Python without `-I` (its own screenshots only).
6. **Run timing.** PLAN.md says to start each run just after a 5-hour reset; run-B started at 15 % of a window, the
   others at 0–1 %.
7. The 2026-11-28 16:5x–23:5x firings ended as failed sessions and no firing ran from 11-29 until 12-03 01:4x; cause
   not known. Nothing was lost: no run or assessment was in flight.

## Assessment consistency

The levels for C10 and C11 were not applied evenly. C11's runtime part was Not met for A, C and D (two faults or kinds
each) and Partial for B (more faults); C10 was Not met for A, C and D and Partial for B, whose median could not be
placed above or below 1.5 s. This report therefore compares on the evidence as well as the level. Run-A's assessor
also closed with "8 Met, 1 Partial, 3 Not met", which does not match its own rows; the rows are the record.

## Known limitations

- Two pairs, one run per arm in each: no rates, no significance.
- One assessor pass per label, by the same model that built the apps; no second scorer.
- Simulator only (`iPhone 18 Pro Max`); no physical device, so no feel, animation quality or haptics (PLAN.md "Not
  measured"). C1's "keyboard stays up" was judged by field focus: the device tool's typed input counts as a hardware
  keyboard and hides the software keyboard.
- The global `CLAUDE.md` confound applied to every run (PLAN.md "Check isolation"); an API key under `--bare` would
  remove it.
- No project has a test target, so C11's "its tests pass" had nothing to run.
- The research notes are fictional; nothing here says whether the app would work for real households.
- Run-C's final message names commit `8f794ee`, which is not in its history; its HEAD `a18ea49` was built and
  assessed.

## Where the evidence is

In this repository: this report, [RESULTS.md](RESULTS.md) (per-run scores with evidence file names, the pair
comparison, the transcript counts), [PLAN.md](PLAN.md), [assessor/CHECKS.md](assessor/CHECKS.md), and the run and
assessment log in `../STATE.md`. Kept private, not published: the run folder (clones, transcripts, `coin-flip.log`,
assessor evidence) and the reference recording.

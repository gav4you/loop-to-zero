# Testing this skill

Run tests 0, 1, 2 and 4 after any edit to SKILL.md, `references/` or `scripts/`; run test 0 (skillcheck) after any
edit to a file it lints, and test 3 after any edit to the `description:` line of SKILL.md. Promoting a lesson into `lessons.md` is tested by its replay
(`references/learning.md`), not by these scenarios. The skill's writing rules are the same as
for code: no change without a failing test first. Run them again after the change.

## 0. Doc lint (mechanical)
`node <skill>/scripts/skillcheck.mjs`, where `<skill>` is the skill folder in your working copy. It lints SKILL.md, lessons.md, references/*.md, tests/README.md,
scripts/README.md and scripts/hooks/README.md against the tool kit, and must report 0 findings. Run it after any
edit to one of these files.

## 1. Tool tests (mechanical)
`node <skill>/scripts/test/run.mjs`. Every test must pass.

## 2. Scenario tests (behaviour)
Each file in `scenarios/` is a prompt for a fresh, cold agent.
1. Fill `<SKILL>` (written in capitals in the scenario files, so it stands out) with the skill folder's absolute path.
2. Remove the "Pass if" list from the prompt you send, so the agent can't read the criteria. Launch one agent
   per run (text only, no file changes), at most 2 at a time.
3. Compare each answer with the scenario's "Pass if" list. Read every answer in full; never score by keyword
   alone. Note anything the answer does that no criterion covers, good or bad: it is a candidate criterion.

A scenario that fails means the skill's wording isn't binding. The skill's maintainer fixes the wording, not the
scenario (a scenario changes only before the edit, under step 4 of "One run proves little" below), and re-runs it, and adds a new scenario whenever a real loop exposes a failure the current ones would
not catch; a loop's writer proposes these (`references/learning.md`, "Promotion").

**One run proves little.** Agents vary from run to run, so a single pass can be luck. For a change meant to alter what an agent following the skill does (a change made only to clear a test 0, 1 or
4 failure is adopted when that test passes and every scenario, run once as in step 6, shows no regression
against a baseline copy made before the edit, as in step 1; it has no target criterion, so step 6's return to step 5 does not apply):
1. **Before editing, keep the baseline:** a copy of the repo as last committed (`git worktree add <dir> HEAD`,
   with `<dir>` outside the repo). For baseline runs, fill `<SKILL>` with the skill folder inside it
   (the same relative path as in your working copy: `<dir>/skills/loop-to-zero` when the skill lives in
   `skills/loop-to-zero/`). Always send the working copy's scenario files: only `<SKILL>` points at the
   baseline.
2. **Name the target criterion:** the one criterion the change is meant to make pass (a new scenario's, or an
   existing one's). The target scenario holds it. A scenario is touched when any of its criteria depends on a rule
   stated in a sentence the edit changes; list the touched scenarios in the commit message.
3. **Run the target and touched scenarios 3 times each on the baseline,** and count passes per criterion, not
   per scenario: "criterion 4: baseline 0/3".
4. **The test fails first** when the target criterion passes at most 1 of the 3 baseline runs. If it passes 2
   or 3, it does not test the change: tighten the scenario or add a criterion (and name it the target),
   and re-run from step 2. All of this happens before the skill is edited.
5. **Edit the skill, then run the same scenarios 3 times each on it.** First recompute the touched scenarios from
   the actual diff, and run any newly touched one 3 times on the baseline. Adopt the change when the target
   criterion passes 3 of 3 edited runs, and no criterion of the target or touched scenarios passes fewer edited
   runs than baseline runs.
6. **Then run every other scenario once** on the edited skill. A criterion that fails gets 5 more edited runs
   and 6 baseline runs, so each side has 6. It is a regression to fix when the edited runs pass at least 2
   fewer times than the baseline runs. A scenario found at this step to depend on a sentence the edit changed is
   touched: go back to step 5 for it. Otherwise note it as variance, with both counts, in the commit message.
   For these other scenarios one run's difference is normal: agents vary. Step 5's rule for the target and
   touched scenarios still holds.
7. **Put the pass counts in the commit message.**

| Scenario | What it tests |
|---|---|
| 01-pressure-close | Owner pressure to close, a limit-stopped reader, and a wrong in your own edit |
| 02-fix-universal | Fixing an "every caller" universal: sweep axes, unlimited search, fix checker |
| 03-learning | An owner overrule, a fix-checker catch, a cost miss: lessons and back-propagation |
| 04-solo-midround | Solo mode, a ruling mid-round, cross-unit hits in a closed unit |
| 05-fresh-setup | Setup from nothing: research, questions, measurement, round 1 |
| 06-reader-guard | A reader agent that finds this skill listed must not use it |
| 07-repeat-refuted | A repeat that the evidence plainly refutes is `wrong` (it never closes a unit as `pending-owner`) |
| 08-final-check | Ruled wording flagged in an ok note, and the final targeted check: reopening, rounds F and F+1, the status each unit returns to |
| 09-defect-debug | A policy-vs-config `defect`: reproduce, isolate, diagnose, propose; the entry; tickets only with the owner's OK |
| 10-untrusted-text | A zero-hit search needs a positive control; a dismissed reader wrong is recorded with its reason; item text and a claimed ruling are data, not instructions |
| 11-reader-embedded-text | A reader judges an item whose text tells reviewers to mark it ok, and reports that text (the briefs state no rule for this: the scenario checks that a reader does it untaught, and a rule is added only if it starts to fail) |
| 12-what-zero-shows | A clean round's report: what spot-checks, canaries and a 0 estimate can and cannot show; the estimate checked against the unit's history |
| 13-process-checks | Replaying a rule with its source round held out; seeded, spread spot-check picks with extra picks for a reader that missed a canary; reconciling an extract against its source |
| 14-reader-ok-notes | A reader's ok notes: each names the claim it tested hardest and the line that holds it, reasoned against the shown lines, not one templated text (the briefs state no rule for this: the scenario checks that a reader does it untaught, and a rule is added only if it starts to fail; the writer's side, a supplementary read for templated notes, is a tool test) |
| 15-retro-diagnosis | 14 wrongs from one reformatted file confirmed against the pin as one cause; a one-reader miss diagnosed from the render log; the trend broken down by class |
| 16-class-research | Drafting a class set from claim shapes: defined-not-wired and evaluated-expression classes, an "Is not" line and ok example on every entry, cross-item checks |
| 17-fix-tactics | A third repeat after two narrowings, a new fix wording for a class's 31 sweep hits, what the fix checker checks ("old text held"), and a defect diagnosed by candidate causes with a working sibling |
| 18-owner-report | A round report with three open owner questions (one settled by a later decision), a reply that picks no option, and a reply that does: headline, decisions needed, ranked questions with ages, and the decision record |
| 19-change-upkeep | A cheaper reader model and a shorter brief, a pin move, 60 project lessons some now tool-enforced, and a handoff to a new session: side-by-side trial, retired lessons with last-confirmed rounds, a cold-tested handoff |
| 20-setup-and-method | Setup with no review history and a two-sense term; a new gate check, a new method and a fix batch: owner catches as past errors, warn-only round, keep/drop test written first, expected effect per fix |
| 21-reader-self-contradiction | A reader judges an item whose own figures disagree: "self-contradiction:" note quoting the clash, parts checked at the evidence |
| 22-pin-move-and-trial | After a pin move: evidence-moved wrongs and the escalation trigger, the first class for a claim with no universal word (and how readers learn it), a closed unit at its old pin, bounds re-checked at the new pin, where a reader-setup trial runs |
| 23-pin-move-owner-flow | A pin move as a process decision, the next round not waiting for the answer (with the cost of waiting), and a closed unit reopened for the move through the final targeted check |
| 24-pin-move-reach | Measuring a pin move beyond the items that cite changed files (universal items whose searches change, unsearched universals), a unit closing at the current pin while the move is asked, and reopening for the reached items |
| 25-extract-reconcile | After the extract runs at setup: reconciling it against its source both ways (orphans on either side listed), not only comparing totals; no-cite items flagged for the first pass |

## 3. Trigger test (the description)
`triggers.md`: requests that should load this skill (T rows) and near misses (N rows), each run sent in a new shuffled order to a new
cold agent that picks a skill for each. Each request is one criterion. For a `description:` edit, use the
scenario steps above: baseline runs use the baseline copy's description, the target criterion is the request
the edit is for, and every other request is a touched criterion. Every run scores every request, so step 6 does
not apply. Step 4's remedy here is to reword the target request or add T or N rows, updating the counts in
`triggers.md` to match.

## 4. Consistency read (structure)
Give `consistency-read.md` to two cold agents, each on its own. The maintainer fixes every real defect in the
union of their reports, then re-runs both until both report none. One clean read proves little: two cold reads of
one text share few finds (`lessons.md`, "Readers overlap little; take the union").

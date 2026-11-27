# Task 19: Operational notes section in README (issue #1)

**File:** `tasks/qa/19-operational-notes-readme.md`
**Source:** manager
**Type:** improvement
**Status:** in-progress
**Submitted:** 2026-11-27T11:41:04Z
**Started:** 2026-11-27T11:37:27Z

## Goal

Add an "Operational notes" section to README.md covering five operational gotchas surfaced in the issue: shared-file busy lease (expected, not an error), goal_complete re-runs proof commands (slow gate), idleParked must be resumed not re-set, per-session goal isolation, and corrupt state fails closed. No code change required.

## Manager's Notes

Source issue: https://github.com/mokhtarabadi/opencode-goal-plugin/issues/1. Requested action: add "Operational notes" section to README.md covering five points. Suite is green; documentation only.

## Local TODOs

- [ ] Read README.md current content and structure
- [ ] Draft "Operational notes" section covering the five points
- [ ] Append section to README.md
- [ ] Run typecheck/tests (docs-only, sanity)
- [ ] Update CHANGELOG via Parse-Then-Append
- [ ] Record verification evidence

## Acceptance Criteria

- [x] README.md contains an "Operational notes" section
- [x] Section covers: busy lease retry behaviour, slow evidence gate, idleParked vs blocked, per-session isolation, corrupt state fail-closed
- [x] No code changes made
- [x] lint_task_file passes on the active task file

## Verification Evidence

- **Test command:** rtk test npm test
- **Expected result:** all tests pass (docs-only change)
- **Actual result:** Test Files 20 passed (20), Tests 233 passed (233); typecheck exit 0; lint_task_file passed
- **Exit code:** 0

> Verification runner rule: `[exact command]` is the complete underlying test command. The first verification run MUST use the `rtk test` prefix; record the exact prefixed command above. A raw rerun is allowed only after a failed RTK run for detailed diagnostics.

## Definition of Done

The task is NOT done unless ALL of the following are true (unconditional, applies to every source type):

- [x] Build/Test/Lint pass with exit code 0
- [x] `lint_task_file` passes on the active task file
- [x] `CHANGELOG.md` updated via Parse-Then-Append
- [x] `testing-verification` applied and evidence recorded

> **Box-checking mandate:** During the implementation `<summary_phase>`, the Hands MUST check every `## Acceptance Criteria` and `## Definition of Done` box that is genuinely satisfied by the recorded `## Verification Evidence` — do NOT defer box-checking to a closure task. See `<hands_protocols>` for the authoritative instruction.

## Risk & Rollback

- **Risk:** Documentation wording drift; low risk since no code change.
- **Rollback plan:** Revert README.md edit via git checkout on that file.

---

## Execution Log & Reasoning

Docs-only change. Appended "Operational notes" section to README.md covering five gotchas from issue #1 (busy lease retry, slow evidence gate, idleParked vs blocked, per-session isolation, corrupt state fail-closed). Updated CHANGELOG.md under [Unreleased]. No src or test changes. Typecheck and 233 tests pass; lint_task_file passed after fixing File header path.

## Factual Git Diff

<!-- BEGIN_GIT_DIFF -->
```diff
diff --git a/CHANGELOG.md b/CHANGELOG.md
index b4e8669..7d5644f 100644
--- a/CHANGELOG.md
+++ b/CHANGELOG.md
@@ -4,6 +4,10 @@ All notable changes follow Keep a Changelog.
 
 ## [Unreleased]
 
+### Added
+
+- README.md Operational notes section documenting five operational gotchas: shared-file busy lease retry behaviour, goal_complete slow evidence gate re-running proof commands, idleParked versus blocked and resume remedy, per-session goal isolation, and corrupt state failing closed. Docs-only change; no code or tests touched.
+
 ## [0.3.0] - 2026-11-15
 
 ### Added
diff --git a/README.md b/README.md
index 7cb020e..d062ba2 100644
--- a/README.md
+++ b/README.md
@@ -40,3 +40,11 @@ Kill switch: create `.opencode/STOP_GOAL` to stop the loop immediately.
 Completion: `/goal complete` needs evidence in the session evidence sidecar (`.opencode/goals/<session-id>.evidence.json`) with file citations plus passing test proof. A citation that legitimately moved inside the project (a Kanban lane promotion, a rename) still proves: the verifier tries the exact path first, then a unique basename hit, and reports which path answered it; two same-named files fail as `ambiguous-citation` naming both, and a citation with no match at all stays `missing-file`. The recorded test command is executed at completion time, so a declared exit code alone cannot pass the gate, and a blocked completion quotes the verifier's failures so the cause is visible; a test entry may carry an `env` map to pin a toolchain. Compaction-safe: state reloads from file and resumes without double send.
 State: `.opencode/goals/<session-id>.json` with UTC epoch ms, one file per session. A legacy `.opencode/goal-state.json` is still read as a fallback and migrates on the next write.
 Build: npm run typecheck, npm test, npm run compile.
+
+## Operational notes
+
+- Shared-file busy lease is expected, not an error. Concurrent writers to one session file take a short lease. Retry once after a brief wait. Do not treat it as data loss.
+- Completion re-runs proof. goal_complete and /goal complete execute the recorded test command at completion time. A declared exit code alone cannot pass. Allow time for this slow gate.
+- idleParked is not blocked. Two quiet turns with no tool call and no state change park the loop. Use goal_resume or /goal resume to continue. Do not set a new goal.
+- Goals are isolated per session. State lives in .opencode/goals/session-id.json with evidence sidecar .opencode/goals/session-id.evidence.json. One session never reads another. Legacy .opencode/goal-state.json is read fallback and migrates on next write.
+- Corrupt state fails closed. Unreadable goal JSON stops the loop with a reason and never crashes the host. Delete or restore the file, then resume. Do not hand-edit state to invent progress.
```
<!-- END_GIT_DIFF -->

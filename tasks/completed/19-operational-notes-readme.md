# Task 19: Operational notes section in README (issue #1)

**File:** `tasks/completed/19-operational-notes-readme.md`
**Source:** manager
**Type:** improvement
**Status:** closed
**Finished:** 2026-11-27T11:48:21Z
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
Code Reviewer verdict: PO_REVIEW_PENDING (technically approved). Manager acceptance 2026-11-27: Approved for closure.
Manager acceptance 2026-11-27: Approved for closure - Code Reviewer PO_REVIEW_PENDING technically approved, proceeding to closure.

## Factual Git Diff

<!-- BEGIN_GIT_DIFF -->
**Factual Git Diff:** Stored in Commit Hash: `b405ffba8b821c38fdf69efaab683b34f65753eb`
<!-- END_GIT_DIFF -->

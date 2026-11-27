# Changelog

All notable changes follow Keep a Changelog.

## [Unreleased]

### Added

- README.md Operational notes section documenting five operational gotchas: shared-file busy lease retry behaviour, goal_complete slow evidence gate re-running proof commands, idleParked versus blocked and resume remedy, per-session goal isolation, and corrupt state failing closed. Docs-only change; no code or tests touched.

## [0.3.0] - 2026-11-15

### Added

- Compaction snapshot plus restore with restoreCount audit and cooldown clamp.
- Evidence sidecar schema plus local verifier plus optional subagent dispatch.

- The idle loop now parks on a human gate instead of spending turns on it: `loop.ts` counts consecutive continuation turns that made no tool call and left the goal state unchanged (`scoreContinuationTurn`, `IDLE_PARK_THRESHOLD = 2`), stops auto-continuing, and posts exactly one message naming `goal_block <reason>` and `goal_resume`. The `question` tool parks the next tick immediately, any tool call or foreign state write resets the streak, and the goal stays `active` — a latch (`idleParked`) replaces any new status, so `goal_block` is callable at once and `goal_resume` gains the active-and-parked case. The wiring reads `session.tool.input.started` / `session.tool.called` and withholds the observation until the lane has proven it reports tool activity, so a host that stays silent cannot park a productive goal. 13 new tests.

- Evidence citations survive a lane move: `verifyLocal` resolves the exact path first, then a unique basename anywhere under the project, and reports the path that satisfied the criterion on `LocalVerifyResult.citations` plus the success reason. Two same-named files fail as `ambiguous-citation` naming the candidates (never a silent guess), no match keeps `missing-file`, and `isCitationInsideProjectDir` is untouched, so a citation outside the project still fails as `traversal-escape`. The search is bounded (50 000 entries, depth 12, 32 matches, symlinks refused, build output skipped). 5 new tests.

- Recording evidence against a completed goal now names the remedy: `Only an active goal can record evidence. Current status: complete. Call goal_set first to start a new goal.` 1 test pins the wording.

- Re-recording an existing evidence id now amends the criterion instead of rejecting it: the previous version (claim, files, tests, `replacedAtMs`) is kept in a visible `history` array capped at 10, the verifier checks current criteria only, and the reply distinguishes `Criterion recorded` from `Criterion amended`. Closes the known limitation ADR-012 left open — a legitimately-moved citation (Kanban lane promotion, rename) is correctable in place while the audit trail stays readable.

- A blocked `goal_complete` now names what failed: `describeVerificationFailure` quotes the verifier's concrete reasons (`test-failed:<id>:exit=N`, `missing-file:<id>:<path>`, `test-budget:<id>`) for both the tool and slash lanes, capped at five with `(+N more)`, instead of one canned sentence that told the agent to add citations even when the citations were fine. Reproduced live on a JDK-mismatch proof run. Evidence tests may now carry an optional flat `env` string map, validated as strings and merged into the child environment last, so a project can pin the toolchain its command actually needs. 9 new tests (including a no-leak-across-criteria check); full suite 187 green.

- Evidence traversal guard rejecting dot-dot escapes.
- Subagent dispatch tests for pass, fail, and throw paths.
- MIT LICENSE plus install docs for all four surfaces.
- Version note: package stays 0.2.0 during Night Work and sync to 0.3.0 is gated to morning publish with token plus live matrix.
- Durable atomic write with fsync plus chmod 0600 plus dir sync plus corrupt quarantine.
- Fail-closed lease with token single-flight plus per-session cooldown fairness.
- Evidence-gated complete helper plus wrap-up flag plus context nudge injection.
- V2 strictness with goal input JSON Schema plus traversal-safe title check.
- Crash recovery: session.error plus execution.failed listeners, classifyFailure, 90s watchdog, session-start rearm, retryable send, persisted pendingAttempt.
- Agent-callable goal tools (goal_set, goal_block, goal_complete, goal_resume) calling pure helpers directly with lease guard and slash-identical messages.
- Fifth agent tool goal_evidence (sole evidence writer) plus /goal evidence slash mirror: set to evidence to complete is now reachable with the verifier gate unchanged.
- Stale goal garbage collection: `gc.ts` archives per-session goal files older than 24h out of the scan by rename with a recovery log, never touching the current session, fresh files, unreadable files, or leased active lanes; 11 new tests.

### Fixed

- Startup rearm no longer resumes abandoned lanes: a pending attempt older than the stale threshold is cleared through the shared `isFreshPendingAttempt` helper instead of arming the watchdog, while a recent attempt re-arms exactly as before.

- Host-native V2 export: default is Plugin.define with id plus setup wiring slash goal plus idle plus compaction.
- ESM-only dist because the plugin package ships no require entry.
- Swallowed send no longer fakes a turn: a failed send stays retryable and records pendingAttempt.
- Active goal no longer stalls when no session.idle arrives: watchdog plus error listener plus resume.
- Hotfix: lease-guarded failure write plus abort-aware send plus real startup lane plus wrap-after-success plus watchdog bounds plus /goal resume.
- Hotfix: failed-send lane persistence plus wrap watchdog settle plus pending undefined guard.
- Hotfix idle survival: compaction keeps live controller, stale entries cleared.
- Hotfix evidence wiring: both complete lanes require proof plus wrapupSent once.
- Hotfix setup guard plus session fairness plus lease proof with sidecar.
- Hotfix evidence validation: slash rejects empty exit codes (Number('') coerces to 0); tool trims file entries and rejects partial bad files/tests arrays instead of silently dropping.
- Session-scoped goal isolation: state and evidence now live per session under `.opencode/goals/<sessionId>.json` so session B never sees or continues session A's goal; legacy single file stays as read fallback with migrate-on-write.
- Observed test proof: `goal_complete` now executes every recorded test command in the project directory under a 300s per-command and 600s per-pass budget with a 1 MiB output cap, and requires each to exit 0, so a typed `exitCode` can no longer close a goal; `verifyLocal` keeps declare-only behavior unless observation is requested.
- Docs sync for the per-session layout across README, AGENTS, AGENT-TOOLS, conventions, commands, gitignore, and ADR-010/ADR-011.
- Hotfix2 afterSend Clock plus Set copy plus prune helper plus drive-relative guard.
- Tool-lane `goal_set` now seeds a fresh evidence sidecar like `/goal <objective>`, so criteria recorded for a finished goal no longer accumulate and block later completions with `evidence-invalid`; regression tests cover the stale-criteria path, the old failing command, and slash/tool parity.
- Evidence reads stop falling back to the pre-isolation sidecar once the session has its own file, because an empty seeded file used to parse as absent and merge the legacy bucket back in; a session with no scoped file still migrates once.
- A new objective now restarts both budget clocks: `setObjective` no longer inherits `createdAtMs` from the previous goal, so a goal set hours into a long session is no longer over the wall budget on arrival (one wrap-up, then `wrapped-up` forever). `resume` still continues the same generation, so it never refreshes a budget.
- A one-shot stop (budget wrap or idle park) now bases its write on the claim snapshot: if a `goal_set` landed between the tick's load and the claim, the tick drops its verdict (`state-changed`), sends nothing and releases the lease instead of overwriting the new objective with the old one plus the stop latch. A failed stop send records its retry against the same fresh snapshot.
- A provider error now rearms the watchdog from the failing session's scoped state file instead of the legacy path, so the recovery ADR-007 added actually arms for per-session lanes (and can no longer arm another session's legacy goal inside the failing lane).
- Docs: `GoalState` now says plainly that `iterationCount`/`tokenSpend` are loop-only counters (zeros are normal when no continuation ran) and that `wallTimeMs` is reserved telemetry no lane advances, so a zero must never be read as "no time spent"; `recordTurnResult` is marked deprecated and unwired.
- Version: package plus `PLUGIN_VERSION` 0.2.1 for this behaviour fix; the 0.3.0 publish gate noted above is unaffected.

- Verification-pending pauses auto turns without stopping the goal.
- Compaction registration never throws: whole body inside try plus null host guard.

## [0.2.0] - 2026-10-16

### Added

- Idle auto-continue loop with single send per tick plus cooldown plus max turns plus wall time.
- STOP_GOAL kill switch plus human-message yield plus stale lease reclaim.

### Fixed

- Idle tick never throws: claim catch plus ctx and opts guards plus send validation plus fail-closed stop check.
- Atomic file claim proven: wx lock plus real-file concurrency test with exactly one winner.
- Clock plus limits shape guards plus safe spend plus fail-closed stop file on non-ENOENT.

## [0.1.0] - 2026-10-16

### Added

- Phase 1 scaffold with slash goal plus file state.
- Atomic claim-lock file with stale reclaim plus per-call unique tmp names for single-flight.
- Guarded block and complete transitions returning friendly status messages.

### Fixed

- Parser boundary: /goalie-style prefixes plus bare block plus keyword extras now invalid.
- Full shape validation rejects partial goal state as corrupt.
- handleGoalCommand guards null input plus bad project dir plus corrupt state plus separated save errors.

---
name: slop-factory
description: >-
  Run the slop-factory multi-model build and independent clean-room verification workflow. Use when asked to build and
  multi-model review a feature, run a slop-factory pipeline, or enforce a Pioneer CLEAN gate.
license: Apache-2.0
compatibility: >-
  Requires Git 2.45+, the latest Pioneer (@rock3r/pioneer), and a supported Pi version for Station 4.
metadata:
  version: "1.0.0"
  author: "Sebastiano Poggi"
---

# Slop Factory

Enforce three-layer separation of concerns—who writes, who hunts bugs, and who independently signs off—until the exact
final diff holds an explicit `CLEAN` verdict from a clean-room sandboxed overseer.

## Model Roles

Assign stations by role class from [`model-roles.json`](https://sebastiano.dev/static/model-roles.json) rather than
hardcoding model IDs. Use distinct model families across Stations 1, 2, and 4b; never silently substitute a
user-requested model or reasoning effort.

| Station | Role | Role Class | Lifetime | Write Scope |
| --- | --- | --- | --- | --- |
| 0 | Coordinator (main session) | `fast` | Persistent | Orchestration, integration, final check |
| 1 | Implementer(s) | `workhorses` (or `ui_ux_worker` for UI) | Parked through Station 6 | Repo or slice worktree |
| 2 | Integrator + Bug Hunter | `bug_hunters` | One-shot (close after report) | Integration merges only |
| 3, 5 | Fix rounds 1..N | Parked Implementer(s) | Resumed | Repo or slice worktree |
| 4a | Comment classifier gate | `decision_models` | Stateless CLI | Read-only |
| 4b | Independent Overseer | `frontier_reviewers` | Clean-room per round | `harness/` on Linux; read-only on macOS |
| 6 | Final verification + report | `fast` (Coordinator) | Persistent | Restart dev services, cleanup |

## Workflow Stations

Follow this sequence strictly; order and isolation are the point. Post brief milestone updates to the user after
Stations 0, 2, each Station 4 round, and 6.

0. **Plan and split.** Keep small or medium work on one implementer in the primary branch. Split large scopes into
   non-overlapping slices (`impl-<slice>` worktrees) and include shared contracts (interfaces, schemas, file ownership)
   in every brief.

1. **Implement.** Workers start cold, so make each brief self-contained:
   - numbered acceptance criteria in priority order;
   - leave changes on local branches (no unauthorized remote pushes; transfer patches/bundles or push only to an
     explicit WIP namespace when orchestrating remote environments);
   - copy protected fixtures to temp dirs and leave coordinator-owned ports/services alone;
   - **zero lazy-completion shortcuts**: forbid `TODO`s, stubs, empty assertions, or comments explaining why work was
     skipped—stop and report options if a requirement is unattainable;
   - run full check suites plus real E2E timings (no mocks) and light/dark/narrow screenshots when UI changes;
   - write `scratch/<topic>-summary.md` and `git diff > scratch/<topic>.patch` (plus branch names), then stay parked.

2. **Integrate and review.** If multi-slice, merge slice branches in favor of shared contracts, run the full check
   suite, and write `scratch/<topic>-integration.md` (keep slice worktrees alive for Stations 3–5). Review read-only for
   defects, regressions, measured performance, and test gaps; write `P0`/`P1`/`P2` findings with `file:line` and
   concrete fixes to a report file, then close this reviewer.

3. **Fix round 1.** Route findings to parked implementer(s) by report path (assign one owner per cross-slice issue). If
   multi-slice, re-integrate updated slice commits onto the integration branch and re-run full checks before Station 4.

4. **Comment gate and independent overseer.** Read [`references/overseer-pioneer.md`](references/overseer-pioneer.md),
   run `pioneer check-comments` (Station 4a) when a decision backend is configured to catch `TODO`s, dismissed edge
   cases, and excuse comments cheaply, then build the clean-room `context/` packet (strictly spec, summaries,
   screenshots, and patches—never chat logs or prior review reports) and run `pioneer review` (Station 4b).

5. **Fix rounds 2..N (loop with Station 4).** Present any batched `"Decisions for the user"` first and wait for answers.
   Route every finding and rejected shortcut to parked implementers, re-integrate slice commits, keep useful repro
   harnesses as regression tests, and re-run `pioneer review` scoped to the incremental delta plus full-diff reference.
   Stop only on an explicit `CLEAN` (`P0: 0`, `P1: 0`, `P2: 0`) verdict covering 100% of the final tree.

6. **Verify and report.** Make zero code edits after `CLEAN`. Re-run full checks and any verification scripts yourself,
   inspect screenshots, restart dev services, close remaining workers and slice worktrees, delete temporary `scratch/`
   handoffs and Pioneer report/context directories after capturing findings (unless asked to keep them), and report
   measured results plus what Stations 2 and 4 caught.

## Red Flags

- Treating a post-`CLEAN` micro-edit or green unit test run as exempt from a delta `pioneer review`.
- Forwarding prior review reports or chat summaries into the overseer's `context/`.
- Accepting code stubs, empty assertions, or excuse/`TODO` comments (run `pioneer check-comments` before Station 4b) as
  complete.

## References

- Station 4 Pioneer packet, large-diff partitioning, `check-comments`, and sandbox rules →
  [`references/overseer-pioneer.md`](references/overseer-pioneer.md)
- Harness-specific tools (Antigravity, Claude Code, Codex, Amp Orbs/Satellites) →
  [`references/harness-mappings.md`](references/harness-mappings.md)

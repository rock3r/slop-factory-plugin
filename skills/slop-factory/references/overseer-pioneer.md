# Station 4: Independent Overseer with `@rock3r/pioneer`

Read this before preparing the context packet or running `pioneer check-comments` and `pioneer review`.

## Preconditions & OS Tool Limits

Run `pioneer` outside any enclosing agent sandbox so it can read Pi configuration and launch its own native sandbox.

- **Readiness:** On macOS/Linux, run `pioneer doctor` and `pioneer models` first. On Windows (`doctor` exits nonzero),
  run `pi --version`, list models with `pi --offline --no-approve --no-extensions --list-models`, and ask approval
  before passing `--allow-unsandboxed-windows`.
- **Platform tools:** `pioneer review` excludes `write` and `edit` on **all** platforms:
  - **Linux (Bubblewrap):** tools are `read`, `bash`, `grep`, `find`, `ls`. The overseer can write and execute
    verification scripts directly inside `--allow-write` `harness/`.
  - **macOS (Seatbelt) & Windows:** tools are `read`, `grep`, `find`, `ls` (**no shell or file writes**). Omit
    `--allow-write` and instruct the overseer to emit self-contained verification scripts **inline in its Markdown
    report** for the Coordinator to save and run under `harness/*.sh`.

## Station 4a: Comment Classifier Gate (`pioneer check-comments`)

Run `pioneer check-comments` (`decision_models`, see `--help` for backends and thresholds) before `pioneer review` to
flag added/edited `TODO`s, dismissed edge cases, and excuse comments against your task scope:

```bash
pioneer check-comments \
  --source "$REPO" \
  --git working-tree \
  --scope-file "$HOME/pioneer-reports/<topic>/context/scope.md" \
  --json \
  --fail-on-findings
```

- `--git working-tree` checks tracked files only (rejects `untracked`) and fails exit `3` above **256 KiB**; pipe larger
  or untracked-inclusive diffs (up to 8 MiB) via `git diff --no-color ... | pioneer check-comments --diff-file -`.
- Exit `2` = flagged comments (return to implementer). Exit `3` = incomplete scoring—never treat as clean, and never
  auto-fallback to `--provider pi` without explicit user consent.

## Clean-Room Context Packet & Zero Diff Truncation

Create a report directory outside `--source` and outside Pi's home directory, using **absolute, non-existent
(create-only)** output paths for `--report` and `--work-log`:

```text
$HOME/pioneer-reports/<topic>/
  context/          # passed via --allow-read (read-only)
  harness/          # passed via --allow-write on Linux only
  overseer.md       # passed via --report (outside context/ and harness/)
  overseer.jsonl    # passed via --work-log (outside context/ and harness/)
```

1. **Manifest of `context/`:** `overseer-prompt.md`, `scope.md`, implementer summary, integration notes, screenshots,
   and partitioned patches if needed.
2. **Partition diffs over ~200 KB (Pioneer's `--git` cap is 256 KiB per command / 1 MiB total):** split the entire diff
   (including lockfiles and untracked files) into non-overlapping `<= 180 KB` patch files (`00-diff-stat.txt`,
   `01-*.patch`, ...) in `context/` covering 100% of changed files. **Both** omit `--git` **and** avoid Git-target
   trigger phrases in `overseer-prompt.md` (`working-tree`, `current changes`, `staged`, `unstaged`, `untracked`,
   `PR #N`, branch ranges), because Pioneer auto-infers `--git` targets from prompt text. Instruct the overseer to
   read every patch file end-to-end.
3. **Clean up at Station 6:** delete `$HOME/pioneer-reports/<topic>/` and any `-r<N>` round directories once Station 6
   finishes (unless the user asks to retain the reports or logs).

## Overseer Mandate (`overseer-prompt.md`)

Include these rules verbatim in `overseer-prompt.md`:

- **Verify empirically; don't trust claims.** On Linux, write tests, compile patched files, run scripts against
  fixtures, and measure timings in `harness/`. On macOS/Windows, emit self-contained verification scripts inline in your
  report for the Coordinator to run. Mark every finding as **reproduced** or **inferred from reading**.
- **Reject lazy-completion shortcuts.** Any stub, placeholder, meaningless test assertion, silently skipped criterion,
  or excuse comment (*"simplified for now"*, *"left as future work"*) is at least `P1` (`P0` if hiding a requirement).
  The fix is *"implement X"*, not *"explain why X was skipped"*. Only explicitly user-approved deferrals recorded in the
  summary are exempt.
- **Ask the user only about real scope conflicts, in one batch.** Group genuinely unattainable requirements into one
  `"Decisions for the user"` section with what was asked, why it is unattainable, options with trade-offs, and a
  recommendation.
- **Challenge the approach.** Put non-blocking architectural suggestions in a separate `"Approach & assumptions"`
  section.
- **Output order:** (1) `P0`/`P1`/`P2` findings with `file:line`, reproduced vs. inferred, and concrete fix; (2)
  `"Decisions for the user"` if needed; (3) `"Approach & assumptions"`. If zero defects remain, emit an explicit `CLEAN`
  verdict.

## Launching, Resuming, & Failure Handling

Check `pioneer review --help` for full flags. Standard invocation shape:

```bash
pioneer review --source "$REPO" [--git working-tree --git untracked] \
  --allow-read "$HOME/pioneer-reports/<topic>/context" [--allow-write "$HOME/pioneer-reports/<topic>/harness"] \
  --model provider/frontier-reviewer-model --thinking max --timeout-ms 1800000 --network public \
  --report "$HOME/pioneer-reports/<topic>/overseer.md" --work-log "$HOME/pioneer-reports/<topic>/overseer.jsonl" \
  --prompt "$(cat "$HOME/pioneer-reports/<topic>/context/overseer-prompt.md")"
```

- **Sensitive repos:** pass `--network provider-only --controller-provider-auth` (note: `--controller-provider-auth`
  disables `--resume` and user extensions, and requires an exact `--model PROVIDER/MODEL` with a public HTTPS `baseUrl`
  in Pi's `models.json`).
- **Timeouts & resumption:** never treat `[REVIEW_TIMEOUT]` as complete; run any generated verification scripts, then
  re-run scoped to the remaining delta. On `[PIONEER_REVIEW_RESUME] TOKEN`, resume strictly via
  `pioneer review --resume TOKEN` without changing grants, model, or network policy.
- **Terminal integrity errors:** report `[REVIEW_PROCESS_CONTAINMENT_FAILED]`, `[REVIEW_TOOL_UNEXPECTED]`,
  `[REVIEW_RESUME_SCOPE_CHANGED]`, `[REVIEW_WORK_LOG_*]`, or `[REVIEW_REPORT_WRITE_FAILED]` verbatim to the user.
- **Rounds `r2..rN`:** create `$HOME/pioneer-reports/<topic>-r<N>/` with `01-delta.patch` plus a reference to the full
  diff until the exact final tree receives `CLEAN`.

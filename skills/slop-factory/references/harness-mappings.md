# Harness Mappings and Remote Compute Topology

Read this when adapting `/slop-factory` to a specific harness or offloading compute off your local machine.

## Prefer Built-In Session and Thread Tools

Use each harness's native session, thread, and agent tools rather than wrapping CLIs in shell scripts.

| Station / Primitive | Antigravity | Claude Code | OpenAI Codex | Amp |
| --- | --- | --- | --- | --- |
| Coordinator (`fast`) | Main session (`fast`) | Main session (`<fast-model-id>`) or **Projects** | Root session (`fast`) | `fast` thread on Runner / Orb |
| Parked Implementers (`workhorses`) | `swarm` (`add` + `post_message`) or `run_workflow` `agent(...)` | `Agent` (`isolation: "worktree"`, `run_in_background: true`) + `SendMessage`, or cross-session `ListAgents` / `SendMessage` | `spawn_agent` + `send_input` / `resume_agent` + `wait_agent` | Built-in **Agent-to-Agent** Orb/Runner threads (or `Task` for follow-ups) |
| Parallel Slice Isolation | `workspace: "share"` / `"branch"` | `isolation: "worktree"` or Agent View worktrees | Manual `git worktree add` / Codex Cloud | One Orb (or Runner worktree) per thread |
| One-Shot Bug Hunter (`bug_hunters`) | `swarm add` -> `kill` | `.claude/agents/bug-hunter.md` via `Agent` | `.codex/agents/bug_hunter.toml` + `close_agent` | Dedicated **Agent-to-Agent** thread (or `@amp/oracle` for read-only single-slice review) |
| Overseer (`frontier_reviewers`) | `pioneer` via `run_command` | `pioneer` plugin (`rock3r/pioneer`) | `pioneer` plugin (`rock3r/pioneer`) | `pioneer review` inside a Linux Orb |

## Antigravity Gotchas

- **Land branches before `swarm kill`:** `swarm(action="kill")` permanently deletes `workspace: "share"` and `"branch"`
  directories—merge or cherry-pick slice commits first.
- **Keep `pioneer` out of `run_workflow`:** `call_tool("run_command", ...)` inside `run_workflow` caps
  `WaitMsBeforeAsync` at 10s and auto-denies approval-gated calls (blocking outer-sandbox escalation). Run
  `pioneer review` from the Coordinator's `run_command` with `NotificationTimeoutSeconds` instead.
- **Coordinator parking:** end your turn to park while replying to the user; call `swarm_wait(since=...)` when sleeping
  mid-turn without replying.

## Claude Code Setup

Install Pioneer (`claude plugin marketplace add rock3r/pioneer && claude plugin install pioneer@pioneer`). Use
`ListAgents` + `SendMessage` for cross-session coordination (local, Remote Control, or cloud/self-hosted runners), or
**Projects** (`claude.ai/code` / Desktop) for parallel cloud threads. Because `SendMessage` carries text only (no files
or history), cross-machine or cloud runners must sync diffs via Git or paste findings directly.

For single-session parallelism, use `Agent` (`isolation: "worktree"`, `run_in_background: true`) or Agent Teams
(`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`), and define `.claude/agents/bug-hunter.md` (use file edits during Step 1
integration conflict resolution only; keep Step 2 review read-only):

  ```markdown
  ---
  name: bug-hunter
  description: Adversarial integrator and defect hunter after implementation slices finish.
  tools: Read, Grep, Glob, Bash
  model: <bug_hunters-model-id>
  ---
  Integrate slice worktrees if multiple exist, run the full test suite, and perform an adversarial
  review for defects, regressions, measured perf, and test gaps.
  Write P0/P1/P2 findings with file:line and concrete fixes to scratch/bug-hunter-report.md.
  ```

## OpenAI Codex Setup

Install Pioneer (`codex plugin marketplace add rock3r/pioneer && codex plugin add pioneer@pioneer`), enable
`features.multi_agent = true` in `.codex/config.toml`, and place `workhorse.toml` / `bug_hunter.toml` in
`.codex/agents/` (or `~/.codex/agents/`). Unlike Claude Code or Antigravity, `spawn_agent` does **not** provision
worktrees automatically—run `git worktree add` first for multi-slice work and pass the path in each prompt. If slices
run in Codex Cloud, fetch their branches locally before running `pioneer review`.

## Amp Remote Compute (Runners, Linux Orbs, & macOS Satellites)

1. **Control plane:** host the `fast` Coordinator thread on an always-on **Runner** or cloud **Orb** so your laptop or
   phone stays a thin viewer.
2. **Multi-Orb transport:** Orbs do not share a filesystem—exchange `git bundle` or patch files via Amp Agent-to-Agent
   file transfer (preserving zero remote pushes) or push only to an explicit WIP namespace when authorized.
3. **Pioneer inside a Linux Orb:** requires Git 2.45+, the latest `@rock3r/pioneer` with a supported Pi version, `bwrap`
   with unprivileged user namespaces enabled (verify with `pioneer doctor` first), and Pi credentials via Amp
   Secrets/env (see [`overseer-pioneer.md`](overseer-pioneer.md) for `--controller-provider-auth` and network rules).
4. **macOS Satellites & self-hosted Runners:** run **only after** Linux Orbs reach `CLEAN`. Satellites sync
   **Git-tracked changes only** (`git add` new files before invoking Mac verification; idle cloud Macs expire after ~20
   minutes) and reach orb dev servers via **Portals**. Any code edit triggered by OS-native testing invalidates `CLEAN`
   and requires a fresh delta `pioneer review`.

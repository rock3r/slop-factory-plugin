# Slop Factory (`slop-factory`)

A portable, multi-harness plugin for multi-model feature implementation, adversarial integration review, and
OS-sandboxed clean-room oversight via [`@rock3r/pioneer`](https://github.com/rock3r/pioneer).

```mermaid
flowchart TD
    S0["Station 0: Plan and Split (fast)"] --> S1["Station 1: Parked Implementers (workhorses / ui_ux_worker)"]
    S1 --> S2["Station 2: Integrate + Bug Hunt (bug_hunters)"]
    S2 -->|"Findings"| S3["Station 3: Fix Round 1 + Re-Integrate"]
    S2 -->|"No findings"| S4A
    S3 --> S4A["Station 4a: pioneer check-comments (decision_models)"]
    S4A -->|"Findings"| S5
    S4A -->|"Pass"| S4B["Station 4b: pioneer review (frontier_reviewers)"]
    S4B -->|"Defects or shortcuts"| S5["Station 5: Fix Rounds 2..N + Re-Integrate"]
    S5 -->|"Delta + full diff"| S4B
    S4B -->|"CLEAN"| S6["Station 6: Final Checks, Cleanup, and Report (fast)"]
```

## What Is Included

```text
slop-factory-plugin/
├── LICENSE                                  # Apache-2.0
├── NOTICE                                   # Third-party attributions
├── CHANGELOG.md                             # Release history
├── README.md
├── .rumdl.toml                              # Markdown lint config
├── plugin.json                              # Agents Plugin Spec + OpenAI interface extension
├── .agents/plugins/marketplace.json         # Agents-spec marketplace catalog
├── .claude-plugin/
│   ├── plugin.json                          # Claude Code plugin manifest
│   └── marketplace.json                     # Claude Code marketplace catalog
├── .codex-plugin/plugin.json                # Codex plugin manifest
└── skills/slop-factory/
    ├── SKILL.md                             # Stations 0-6 orchestration & role rules
    ├── skill-source.json                    # Provenance sidecar (skill-provenance)
    ├── evals/evals.json                     # 7 isolated baseline vs. with-skill evals
    └── references/
        ├── overseer-pioneer.md              # Station 4 packet, partitioning, & Pioneer CLI rules
        └── harness-mappings.md              # Antigravity, Claude Code, Codex, & remote Amp topology
```

## Requirements

- **Required:** `git` (2.45+)
- **Required for Station 4:** the latest [`@rock3r/pioneer`](https://github.com/rock3r/pioneer) and a supported Pi
  version with a configured provider (verified via `pioneer doctor`)

## Installation

### Claude Code

```bash
/plugin marketplace add rock3r/slop-factory-plugin
/plugin install slop-factory@slop-factory
```

### OpenAI Codex

```bash
codex plugin marketplace add rock3r/slop-factory-plugin
codex plugin add slop-factory@slop-factory
```

### Antigravity & Agents-Spec Harnesses

Symlink or copy the repository root into your Antigravity or Agents-spec global `plugins/slop-factory` directory. The
harness reads `plugin.json` and loads `skills/slop-factory/` automatically.

### Pi, Cursor & Skill Hosts

Install via `npx skills add rock3r/slop-factory-plugin`, or point your agent configuration's skills path at
`skills/slop-factory/`.

## Model-Tier Architecture (`model-roles.json`)

Harnesses resolve roles by class from
[`https://sebastiano.dev/static/model-roles.json`](https://sebastiano.dev/static/model-roles.json) rather than
hardcoding model IDs, keeping Stations 1, 2, and 4b on distinct model families:

| Station | Manifest Role | Responsibility |
| --- | --- | --- |
| 0, 6 | `roles.fast` | Coordinator planning, brief dispatch, milestone updates, final checks, and cleanup |
| 1, 3, 5 | `roles.workhorses` / `roles.ui_ux_worker` | Parked slice implementers (isolated worktrees when multi-slice) |
| 2 | `roles.bug_hunters` | One-shot slice integration and adversarial defect review |
| 4a | `roles.decision_models` | Comment classifier gate (`pioneer check-comments`) for `TODO`s and excuse comments |
| 4b | `roles.frontier_reviewers` | Clean-room sandboxed independent overseer (`pioneer review`) looped until `CLEAN` |

## License

Apache License 2.0. See [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE).

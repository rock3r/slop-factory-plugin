# Changelog

Each release version here matches `plugin.json`, `.claude-plugin/plugin.json`, `.codex-plugin/plugin.json`, and
`skills/slop-factory/SKILL.md`.

## 1.0.0

- First standalone release of the multi-harness `slop-factory` plugin (`plugin.json`, `.claude-plugin/plugin.json`,
  `.claude-plugin/marketplace.json`, `.codex-plugin/plugin.json`, `.agents/plugins/marketplace.json`).
- Added the `slop-factory` skill covering Station 0–6 separation of concerns: `fast` coordination, parked `workhorses` /
  `ui_ux_worker` slice implementers, one-shot `bug_hunters` integration review, `decision_models` comment classification
  via `pioneer check-comments`, and clean-room `frontier_reviewers` oversight via `pioneer review` looped until `CLEAN`.
- Added live model-role mapping via `https://sebastiano.dev/static/model-roles.json` with cross-family diversity rules.
- Added `references/overseer-pioneer.md` (clean-room context packets, >200 KB diff partitioning, OS tool limits across
  Linux Bubblewrap vs. macOS Seatbelt/Windows, and resume/error handling) and `references/harness-mappings.md` (native
  built-in session/thread tools across Antigravity, Claude Code, OpenAI Codex, and off-laptop Amp Runners/Orbs/Satellites).
- Added `evals/evals.json` (7 baseline vs. with-skill scenarios) and `skill-source.json` provenance metadata.

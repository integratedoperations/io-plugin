# Scratchpad: arc skill

**Feature**: `/io:arc` parent skill
**Plan**: `.claude/plans/arc-skill/plan.md`
**Created**: 2026-12-31

## Requirements

From `/phx:brainstorm` interview `.claude/plans/arc-skill/interview.md`, status COMPLETE, score 12/12, date 2026-12-30.

The skill is the only reader and writer of architecture docs. Other skills call it. Writes, including ingest, are explicit, interactive, and confirmed. Categories stay rules, guidance, and targets. Arc is the parent and calls the Elixir pack for Elixir files. A target does not excuse breaking a current rule.

## Decisions

- Depth: standard. One specialist (`phx:phoenix-patterns-analyst`) wrote `research/skill-patterns.md`. No Ecto, LiveView, Oban, or new Hex library, so no further specialists.
- Page shape: approach 1 (directories, one statement per file). Approach 2 rejected because a long file cannot be withheld by path. Approach 3 rejected because it drops the three categories.
- This plan does not ingest and does not create product `docs/architecture/` trees.
- Interview Where bullet that calls `effector_plant_seam.md` the proxy contract is stale. The plan's efficacy rule file is the correction.

## Infrastructure

- Marketplace: `.claude-plugin/marketplace.json`, one plugin, `source: ./plugins/io`. Skills are not listed there.
- Manifest: `plugins/io/.claude-plugin/plugin.json` has no `skills` array.
- Discovery: `plugins/io/skills/<dir>/SKILL.md` with keys `name`, `description`, `argument-hint`, `allowed-tools`.
- On disk: `collab`, `driver`, `find-customer`, `fix-tests`, `new`, `worktree`. No `arc`. No `plugins/io/commands/`.
- `worktree` is missing from the README table and from `plugin.json`. The registration task adds it while adding arc.
- `outputs/` is gitignored. No Mix project in this repo. Validate with `claude plugin validate .`.
- Handoff to copy: `plugins/io/skills/new/SKILL.md` ends with `/phx:work <path>` and nothing after it.
- Elixir skills with `user-invocable: false` are loaded by reading them: `elixir-idioms`, `phoenix-contexts`, `ecto-patterns`, `liveview-patterns`, `security`, `oban`, `testing`.

## Landed 2026-12-31

`/io:arc` is on disk under `plugins/io/skills/arc/`. Seven reader rules are in `references/rules/`. Ingest was not run. Product `docs/architecture/` trees were not created. `claude plugin validate .` passed. A new session is required before `/io:arc` shows up as a slash command.

## Dead ends

- Do not recommend or implement approach 2 or 3 unless the user reopens the page-shape decision.
- Do not turn the scan's section 3 into a full statement inventory inside this plan.
- Do not copy `~/.claude/rules/pstack-stack.md` into the skill. The memory note that lists `rust-error-handling` and `rust-review` as the Rust pack is stale.

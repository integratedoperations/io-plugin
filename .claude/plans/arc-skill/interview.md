# Brainstorm: arc skill

**Status**: COMPLETE
**Date**: 2026-12-30
**Coverage**: What ████ | Why ████ | Where ████ | How ████ | Edge ████ | Scope ████
**Score**: 12/12

## Summary

Add an `arc` skill to the `io` plugin so semi-technical staff can land AI-sourced code that follows the architecture and the best practices written there. It is the only reader and writer of architecture documentation. Other skills that need architecture call `arc`. They do not read the folder themselves.

`arc` is the parent. It creates a plan that fits the architecture, or reviews current work for alignment with it. Underneath, it uses its own architecture knowledge and the `/elixir-phoenix` skills so the code is structured correctly. It does not reimplement those skills.

It may update the architecture only when the user explicitly directs that update, only in an interactive session, and only after a confirmation. It never updates architecture on its own.

Each product repo holds its architecture at `docs/architecture/`, with `docs/architecture/README.md` as the trailhead and summary. The skill also ships a system-wide summary in its `references/` folder: a top-level trailhead, plus separate files for cross-repo concerns. The first cross-repo files cover interrogator and augur, and the zephyr network.

Architecture is expressed in three layers, and those layers are the organization until a better split is chosen. Rules are always true. Guidance is generally true. Targets are the architecture we are moving toward. A target is not yet consistent with the code, and it may conflict with a current rule or a piece of guidance.

Source documents such as `interrogator/docs/ZEPHYR.md` are ingested into that structure. The skill reads the structured form, not the source prose. An ingest is an architecture update: explicit, interactive, and confirmed. It does not run on its own.

## Coverage Details

### What (2/2)

A skill named `arc`. It is the parent process for architecture-aware work. Two modes of its own: create a plan aligned with the architecture, or review current work for that alignment. Underneath, it calls the `/elixir-phoenix` skills and supplies them with the architecture it knows, so contributed code is structured correctly.

A documentation folder the skill treats as its reference. Three layers inside that documentation: rules (always true), guidance (generally true), and targets (future rules). Targets describe architecture that is not yet consistent, and they may conflict with current rules and guidance. Source docs are ingested into that structure.

### Why (2/2)

Semi-technical staff want to contribute code that an AI wrote. They need a tool that keeps that code on the architecture and on the best practices the team has written down. `arc` is that tool. Other skills reach the same documents through `arc`, so the interpretation stays in one place.

### Where (2/2)

- Skill: `plugins/io/skills/arc/SKILL.md` in this repo (the `io` plugin, shared across `~/Developer/io`).
- Per-repo reference: `docs/architecture/README.md` is the trailhead and summary. Further files live beside it.
- System-wide reference, shipped with the skill: `plugins/io/skills/arc/references/`, with its own top-level trailhead, plus files for cross-repo considerations. Named first: interrogator and augur, and the zephyr network.
- Neither `augur` nor `interrogator` has a `docs/architecture/` directory today. Architecture-shaped material is scattered: `interrogator/docs/ZEPHYR.md`, `interrogator/docs/ZEPHYR_SCOPES.md`, and many `augur/docs/INTEROP_*.md` files, including the interrogator seam in `augur/docs/effector_plant_seam.md`.

### How (2/2)

Three layers, with different force. The user named them rules, guidance, and targets, and said to keep that organization until a better set of categories exists:

- **Rules** — always true.
- **Guidance** — generally true. The first pass called these guidelines.
- **Targets** — future rules. The codebase is not consistent with them yet. A target may conflict with a current rule or a piece of guidance.

`README.md` in each repo is the trailhead and the summary. The skill's `references/` trailhead points at the cross-repo files.

Source documents are not the architecture. `ZEPHYR.md` and other existing docs are ingested into a structured format the skill knows how to read. The page shape of one statement (one file per statement, a section, frontmatter) is not chosen yet.

Writes, including an ingest: only when the user explicitly directs the update, only interactively, and only after confirmation.

`arc` is the parent. Structural correctness for Elixir and Phoenix code comes from the `/elixir-phoenix` skills (`review`, `phoenix-contexts`, `boundaries`, `elixir-idioms`, `testing`, `verify`, `plan`, and the rest of that plugin). `arc` does not replace them. It passes the rules, guidance, and targets in, and it checks the result against that architecture. The exact first set of child skills is not pinned.

### Edge Cases (2/2)

If the user does not confirm, the architecture files stay unchanged. Automatic updates are forbidden, including updates a plan or a review might want to make because it found drift.

When contributed code follows a target and breaks a current rule, `arc` does not accept the target as a pass. It requires the code to be structured correctly. Correct means the current rules plus the structure the `/elixir-phoenix` skills enforce. A target is where the system is going. It is not permission to land code in that future shape while the current rule still holds.

What "current work" is (branch diff, a pull request, a plan file, the session) is still open.

### Scope (2/2)

In:

- The `arc` skill in the `io` plugin.
- Per-repo `docs/architecture/` as the reference `arc` reads.
- A system-wide summary shipped in the skill's `references/`, including cross-repo files.
- Plan mode and review mode, with `arc` as the parent.
- Calling `/elixir-phoenix` skills underneath, with architecture knowledge supplied by `arc`.
- Ingest of source docs such as `ZEPHYR.md` into the structured rules, guidance, and targets.
- Architecture edits, including ingest, only on explicit direction, in an interactive session, after confirmation.

Out:

- Other skills reading `docs/architecture/` or the skill references directly. They use `arc`.
- `arc` reimplementing Elixir/Phoenix structure checks that the `/elixir-phoenix` skills already perform.
- Any automatic architecture edit.
- This brainstorm does not yet pick the file format inside the folder, and it does not yet write the augur, interrogator, or zephyr documents.

## Codebase Context

`io-plugin` is one marketplace (`io-local`) and one plugin (`io`). Skills are `plugins/io/skills/<name>/SKILL.md`. A skill's `references/` is how-to and reference material that ships with the plugin. Existing skills: `collab`, `find-customer`, `fix-tests`, `new`, `worktree`. None of them read a shared architecture folder.

`augur` (`/Users/cort/Developer/io/augur`) and `interrogator` (`/Users/cort/Developer/io/interrogator`) both have a `docs/` tree and neither has `docs/architecture/`.

Zephyr is documented in interrogator as a secure overlay network for counter-UAS. `docs/ZEPHYR.md` marks each section `[spec]` or `[built]` and says not to cite a `[spec]` capability as something the system already does. `docs/ZEPHYR_SCOPES.md` is the scope hierarchy. Augur docs refer to the same network from the other side (`INTEROP_ZCAP.md` and the zephyr trust domain, `effector_plant_seam.md` and the interrogator proxy contract, several `INTEROP_*` files for tracks, recordings, and auth).

That split is the cross-repo case the skill references need to cover: one trailhead in the skill, and the per-repo folders do not each pretend to be the whole system.

## Research Findings

Cycle 1, 2026-12-30. Notes: `.claude/plans/arc-skill/research/codebase-scan.md` and `research/external.md`.

No Elixir-native format encodes rule vs guidance vs target. The durable outside pattern is one decision per short file, with a status that is the only brake on "we will." Long mixed documents and a red check both get implemented by an agent. This workspace already has the three forces unlabeled: guides and locked INTEROP docs and source-rule tests (rules), context overviews (guidance), and `[spec]`, draft, retiring, and phase-2 text (targets).

### Approaches Found

#### Approach 1: Three directories, one statement per file

- **Thesis**: Matches the required organization. The parent can show child skills only `rules/` and `guidance/`, and keep `targets/` out of a code-writing prompt. Each file points back at the source paragraph (`ZEPHYR.md`, an INTEROP doc). `fix-tests` already classifies before it acts.
- **Antithesis**: Ingesting `ZEPHYR.md` produces a large tree. Semi-technical contributors will not maintain frontmatter. A trailhead README can drift from the files. Three different Zephyr strands (production overlay, undeployed membership network, retiring in-app client) are easy to flatten into one target.
- **Key files**: `docs/architecture/README.md`, `docs/architecture/rules/`, `docs/architecture/guidance/`, `docs/architecture/targets/` in each repo; `plugins/io/skills/arc/SKILL.md` and `references/`.

#### Approach 2: Three files, and the parent never hands targets to a coding skill

- **Thesis**: `rules.md`, `guidance.md`, and `targets.md` under `docs/architecture/`, with `README.md` as the trailhead. Easy to read. The skill contract is the brake: plan and review prompts receive rules and guidance only. Targets are named when a review explains where the system is going.
- **Antithesis**: A long file loses adherence. Two imperatives in one section get either one followed. Ingest that dumps a spec into three big files recreates `ZEPHYR.md`. Hidden "not yet" comments are not a brake.
- **Key files**: `docs/architecture/README.md`, `rules.md`, `guidance.md`, `targets.md`; the same skill files as approach 1.

#### Approach 3: Decision log with a confirmation line

- **Thesis**: One short record per decision. Status `accepted` binds code. `proposed` does not. A confirmation line points at a check that already exists (`interrogator/test/interrogator/architecture/*`, Augur `test/source_rules/`) or says `ratchet` (expected red, do not "fix" production code). Phases are separate records, which is how a target stays distinct from today's rule.
- **Antithesis**: This is not the three categories already chosen. "We will" still reads as an order if the parent fails to filter on status. There is no first-class guidance strength. Rejected and superseded records stay in the folder an agent will read.
- **Key files**: `docs/architecture/README.md` plus `docs/architecture/decisions/NNNN-title.md`; skill files as above.

## Research Log

- Cycle 1: phoenix-patterns-analyst + web-researcher (3 approaches found)
- Cycle 1b: looked for a Rust counterpart to the elixir-phoenix skill pack. No single plugin matches the plan → work → verify → review → compound lifecycle. Closest craft packs: [po4yka/rust-skills](https://github.com/po4yka/rust-skills) (51 skills, crate architecture, lints, review) and [rewrite-rs/skills](https://github.com/rewrite-rs/skills) (28 skills, idioms plus a standards-and-spec review). Notes: `research/rust-skills.md`.

## Open Questions

- The page shape of one rule, one piece of guidance, and one target. The three categories are decided. The file format is not.
- Whether rules, guidance, and targets are the lasting categories, or a later pass splits them further.
- Which repos get a `docs/architecture/` first.
- What "current work" means in review mode.
- Which `/elixir-phoenix` skills are in the first parent set. The plugin currently has plan, review, verify, phoenix-contexts, boundaries, elixir-idioms, testing, security, and others.
- How a review names a target the code must not follow yet.
- Whether the system-wide zephyr file in the skill summarizes `ZEPHYR.md` or only points at it.

## Transcript

### Q1: For this brainstorm, is `arc` a skill we add to this plugin, so any project can run it and it writes that project's architecture folder? Or is the architecture folder for `io-plugin` itself, and the skill only describes this plugin?

**Context scan**: `plugins/io/skills/` holds `collab`, `find-customer`, `fix-tests`, `new`, `worktree`. No architecture folder in this repo.

**Answer**: the architecture folder is for reference for the arc skill (and others! if the others need architecture reference they should use the arc skill. the arc skill can also update the arhitecture but only if explicitly directed to in interactive mode, with a confirmation, also. never automatically.

**Coverage update**: Scope 0→2, How 1→1, Edge 0→1

### Q2: Should the architecture folder live in each product repo, so `/io:arc` reads that repo's folder when you run it there, with the skill itself at `plugins/io/skills/arc/`? Or is there one shared architecture folder for the whole io workspace?

**Context scan**: README says the plugin is shared across augur, interrogator, and anything under `~/Developer/io`. Skill `references/` ships with the plugin. Product docs do not.

**Answer**: yes architecture as docs/architecture/ with /docs/architecture/README.md as a trailhead and summary. also ship system wide architecture summary in the skill's references folder with a top level trailhead and other files where there are cross-repo architectural considerations, espeically interrogator<==>augur and the zephyr network.

**Coverage update**: Where 0→2, How 1→2

### Q3: Why is this skill needed?

**Context scan**: Not asked as a separate question. The user answered the open Why gap after the decision point.

**Answer**: why skill is needed: we have semi technical staff that want to contribute with ai-sourced code. we want to give them a tool to follow correct architecture and best practices.

**Coverage update**: Why 1→2

### Q4: When AI-written code follows a target but breaks a current rule, what should `arc` tell that contributor?

**Context scan**: `interrogator/docs/ZEPHYR.md` marks sections `[spec]` or `[built]` and forbids citing a spec section as behavior the system already has. Augur's written change path is a GitHub pull request.

**Answer**: we can ingest zephyr.md but i want our architecture strictly organized by (until you have better categories): rules, guidance, targets. zephyr and other info should be ingested into a structured format that the skill knows how to use

**Coverage update**: How stays 2. Ingest is in scope. The conflict question is still open. Edge stays 1.

### Q5: When AI-written code follows a target but breaks a current rule, what should `arc` tell that contributor: change the code to match the rule, or is matching the target acceptable if the review names the conflict?

**Context scan**: The elixir-phoenix plugin (3.3.8) ships skills that judge structure: `review`, `phoenix-contexts`, `boundaries`, `elixir-idioms`, `testing`, `verify`, `plan`, and others under the same plugin.

**Answer**: it should ensure the code they write is structured correctly. i want arc to be the parent process and underneath use it's knowledge plus the /elixir-phoenix skills to ensure everything is structured correclty.

**Coverage update**: Edge 1→2. What and How gain the parent relationship. Scope excludes reimplementing those skills.

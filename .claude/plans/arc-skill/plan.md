# Plan: arc skill

**Status**: COMPLETE
**Created**: 2026-12-31
**Detail Level**: standard
**Input**: `.claude/plans/arc-skill/interview.md` (COMPLETE, 12/12, 2026-12-30)

## Summary

Add `/io:arc` to the `io` plugin. It is the parent for architecture-aware work: it reads rules and guidance, keeps targets out of any code-writing prompt, and loads the existing Elixir or Rust skill packs instead of reimplementing them. This plan ships the skill, the statement format, and the small set of cross-repo reader rules the 2026-12-30 scan already established. It does not ingest `ZEPHYR.md` or create `docs/architecture/` in Augur or Interrogator.

## Scope

**In Scope:**

- `plugins/io/skills/arc/SKILL.md` with plan, review, init, and ingest modes.
- Statement format: `rules/`, `guidance/`, and `targets/`, one statement per file.
- System-wide trailhead and the reader rules that stop a child skill flattening Zephyr, the interrogator/augur seam, or Phoenix Scope.
- Register the skill on the README table, `plugin.json`, and `marketplace.json` in the same change.

**Out of Scope:**

- A statement-by-statement inventory of `ZEPHYR.md`, `ZEPHYR_SCOPES.md`, or the `INTEROP_*` docs. That is a later `/io:arc ingest`, after this skill exists, and only with confirmation.
- Creating `docs/architecture/` in `/Users/cort/Developer/io/augur` or `/Users/cort/Developer/io/interrogator`.
- Running ingest, plan, or review against a product change.
- Editing `~/.claude/rules/pstack-stack.md` or the Rust packs.
- Reimplementing `/phx:plan`, `/phx:work`, `/phx:review`, `/phx:verify`, or `/phx:full`.

## Technical Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Page shape | Three directories, one statement per file | The interview locked the categories: rules (always true), guidance (generally true), targets (future, and may conflict). A code-writing prompt can be given `rules/` and `guidance/` and can omit `targets/` by path. Approach 2 (three long files) loses that path filter, and a long file is the adherence drop the external research already recorded. Approach 3 (MADR status only) drops the three categories the interview locked. |
| Frontmatter | `kind`, `status`, `source` required | Three fields. `kind` must match the directory. `status: accepted` is the only status a code prompt may see. `source` points at the ingested doc. The skill rejects a file that omits one or whose `kind` disagrees with the directory. |
| What binds | Derived, not stored | An accepted rule or accepted guidance binds now. A target, and any proposed, superseded, or rejected file, does not. |
| Target prose | First line is `Not yet.` | A target that leaks into a prompt must not read as an order. No "We will". |
| Where the first statements live | Skill `references/` | Neither product repo has `docs/architecture/`. Cross-repo facts have no single repo home. These files are the home until a confirmed ingest moves a statement into a repo and leaves a link. |
| Writes | Explicit, interactive, confirmed | Plan and review never write architecture. `init` and `ingest` ask, show the exact paths, and write only after a yes. |
| Elixir children | Load by description, do not slash-chain | `elixir-idioms`, `phoenix-contexts`, `ecto-patterns`, `liveview-patterns`, `security`, `oban`, and `testing` are `user-invocable: false`. Arc reads them when the paths match. `boundaries` may be offered as `/phx:boundaries`. Arc never starts `/phx:work`, `/phx:review`, or `/phx:full` on its own. |
| Rust children | `~/.claude/rules/pstack-stack.md` | A Zephyr crate is Rust. Arc still applies the architecture projection, and it does not load the Elixir structure skills for `.rs` files. The owner table in that rule is the Rust pack. Arc does not copy the table. |
| Current work | The diff `/phx:review` already uses | `git diff --name-only HEAD~5` and `git diff --name-only main`. A path the user names replaces that pair. Review is read-only. |
| Conflict | The current rule wins | Code that follows a target and breaks an accepted rule is a finding: change the code to the rule. The review names the target under "Not yet" and says it is not permission. |
| Handoff | One file, then `/phx:work <path>` | Same contract as `plugins/io/skills/new/SKILL.md`. Arc does not invent a second handoff. |
| Skill name | `io:arc` | Every io skill uses `name: io:<directory>` and the same four frontmatter keys. |

## Module Structure

```
plugins/io/skills/arc/SKILL.md
plugins/io/skills/arc/references/README.md
plugins/io/skills/arc/references/statement.md
plugins/io/skills/arc/references/rules/*.md
plugins/io/skills/arc/references/guidance/README.md
plugins/io/skills/arc/references/targets/README.md
```

No `plugins/io/commands/` file. Skills are discovered from `SKILL.md` only. `outputs/` is already gitignored by `plugins/*/skills/*/outputs/`.

## Phase 1: Skill contract [COMPLETE]

- [x] [P1-T1][direct] Write `plugins/io/skills/arc/SKILL.md` — four frontmatter keys, `name: io:arc`, six iron laws, plan/review/init/ingest. Bodyguard stays in `scope-and-authz.md` only.
  **Locations**: `plugins/io/skills/arc/SKILL.md`. Copy the four-key frontmatter from `plugins/io/skills/new/SKILL.md`.
  **Frontmatter**:
  ```yaml
  name: io:arc
  description: Parent for architecture-aware work in the io workspace. Reads accepted rules and guidance, keeps targets out of code-writing prompts, and loads the Elixir or Rust skill pack that matches the files. Use when the user types /io:arc, asks whether a change fits the architecture, or asks to init or ingest docs/architecture.
  argument-hint: "plan | review | init | ingest [source]"
  allowed-tools: Read, Write, Edit, Grep, Glob, AskUserQuestion, Bash(git diff:*), Bash(git status:*), Bash(git rev-parse:*)
  ```
  **Body title**: `# /io:arc — architecture parent`
  **Iron laws to write in the skill, once each**:
  - Architecture writes happen only in `init` or `ingest`, only after `AskUserQuestion` shows the exact paths and the user says yes. Plan and review never write `docs/architecture/**` or `references/rules|guidance|targets/**`.
  - A code-writing prompt receives accepted files from `rules/` and `guidance/` only. It does not receive `targets/`, or any file whose status is not `accepted`.
  - A target is not permission to break an accepted rule. The finding tells the author to match the rule, and names the target under "Not yet".
  - Arc does not reimplement Elixir or Rust structure checks. It loads the child skill and passes the projection.
  - Arc does not start `/phx:work`, `/phx:review`, or `/phx:full`. A handoff ends with the one `/phx:work <path>` line from `/io:new`, and nothing after it.
  - One home per fact. The format lives in `references/statement.md`. The skill points at it and does not restate the field list.
  **Read path**: If the repo has `docs/architecture/README.md`, that tree is the system of record for the repo. Cross-repo statements stay in this skill's `references/` until a confirmed ingest moves one and leaves a link. Another skill that needs architecture is told to run `/io:arc`. It is not given these paths to read on its own.
  **Modes**:
  - `plan` (default): build the projection, detect the stack from the files the change will touch, load children, and stop. A change that crosses Phoenix contexts or the interrogator/augur seam is handed to `/phx:plan` with the projection in the prompt. Arc then stops. `/phx:plan` must not auto-start work.
  - `review`: read-only. Diff is `git diff --name-only HEAD~5` and `git diff --name-only main`, unless the user named a path. Judge that diff against the projection. Then point at `/phx:review` for Elixir structure. Do not fix.
  - `init`: user explicitly asked to create `docs/architecture/` in this repo. Confirm. On yes, write only `docs/architecture/README.md` (trailhead that points at the skill references for cross-repo facts), plus `rules/`, `guidance/`, and `targets/` each with a README that says nothing has been ingested. Do not copy statement bodies.
  - `ingest`: user named a source doc and said ingest. Read `references/statement.md`. Propose one file per statement. Confirm the list. Write only the confirmed files. Do not ingest `docs/published/`, `project_doc/`, or `docs/archive/` because of the directory name.
  **Stack**: Elixir when a `mix.exs` covers the file, or the file is `.ex`, `.exs`, or `.heex`. Rust when a `Cargo.toml` covers the file, or the file is `.rs` or `clippy.toml`. Both in one change: each pack on its own files. Neither: architecture projection only.
  **Elixir load order**, and only when those paths are in the change: `elixir-idioms`, then `boundaries`, then `phoenix-contexts`, then `ecto-patterns`, `liveview-patterns`, `security`, or `oban` when the paths match. After code exists: `testing`, then `/phx:verify` using the commands in that repo's `CLAUDE.md` (Augur: no cold `mix compile` against a running dev server; Interrogator: `MIX_ENV=test` and `MIX_TEST_PARTITION`, mix from `apps/interrogator`). Then read-only `/phx:review`, offered, not started. Repo text wins where a child skill disagrees, including Augur LiveComponents over the function-component default, `Augur.Scope` over Phoenix `%Scope{}`, and Interrogator `LiveAuthz` over Bodyguard. KOS has no Repo.
  **Rust**: do not load those Elixir skills. Tell the session to follow `~/.claude/rules/pstack-stack.md`. Do not paste the owner table into this skill.

- [x] [P1-T2][direct] Register `/io:arc` on every surface that already lists skills — README table also gained the missing `/io:worktree` row. `plugin.json` description and keywords, marketplace description and `architecture` tag. No `skills` array added. Pre-existing "no version" warning left as the README documents it.
  **Locations**:
  - `README.md` Skills table. Add a row for `/io:arc`. In the same edit, add the missing `/io:worktree` row. `worktree` is on disk and in the marketplace text, and absent from this table.
  - `plugins/io/.claude-plugin/plugin.json` `description` and `keywords`. Add arc. Include worktree in the description, which currently omits it. Add keywords `architecture` and `arc`.
  - `.claude-plugin/marketplace.json` plugin `description` and `tags`. The description already names worktree. Add arc. Add an `architecture` tag.
  **Pattern**: one clause per skill, the way the current sentences are written. Do not add a `skills` array. Discovery stays `plugins/io/skills/<name>/SKILL.md`.

## Phase 2: References [COMPLETE]

- [x] [P2-T1][direct] Write the trailhead and the statement format — `references/README.md` and `references/statement.md`. Field list lives only in `statement.md`.
  **Locations**:
  - `plugins/io/skills/arc/references/README.md`
  - `plugins/io/skills/arc/references/statement.md`
  **Trailhead says**: per-repo `docs/architecture/README.md` is the system of record once init has created it. Until then, `references/rules/` is the cross-repo home. Other skills call `/io:arc`. The seam inventory and `ZEPHYR.md` are not ingested. Source index for a later ingest is `.claude/plans/arc-skill/research/codebase-scan.md` section 3. The interview's Where line that calls `augur/docs/effector_plant_seam.md` the proxy contract is stale; the rule file below is the correction.
  **statement.md is the only copy of the format**:
  ```yaml
  ---
  kind: rule
  status: accepted
  source: interrogator/docs/ZEPHYR.md
  ---
  ```
  `kind` is `rule`, `guidance`, or `target`, and it matches the directory. `status` is `accepted`, `proposed`, `superseded`, or `rejected`. `source` is `<repo>/<path>` plus an optional heading. Optional keys, absent unless used: `conflicts_with` (another statement path), `check` (a test or command that already exists). A target must not put a command in `check` that an agent is told to make green. Body is one statement. A target body starts with `Not yet.`

- [x] [P2-T2][direct] Write the reader rules the scan already established, one file each — seven rule files, sourced from the docs named in the plan. `zephyr-native-client` is on the overlay strand because the ZEPHYR.md table puts it there. Deployment sentences for node and guard are dated 2026-10-27. Empty guidance and targets READMEs.
  **Locations** (each file is one statement, `kind: rule`, `status: accepted`):
  - `references/rules/spec-is-not-running.md` — do not cite a `[spec]` section as a property of the running system. Source: `interrogator/docs/ZEPHYR.md`.
  - `references/rules/built-is-not-enabled.md` — do not cite `[built]` as enabled. Scope containment and the policy fold ship behind flags that default off. Source: `interrogator/docs/ZEPHYR.md`.
  - `references/rules/zephyr-three-strands.md` — three strands stay separate: production overlay (`zephyr-cloud`, classical TLS for Guards, hybrid for clients), membership network (not deployed; `zephyr-node` is not deployed, `zephyr-guard` is QEMU only), retiring in-app overlay (`apps/zephyr_client`, `apps/zephyr_desktop`). "Session namespaces", "WebSocket through the loopback proxy", and "TLS passthrough" describe the retiring code. Source: `interrogator/docs/ZEPHYR.md`.
  - `references/rules/zephyr-which-page-wins.md` — `ZEPHYR.md` wins over `apps/interrogator/docs/ARCHITECTURE.md` for what Zephyr is. The app page wins for the server-versus-KOS supervision tree. Today's implementation meets none of the formal-verification or TPM requirements. Source: both of those files.
  - `references/rules/efficacy-doc-is-the-proxy-contract.md` — the interrogator proxy contract is `augur/docs/INTEROP_EFFECTOR_EFFICACY.md` (`coverage_provenance: interrogator_proxy`). `augur/docs/effector_plant_seam.md` is Augur's sim-to-real plant seam, not that contract. Source: those two files.
  - `references/rules/scope-and-authz.md` — `Augur.Scope` is theater and echelon visibility, not a Phoenix `%Scope{}`. Interrogator has no Scope module. Interrogator uses `LiveAuthz`, not Bodyguard. Source: `augur/lib/augur/scope.ex` and the Interrogator LiveAuthz tests named in the scan.
  - `references/rules/repo-verification-commands.md` — pass the commands from that repo's `CLAUDE.md`. Augur: do not cold-compile against a running dev server. Interrogator: `MIX_ENV=test` together with `MIX_TEST_PARTITION`, and run mix from `apps/interrogator`.
  **Also write**:
  - `references/guidance/README.md` — no guidance statements ingested.
  - `references/targets/README.md` — no targets ingested. Do not summarize a `[spec]` section into this directory.
  **Pattern**: prose under about 15 lines. No second copy of the same fact in the trailhead. The trailhead links the file.

## Phase 3: Verification [COMPLETE]

- [x] [P3-T1][direct] Check the plugin and read the skill back — `claude plugin validate .` passed with the pre-existing missing-version warning. Frontmatter keys are `name`, `description`, `argument-hint`, `allowed-tools`. No `docs/architecture/` in io-plugin, augur, or interrogator. No command file. Mix was not run.
  **Checks**:
  - From the io-plugin root, `claude plugin validate .` exits 0.
  - `plugins/io/skills/arc/SKILL.md` has exactly the keys `name`, `description`, `argument-hint`, `allowed-tools`, in that order, and `name` is `io:arc`.
  - The skill text contains the confirmation gate and the rule that code prompts omit `targets/`.
  - README, `plugin.json`, and `marketplace.json` each mention `/io:arc` or `arc`.
  - `docs/architecture/` does not exist in this repo, in augur, or in interrogator.
  - No `plugins/io/commands/` entry was added.
  **This repo has no Mix project.** Do not run `mix compile`, `mix format`, `mix credo`, or `mix test` here.

## Files to Follow as Patterns

- `plugins/io/skills/new/SKILL.md` — four frontmatter keys, iron laws, one `/phx:work <path>` line at the end of a handoff.
- `plugins/io/skills/fix-tests/SKILL.md` — a skill that classifies before it acts.
- `.claude/plans/arc-skill/research/skill-patterns.md` — registration surfaces and which phx skills are slash commands.
- `.claude/plans/arc-skill/research/codebase-scan.md` section 3 — the only source for the wording of the reader rules.
- `.claude/plans/arc-skill/research/external.md` — why the directories are the filter.

## Patterns to Follow

- Skills are directories with `SKILL.md`. The marketplace does not list them.
- "Use when" lives in `description`. There is no `when-to-use` key.
- A parent loads `user-invocable: false` skills by reading them. It does not invent `/phx:elixir-idioms`.
- Only `/phx:full` composes plan → work → verify → review. Arc points at it. Arc does not restate the chain.
- Repo `CLAUDE.md` verification commands override `/phx:verify` defaults.

## Session Handoff

- **Discovery**: Interview at `.claude/plans/arc-skill/interview.md` is the requirements. Research is `research/codebase-scan.md`, `research/external.md`, `research/skill-patterns.md`. `driver` exists on disk; the interview's skill list predates calling it out. `worktree` is missing from the README table and from `plugin.json`.
- **Decisions**: Page shape is approach 1. Approaches 2 and 3 are recorded above and are not open. The statement inventory was not done and is not this plan. The interview Where bullet that names `effector_plant_seam.md` as the proxy contract is corrected by `efficacy-doc-is-the-proxy-contract.md`.
- **Warnings**: A new session is required before `/io:arc` appears in the slash menu. Do not ingest while implementing this plan. Do not copy the Rust owner table into the skill. Do not apply `phoenix-contexts` "scopes are mandatory" to these repos.

## Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| The directory-per-statement shape is the hardest call, and it was unranked in the interview. A later ingest of `ZEPHYR.md` will be many small files. | This plan writes seven reader rules, not the inventory. Ingest confirms the file list before any write. Required frontmatter is three fields. |
| Approach 2 was the readable archive. Staff may bounce off a tree of files. | The trailhead is the page a person reads. Child prompts receive the projection, not the whole tree. |
| Approach 3 was the closest thing to an existing ADR practice. | The interview required the three categories. Status stays, as `status`, inside those directories. |
| Least sure about the seven reader rules. The scan is document-level, and a sentence can over-compress a seam. | Each file names its source. Wording stays inside what section 3 of the scan already says. The rest waits for ingest. |
| Skill references and a future `docs/architecture/` could become two homes. | Ingest moves the statement and leaves a link. Init does not copy bodies. |
| Implementer runs `/phx:verify` and cold-compiles. | Phase 3 says this repo has no Mix project, and the skill tells Augur and Interrogator sessions to use the repo commands. |

## Verification Checklist

- [x] `claude plugin validate .` passes at the io-plugin root
- [x] Skill frontmatter matches the four keys used by the other io skills
- [x] README, `plugin.json`, and `marketplace.json` all name arc
- [x] No `docs/architecture/` tree was created in io-plugin, augur, or interrogator
- [x] Mix checks are not run in this repo

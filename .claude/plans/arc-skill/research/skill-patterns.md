# Skill patterns for `/io:arc`

This repo is a Claude Code plugin, not a Phoenix app. There are no contexts, schemas, or LiveViews to follow. `arc` is not registered yet. Do not invent a command file, a second handoff protocol, or a `docs/architecture/` tree.

## 1. How an io skill is registered

### Paths

| Role | Path |
|---|---|
| Marketplace (one plugin, no per-skill list) | `/Users/cort/Developer/io/io-plugin/.claude-plugin/marketplace.json` |
| Plugin manifest (no `skills` array, no `version`) | `/Users/cort/Developer/io/io-plugin/plugins/io/.claude-plugin/plugin.json` |
| Skill source | `/Users/cort/Developer/io/io-plugin/plugins/io/skills/<dir>/SKILL.md` |
| On-demand notes | `plugins/io/skills/<dir>/references/` |
| Executables | `plugins/io/skills/<dir>/scripts/` |
| Run artifacts (gitignored) | `plugins/io/skills/<dir>/outputs/` via `.gitignore` line `plugins/*/skills/*/outputs/` |
| Human index | `/Users/cort/Developer/io/io-plugin/README.md` Skills table |
| SessionStart hook (collab only, not skill discovery) | `/Users/cort/Developer/io/io-plugin/plugins/io/hooks/hooks.json` |

Marketplace `plugins[0].source` is `./plugins/io`. Skills are not named in `marketplace.json` or `plugin.json`. README Layout says discovery is `plugins/io/skills/<name>/SKILL.md`, one directory per skill. Validate with `claude plugin validate .`. An unpushed `SKILL.md` is invisible to a GitHub-sourced marketplace until the marketplace is pointed at the local clone.

`plugin.json` has `name` `io`, a prose `description` that names slash commands, `keywords`, and `author`. It does not list skill files.

### Skill directories on disk

`collab`, `driver`, `find-customer`, `fix-tests`, `new`, `worktree`.

### Frontmatter keys (every `plugins/io/skills/*/SKILL.md`)

There is no `when-to-use` key. "Use when …" is a sentence inside `description`. Every skill uses exactly these four keys, in this order:

- `name` — `io:<directory>`, which is the slash form `/io:<directory>`
- `description` — one paragraph; must say when to run it, including the slash form
- `argument-hint` — short argument shape
- `allowed-tools` — tool allowlist

No `effort`, `user-invocable`, or `paths` keys. Title in the body is `# /io:<directory> — …` except `worktree`, whose title is `# Augur Worktree Lifecycle`.

Quoted `name` values:

- `io:collab`
- `io:driver`
- `io:find-customer`
- `io:fix-tests`
- `io:new`
- `io:worktree`

### Who mentions which skill

| Surface | Lists |
|---|---|
| README table | `/io:new`, `/io:collab`, `/io:fix-tests`, `/io:find-customer`, `/io:driver` |
| `plugin.json` `description` | `/io:new`, `/io:collab`, `/io:fix-tests`, `/io:find-customer`, `/io:driver` |
| `plugin.json` `keywords` | augur, customer-discovery, prospecting, testing, flaky-tests, exunit, handoff, context, session, collab, messages, session-register, driver, simulator |
| `marketplace.json` plugin `description` | find-customer, fix-tests, new, **worktree**, collab, driver |
| `marketplace.json` `tags` | augur, customer-discovery, prospecting, testing, handoff, **worktree** |

**Missing:** `worktree` is on disk and in the marketplace description and tags. It is absent from the README skill table, from `plugin.json` `description`, and from `plugin.json` `keywords`. That is the previously omitted skill. A new skill that only adds `SKILL.md` will run, but the human index and the plugin blurb will omit it the same way unless those three strings are updated. The marketplace description and tags should be updated in the same change so the three surfaces do not drift again.

## 2. How `/io:new` hands work to `/phx:work`

File: `/Users/cort/Developer/io/io-plugin/plugins/io/skills/new/SKILL.md`.

`arc` must not invent another handoff. Copy this.

One file, not a bundle. The description says "produce ONE self-contained context file". The body says "Output is **one file path**." Three cases, one of which applies:

| Situation | The one file |
|---|---|
| Work maps onto an existing `/phx:plan` whose state is current | that `plan.md`, after refreshing checkboxes and appending one scratchpad entry |
| A plan exists but this work sits outside it | one new `handoff-<topic>.md` in the plan directory, cross-linked both ways |
| No plan covers the work | one new `.claude/plans/<slug>/plan.md` (plus `scratchpad.md` in that dir) |

`/phx:work` executes checkboxes. Remaining work is `- [ ] [Pn-Tm][agent] …`. A prose-only file is not a work input. If the file has no unchecked task, it is not finished. Do not rewrite a plan another session is executing; new instructions go in the one handoff file.

Iron law 7: "End with one copyable line and nothing after it."

Step 6, last output, on its own, nothing after it. Exact line:

```
/phx:work <path-to-file>
```

Path form: repo-relative when the next session starts at the repo root; absolute when the work spans repos. The description's shorter form of the same line is `` `/phx:work <path>` ``.

## 3. How phx skills say a parent should call them

Skill root: `/Users/cort/.claude/plugins/marketplaces/oliver-kriska/plugins/elixir-phoenix/skills/`.

Slash workflow skills are user-invocable (they omit `user-invocable`). Reference skills set `user-invocable: false` and have no Usage block. A parent reads those when the description matches. It does not tell the user to run them, and it does not treat them as phases.

Do not auto-chain. `plan` never starts `work`. `work` never starts `review`. Only `full` composes the chain, and it refuses to re-plan an existing plan path.

### plan

`skills/plan/SKILL.md`. `name: plan`. Description: plan features spanning multiple domains; use when designing interconnected systems or converting review findings into tasks.

```
/phx:plan Add user avatars with S3 upload
/phx:plan .claude/plans/notifications/reviews/notifications-review.md
/phx:plan Implement notifications --depth deep
/phx:plan .claude/plans/auth/plan.md --existing
```

Integration: `/phx:plan {feature}` then optional `/phx:plan --existing`, then **ASK USER** before `/phx:work .claude/plans/{feature}/plan.md`, then `/phx:review` → `/phx:compound`. Iron law: never auto-start `/phx:work`. After the plan file exists, stop. If the user picks "Start in fresh session", print `/new`, then either:

```
/phx:work .claude/plans/{slug}/plan.md
/phx:full .claude/plans/{slug}/plan.md
```

Plans land at `.claude/plans/{slug}/plan.md`. Research writes under `.claude/plans/{slug}/research/`. Scratchpad is `.claude/plans/{slug}/scratchpad.md`. When the input is a review file, convert findings to tasks; do not re-research them.

### work

`skills/work/SKILL.md`. `name: work`. Description: execute plan tasks after `/phx:plan`, or `--continue` to resume. Use when a plan file already has checkboxes.

```
/phx:work .claude/plans/user-auth/plan.md
/phx:work .claude/plans/user-auth/plan.md --from P2-T3
/phx:work --skip-blockers
/phx:work
```

This is the only execution entry `/io:new` prints. Checkboxes are the state. Read `scratchpad.md` before implementing. Never auto-proceed to `/phx:review`. On completion, ask: `/phx:review` (recommended), `/phx:brief`, commit, or continue. With blockers, offer `/phx:plan` or `/phx:review`. Integration: `/phx:plan` → `/phx:work` → `/phx:review` → `/phx:compound`, and ask before each transition.

### review

`skills/review/SKILL.md`. `name: review`. Description: review changes before committing; use when asked to review a change, component, diff, or PR. Read-only. Do not fix.

```
/phx:review
/phx:review test|security|oban|deploy|iron-laws
/phx:review .claude/plans/auth/plan.md
/phx:review --no-requirements
/phx:review --codex
```

On BLOCKED or REQUIRES CHANGES, offer `/phx:triage`, or `/phx:plan .claude/plans/{slug}/reviews/{feature}-review.md` (pass the review path, not a re-description). On pass, suggest `/phx:compound` and `/phx:learn-from-fix`. Always offer both `/phx:plan` and `/phx:work`. Integration: `/phx:plan` → `/phx:work` → `/phx:review` → blocked: `/phx:triage` or `/phx:plan`; pass: `/phx:compound`.

### verify

`skills/verify/SKILL.md`. `name: verify`. Description: compile, format, and test in one loop; use after implementation, before PRs, or after fixing bugs. No argument examples.

Usage: run `/phx:verify`. Discovery is automatic from `mix.exs` and `.check.exs`. Core checks run in order. Extra E2E or coverage commands are offered, not assumed. Commit only after the chosen checks pass. `full` is what inserts this between work and review.

### full

`skills/full/SKILL.md`. `name: full`. Description: deliver a large cross-domain feature through planning, implementation, verification, and review. Use when several coordinated workflows must ship together. **Not** for an existing plan; use `/phx:work`.

```
/phx:full Add user authentication with magic links
/phx:full … --max-cycles 5
/phx:full … --codex
```

Wrong-input guard: if the argument is `.claude/plans/*/plan.md`, do not re-plan. Say so and run `/phx:work {path}`.

Composition, exact:

```
/phx:full = /phx:plan → /phx:work → /phx:verify → /phx:review → (fix → /phx:verify) → /phx:compound
```

`arc` should not restate this chain inside the io plugin. If the user wants the whole Phoenix cycle, point at `/phx:full`. If a plan file already exists, point at `/phx:work <path>` the way `/io:new` does.

### boundaries

`skills/boundaries/SKILL.md`. `name: boundaries`. Description: analyze context boundaries and coupling via `mix xref`; use when checking cross-context calls, validating dependencies, before splitting modules, or reviewing architecture.

```
/phx:boundaries
/phx:boundaries --assess
/phx:boundaries --fix
```

It suggests fixes. It does not apply a boundary refactor by itself. Next steps it tells the parent to offer: `/phx:plan` (3+ issues), `/phx:quick` (one violation), `/phx:review`.

### elixir-idioms

`skills/elixir-idioms/SKILL.md`. `name: elixir-idioms`. `user-invocable: false`. No Usage section and no `/phx:elixir-idioms` examples.

Description, which is the whole call contract: "OTP/BEAM patterns and Elixir idioms — GenServer, Supervisor, Task, Registry, pattern matching, with chains, pipes. Use when designing processes or debugging BEAM issues."

A parent loads this skill when writing or debugging BEAM code. It does not appear in the plan → work → review line.

### phoenix-contexts

`skills/phoenix-contexts/SKILL.md`. `name: phoenix-contexts`. `user-invocable: false`. No Usage section.

Description: "Phoenix context design — creating/splitting contexts, Scope (1.8+), Ecto.Multi, PubSub, routers, plugs, controllers. Use when editing contexts, routers, or designing boundaries."

Ash note in the body: `Ash.Domain` replaces Phoenix contexts for data access; use `ash-framework` instead. Not a workflow phase. Not relevant to registering `arc` unless `arc` is editing Phoenix context code, which this plan is not.

### testing

`skills/testing/SKILL.md`. `name: testing`. `user-invocable: false`. `paths` auto-attach `test/**/*_test.exs`, `test/support/**/*.ex`, and `**/*factory*.ex`. No Usage section.

Description: "Write or repair Elixir tests with ExUnit, sandbox isolation, async reliability, Mox, ExMachina, and LiveViewTest. Use for test files, test setup, or failing/flaky tests. NOT for investigating an application bug outside the test suite."

Parents do not slash-invoke it. Failing-suite triage in this plugin is `/io:fix-tests`. Post-implementation compile/format/test is `/phx:verify`. Writing a test file loads `testing` because of `paths`.

## 4. Paths that do not exist

Confirmed absent under `/Users/cort/Developer/io/io-plugin` (filesystem find, not gitignore):

- `plugins/io/skills/arc/` — absent
- any `docs/architecture` path — absent
- any directory named `commands` — absent
- any directory named `arc` — absent

Augur and Interrogator application trees were not scanned.

## 5. Command markdown

None. There is no `plugins/io/commands/`, no `commands/*.md`, and no skill list inside `plugin.json`. A new skill is registered by adding `plugins/io/skills/arc/SKILL.md`. Optional `references/` and `scripts/` sit beside it. `outputs/` is for runs and is gitignored. The SessionStart hook is only for collab; `arc` must not add a hook to become visible.

Also update, so `arc` is not the next omitted name:

- `README.md` Skills table, one row `/io:arc`
- `plugins/io/.claude-plugin/plugin.json` `description` (and `keywords` if the other skills' topics are mirrored there)
- `.claude-plugin/marketplace.json` plugin `description` and `tags`

## Conventions the plan must copy

1. Skill dir: `plugins/io/skills/arc/SKILL.md`. Command: `/io:arc`. Frontmatter `name: io:arc`.
2. Frontmatter keys, only these, in this order: `name`, `description`, `argument-hint`, `allowed-tools`.
3. Put "Use when the user types `/io:arc` or …" inside `description`. Do not add a `when-to-use` key.
4. Do not add `commands/*.md`, a `skills` array, or a hook.
5. Do not invent a handoff. One self-contained file. Last line, nothing after it: `/phx:work <path-to-file>`.
6. That file must contain `- [ ] [Pn-Tm][agent] …` tasks or `/phx:work` has nothing to execute.
7. Do not auto-start `/phx:work`, `/phx:review`, or `/phx:full`. `full` is the only composer, and an existing plan path goes to `/phx:work`, not back through `plan`.
8. `elixir-idioms`, `phoenix-contexts`, and `testing` are reference skills (`user-invocable: false`). Do not put them in a slash pipeline.
9. Update README, `plugin.json` description, and marketplace description together. `worktree` is the proof that a `SKILL.md` alone still leaves the index wrong.
10. Do not create `docs/architecture/` in this repo. It is not how these skills store rules. On-demand rules live in `skills/<name>/references/`.

---
name: io:arc
description: Parent for architecture-aware work in the io workspace. Reads accepted rules and guidance, keeps targets out of code-writing prompts, and loads the Elixir or Rust skill pack that matches the files. Use when the user types /io:arc, asks whether a change fits the architecture, or asks to init or ingest docs/architecture.
argument-hint: "plan | review | init | ingest [source]"
allowed-tools: Read, Write, Edit, Grep, Glob, AskUserQuestion, Bash(git diff:*), Bash(git status:*), Bash(git rev-parse:*)
---

# /io:arc — architecture parent

`/io:arc` keeps a change on the architecture. It reads accepted rules and guidance, keeps targets out of any prompt that writes code, and loads the Elixir or Rust pack that matches the files. It does not reimplement those packs.

`$ARGUMENTS` is `plan`, `review`, `init`, or `ingest [source]`. A change described with no mode word is `plan`. A request to review a diff is `review`.

## Iron laws

1. Plan and review never write `docs/architecture/**` or `plugins/io/skills/arc/references/rules/**`, `guidance/**`, or `targets/**`. `init` and `ingest` write only after `AskUserQuestion` lists the exact paths and the user confirms.
2. A prompt that writes or reshapes code receives accepted files in `rules/` and `guidance/` only. Omit `targets/` and any file whose `status` is not `accepted`.
3. A target is not permission to break an accepted rule. The finding says to match the rule, and names the target under a "Not yet" heading.
4. The statement format lives in `references/statement.md`. Point at that file. Do not copy its field list into this skill or into a second doc.
5. Do not start `/phx:work`, `/phx:review`, or `/phx:full`. When the user is ready to implement a plan file, the last line of the reply is `/phx:work <path>` and nothing follows it. To run the whole Phoenix cycle, point at `/phx:full` and stop.
6. Another skill that needs architecture is told to run `/io:arc`. Do not hand it these paths to read on its own.

## What to read

1. `references/README.md`, then `references/statement.md`.
2. If the current repo has `docs/architecture/README.md`, that tree is the system of record for the repo. Cross-repo statements stay in this skill's `references/` until ingest moves one and leaves a link.
3. Build the projection from accepted `rules/` and accepted `guidance/` in both places. If `kind` disagrees with the directory, or `kind`, `status`, or `source` is missing, name the file and stop. Do not guess a repair.

## Stack

Detect the stack from the files the change touches.

- Elixir: a `mix.exs` covers the file, or the file is `.ex`, `.exs`, or `.heex`.
- Rust: a `Cargo.toml` covers the file, or the file is `.rs` or `clippy.toml`.
- Both: each pack on its own files.
- Neither: the projection only.

## Mode: plan

1. Build the projection.
2. For Elixir files, read the child skill when its description matches the change, in this order: `elixir-idioms`, then `boundaries`, then `phoenix-contexts`. Then `ecto-patterns`, `liveview-patterns`, `security`, or `oban` when the paths match. Those skills are `user-invocable: false`, except `boundaries`, which may be offered as `/phx:boundaries`. Read them. Do not invent slash names for the others.
3. Where a child skill disagrees with the projection or with the repo's `CLAUDE.md`, the projection and the repo win. Follow `references/rules/scope-and-authz.md` and `references/rules/repo-verification-commands.md`. Do not add a Repo to KOS. Augur favors LiveComponents where `liveview-patterns` favors function components.
4. For Rust files, do not load the Elixir skills. Follow `~/.claude/rules/pstack-stack.md`. Do not paste that table into this skill.
5. A change that crosses Phoenix contexts, or the interrogator/augur seam, goes to `/phx:plan` with the projection in the prompt. Then stop.
6. A smaller structural change: write one plan file of `- [ ] [Pn-Tm][agent]` tasks. Copy verification commands from the repo `CLAUDE.md`. Then print the handoff line from iron law 5.

## Mode: review

Read-only. Do not edit code or architecture.

Current work is `git diff --name-only HEAD~5` and `git diff --name-only main`, unless the user named a path. Judge that diff against the projection. A diff that follows a target and breaks an accepted rule is sent back to the rule, and the target is named under "Not yet".

For Elixir structure after that, point at `/phx:review`. Do not run it.

## Mode: init

Only when the user asked to create `docs/architecture/` in this repo.

Confirm with `AskUserQuestion`, showing the paths. On yes, write only:

- `docs/architecture/README.md`, a trailhead that points at this skill's `references/README.md` for cross-repo facts and says the seam inventory is not ingested.
- `docs/architecture/rules/README.md`, `guidance/README.md`, and `targets/README.md`, each saying nothing has been ingested.

Do not copy statement bodies out of this skill.

## Mode: ingest

Only when the user named a source doc and said ingest.

Refuse `docs/published/`, `project_doc/`, and `docs/archive/` as sources. The directory name is not a reason to ingest them.

Read `references/statement.md`. Propose one file per statement. `AskUserQuestion` with the path list before any write. Write only the confirmed files.

A statement that already lives in this skill's `references/` moves: write it into the repo tree the user named, and replace the skill copy with a link to the new path.

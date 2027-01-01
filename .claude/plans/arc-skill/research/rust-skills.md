# Rust counterparts to oliver-kriska/claude-elixir-phoenix

Looked up 2026-12-30. The Elixir plugin is a lifecycle (brainstorm, plan, work, verify, review, compound), 51 skills, 26 specialist agents, and hooks. No Rust plugin found has that lifecycle.

## Closest

### po4yka/rust-skills

https://github.com/po4yka/rust-skills

51 skills in 7 bundles (language, design, build, testing, concurrency, production, ffi). Claude marketplace install, pin with `#v0.7.0`. Each skill is a reference sheet with commands and thresholds, and the Rust samples are type-checked in CI.

Maps onto the child skills `arc` would call:

| Elixir/Phoenix | Rust skill |
|---|---|
| elixir-idioms | `rust-discipline`, `rust-borrow-semantics`, `rust-code-style` |
| boundaries / phoenix-contexts | `rust-crate-architecture` (workspace layering, dependency direction, crate vs module) |
| testing | `rust-tdd`, `rust-test-tools` |
| verify | `rust-lints`, `cargo-workflows` |
| review | `rust-review` |
| security / deps | `rust-security` |

The full catalog is about 9,900 tokens of skill listings. The author says to install one bundle. The design bundle is the one that matches "structured correctly."

### rewrite-rs/skills

https://github.com/rewrite-rs/skills

28 skills. Judgment in prose, not a command catalog. Claude marketplace: `/plugin marketplace add rewrite-rs/skills` then `/plugin install rewrite-rs-skills@rewrite-rs`.

The review skill is the useful one for `arc`: `rust-code-review` reviews a diff on two axes, standards and spec. That is the rule-versus-target split. `idiomatic-rust`, `ownership-not-clone`, `rust-errors`, and `type-driven-design` are the idiom layer. `rust-skills-map` is a router. `rust-testing` covers tests.

## Smaller, not the pack

- morganlinton/BeautifulRust. Three skills (`rust-best-practices`, `rust-review`, `rust-port`) plus a clippy config that denies warnings. A lint floor, not a skill system. https://github.com/morganlinton/BeautifulRust
- leonardomso/rust-skills. One skill, about 265 rules. Not a plugin lifecycle.
- onsails/skills `rust-dev`. Fail-fast standards and a review agent. Small.
- eschwim/claude-rust-best-practices. One auto-loaded style skill, from the Apollo handbook.

## What is missing in all of them

No plan, work, or compound workflow. No specialist-agent fan-out. No hook set that blocks a command the way the Elixir Iron Laws do. `arc` stays the parent. For Elixir it calls the Elixir/Phoenix skills. For Rust it calls the superset below.

## Superset

Installed 2026-12-30 into Grok, pinned:

- `po4yka/rust-skills` v0.7.0 as `rust-skills-design-976ca06a`
- `rewrite-rs/skills` v0.2.0 as `rewrite-rs-skills`
- `morganlinton/BeautifulRust` v1.6.0 as `beautiful-rust`

`~/.claude/rules/pstack-stack.md` is the owner table. One skill owns each decision. The same three plugins are installed in Claude Code so pstack can read them: `rust-skills@rust-skills` v0.7.0, `rewrite-rs-skills@rewrite-rs` v0.2.0, `beautiful-rust@beautiful-rust` v1.6.0. Grok disables the Claude `rust-skills` plugin so the po4yka catalog is not listed twice. Losers are unloaded by renaming `SKILL.md` to `SKILL.md.off` where a name disable would also hide the owner. A plugin update restores those files. BeautifulRust's three prose skills are off. Its `lints/lints.toml` and `lints/clippy.toml` are the lint floor `rust-lints` installs. The rule still sends Rust work at the Rust packs and Elixir work at `phx`.

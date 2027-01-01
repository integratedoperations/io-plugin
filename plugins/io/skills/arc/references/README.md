# Architecture

`/io:arc` is the reader. Other skills call `/io:arc`. They do not open this folder on their own.

## System of record

When a repo has `docs/architecture/README.md`, that tree is the system of record for that repo. This folder holds cross-repo statements until `/io:arc ingest` moves one into a repo and leaves a link here.

No product repo has `docs/architecture/` yet.

## Format

[statement.md](statement.md)

## Accepted rules

- [Do not cite spec as running](rules/spec-is-not-running.md)
- [Built is not switched on](rules/built-is-not-enabled.md)
- [Three Zephyr strands](rules/zephyr-three-strands.md)
- [Which Zephyr page wins](rules/zephyr-which-page-wins.md)
- [Efficacy doc is the proxy contract](rules/efficacy-doc-is-the-proxy-contract.md)
- [Scope and LiveAuthz](rules/scope-and-authz.md)
- [Repo verification commands](rules/repo-verification-commands.md)

## Guidance and targets

[guidance/README.md](guidance/README.md) — none ingested.

[targets/README.md](targets/README.md) — none ingested.

## Not ingested

`ZEPHYR.md` section bodies and the interrogator/augur seam inventory are not statements here. The source index for a later ingest is section 3 of `io-plugin/.claude/plans/arc-skill/research/codebase-scan.md`. That scan is not itself a rule.

A brainstorm note called `augur/docs/effector_plant_seam.md` the proxy contract. The correction is [efficacy-doc-is-the-proxy-contract.md](rules/efficacy-doc-is-the-proxy-contract.md).

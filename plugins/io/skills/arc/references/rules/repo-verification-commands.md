---
kind: rule
status: accepted
source: augur/CLAUDE.md
---

Pass the verification commands from the repo's `CLAUDE.md`.

Augur: do not run a cold `mix compile` against a running dev server. That bumps `compile.lock` and wedges Tidewave until a BEAM restart. Tests use `MIX_TEST_PARTITION`.

Interrogator: run mix from `apps/interrogator`. Tests need both `MIX_ENV=test` and `MIX_TEST_PARTITION`. Setting the partition alone hits the dev database. `mix precommit` is the pre-commit alias. Do not leave a process parked under `Interrogator.TaskSupervisor` past the end of a test.

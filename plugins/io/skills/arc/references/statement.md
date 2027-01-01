# Statement format

One statement per file. The directory is `rules/`, `guidance/`, or `targets/`.

```yaml
---
kind: rule
status: accepted
source: interrogator/docs/ZEPHYR.md
---
```

`kind` is `rule`, `guidance`, or `target`, and it matches the directory. `status` is `accepted`, `proposed`, `superseded`, or `rejected`. `source` is `<repo>/<path>` plus an optional heading.

An accepted rule or accepted guidance binds the current code. A target, and any file that is not `accepted`, does not. That is derived from `kind` and `status`. It is not a stored field.

Optional, and absent unless used:

- `conflicts_with` — path of another statement
- `check` — a test or command that already exists

A target must not name a `check` the agent is told to make green.

The body is one statement. A target body starts with `Not yet.`

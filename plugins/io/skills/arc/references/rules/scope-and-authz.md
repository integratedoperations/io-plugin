---
kind: rule
status: accepted
source: augur/lib/augur/scope.ex
---

`Augur.Scope` is the theaters a caller may read, their echelon visibility, and which search types they may see. It is built only on the server. It is not a Phoenix scope struct.

Interrogator has no Scope module. An authenticated LiveView gets `InterrogatorWeb.LiveAuthz.attach/1`, which re-reads the account before every `handle_event`. A LiveView that calls `LiveAuthz.authorize/1` itself fails a test. A LiveComponent opens each event with that call. Do not add Bodyguard.

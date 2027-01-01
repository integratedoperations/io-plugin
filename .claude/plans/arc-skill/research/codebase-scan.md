# Codebase scan — architecture docs for a future `io:arc` skill

Read-only scan on 2026-12-30 of `io-plugin`, `augur`, and `interrogator`, plus Elixir/Phoenix skill frontmatter under `/Users/cort/.grok/marketplace-cache/cd48a3fd39046b71/plugins/elixir-phoenix/skills/`. Neither app uses Ash (`mix.exs` has no `:ash`). Phoenix versions recorded in each repo's plugin block: Augur 1.8.5, Interrogator 1.8.3. That does **not** mean Phoenix 1.8 `%Scope{}` is in use (see constraints).

`docs/architecture/` does not exist at `augur/docs/architecture`, `interrogator/docs/architecture`, or `interrogator/apps/interrogator/docs/architecture`. There is no `plugins/io/skills/arc/` yet.

## 1. Existing patterns that could be extended

### io plugin skill shape

Layout is already specified in `/Users/cort/Developer/io/io-plugin/README.md`: one skill per `plugins/io/skills/<name>/SKILL.md`, optional `references/` loaded only when the skill says to read them, optional `scripts/`. Frontmatter on every skill is `name: io:<slug>`, a long `description` (trigger text), `argument-hint`, and `allowed-tools`.

The only skill that already uses on-demand references is `plugins/io/skills/find-customer/SKILL.md`. It points at `references/research-framework.md` and `references/report-artifact.md` with an explicit "read this before doing X" rule. That is the pattern for a system-wide trailhead at `plugins/io/skills/arc/references/`, not a second copy of repo docs inside the skill.

`plugins/io/skills/new/SKILL.md` is the closest parent-of-Phoenix skill:

- It emits one self-contained file and prints `/phx:work <path>`. It does not implement the Phoenix work itself.
- It already encodes the two-repo cwd rule: interrogator is an umbrella and mix runs from `apps/interrogator/`; augur mix runs from the repo root. Cross-repo work must name absolute paths.
- "Read first" is an ordered path list with a one-line why. That is the trailhead shape, just per handoff rather than per repo.
- It refuses to rewrite a plan another session is executing, and it verifies state with git instead of memory. Arc's "do not edit architecture unless the user asks, interactively, and confirms" is the same refusal pointed at docs.

`plugins/io/skills/fix-tests/SKILL.md` classifies before acting (regression / stale / flaky) and will not pick a resolution from the label alone. Arc should classify a source paragraph as rule / guidance / target the same way, and refuse to merge classes.

`plugins/io/skills/collab/SKILL.md` and the SessionStart hook are the cross-session register, not an architecture index. Do not overload them.

`plugins/io/skills/worktree/SKILL.md` exists (`/io:worktree`, Augur-only ports and databases) but is omitted from the README skill table and from `plugins/io/.claude-plugin/plugin.json` `description`. A new skill has to update both or it will not be discoverable the way the others are.

### Where architecture actually lives today

There is no single trailhead. Canonical pointers are in each repo's `CLAUDE.md` / `AGENTS.md` (interrogator keeps them in sync) and in a few docs that declare precedence.

**Interrogator — plugin architecture (current, enforced in prose).**

- Umbrella root `CLAUDE.md` "Driver Architecture (READ FIRST)" and `apps/interrogator/docs/SYSTEM_MANIFESTS.md`. Principle: core and web must not name a plugin; adding a system is a folder; a branch on a system id is a bug. If the overview and a guide disagree, **the guide wins**. If core, web, or Augur disagree with the guides, the guides win and the code is the bug.
- Guides named in that order: `apps/interrogator/docs/drivers/SENSOR_LINK_GUIDE.md`, `EFFECTOR_LINK_GUIDE.md`, `simulators/SIMULATOR_GUIDE.md`, plus `INTEROP_TRACK_COVARIANCE.md`, then umbrella `docs/ZEPHYR.md`.
- `apps/interrogator/docs/ARCHITECTURE.md` is the supervision tree, data flow, and the server-vs-KOS storage split (`INTERROGATOR_MODE`). Its own extension-contract section repeats "if this document and a guide disagree, the guides win." It is a description of the running app, not `docs/architecture/README.md`. The umbrella README links it and `docs/ZEPHYR.md` as the two architecture entries.
- Local rules that are actually tests, not essays: `apps/interrogator/test/interrogator/architecture/*` (catch-all rescue, sleep in tests, canonical commands, serial lines, KOS diode owner, atomic file). `CLAUDE.md` quotes the failing test path next to each rule.

**Interrogator — Zephyr (spec and built, deliberately mixed in one file).**

- `docs/ZEPHYR.md` and `docs/ZEPHYR_SCOPES.md` are the normative pair. Every section is marked **[spec]** or **[built]**. The status block says not to cite a [spec] capability as an existing property.
- `ZEPHYR_SCOPES.md` adds: markers audited 2026-09-08; a **[built]** section is implemented and under test but is not necessarily switched on (`mesh_scope_mode` / `mesh_policy_mode` default `off`). Normative MUST/SHOULD/MAY text must not name a language, framework, product, or org chart. The echelon mapping is not part of the spec; it belongs to the reference server as `docs/echelon_scope_mapping.md`.
- That mapping file is in **augur**: `augur/docs/echelon_scope_mapping.md`. It repeats the [spec]/[built] convention and says Zephyr knows nothing about battalions.
- `docs/ZEPHYR.md` "What exists today [built]" (as of 2026-10-27) splits three strands that share the name: the **overlay** (`zephyr-cloud` running in production, `zephyr-native-client`), the **membership network** (`zephyr-node` not deployed, `zephyr-guard` QEMU only), and the **legacy in-app overlay** in this umbrella (`apps/zephyr_client`, `apps/zephyr_desktop`, tunnel, desktop), marked **retiring** and frozen. `zephyr-drivers` is proposed and not created. The Tailscale-replacement decisions in that section are explicitly "none of that is built yet."
- Naming that must survive ingestion: **KOS** is the sealed variant/OS; **"Zephyr appliance"** is the operator-facing device from `/admin/zephyr-build`; the **zephyr overlay network** is the larger thing. `ARCHITECTURE.md` and both `CLAUDE.md` files say this. `docs/plans/zephyr-edge-roadmap.md` and `docs/design/zephyr-meta/meta-plan.md` are plans, not the spec.

**Augur — contracts in `CLAUDE.md`, not a context map.**

`augur/CLAUDE.md` "Cross-Repo Contracts" is the working index. Each bullet names a doc and the invariant (Augur is sensor-blind / shape-blind; no per-driver paths). Covered there:

- `../interrogator/apps/interrogator/docs/INTEROP_TRACK_COVARIANCE.md` (the one contract whose canonical file lives in interrogator)
- `docs/INTEROP_EFFECTOR_EFFICACY.md`
- `docs/INTEROP_SENSOR_COVERAGE_PROFILE.md`
- `docs/INTEROP_ADSB_MARKERS.md`
- `docs/INTEROP_DELEGATED_DEVICE_ENROLLMENT.md`
- `docs/INTEROP_ZCAP.md`
- `docs/INTEROP_OTLP_TELEMETRY.md`
- `docs/INTEROP_MCP.md`
- `docs/BUILD_MANAGEMENT.md`

Augur `CLAUDE.md` does **not** list every `INTEROP_*.md`. Also present and easy to miss: `INTEROP_ACOUSTIC_STREAM.md`, `INTEROP_DETECTION_CLASS.md`, `INTEROP_INTERROGATOR_AUTH.md`, `INTEROP_SENSOR_COVERAGE.md`, `INTEROP_THREAT_MEDIA.md`, `INTEROP_TITAN_SV_FIELDS.md`.

Interrogator-side wire docs, under `apps/interrogator/docs/`, not the umbrella: `INTEROP_COVERAGE_GEOMETRY.md`, `INTEROP_OPTICS_MEDIA.md`, `INTEROP_RADAR_VIDEO.md`, `INTEROP_TRACK_COVARIANCE.md`.

`docs/INTEROP_INTERROGATOR_AUTH.md` calls itself the authoritative live auth model and says Sanctum-era JWT moduledocs are **dormant**. Live M2M is v2 canonical request signatures (v3 hybrid, v1 still accepted and still emitted by sealed KOS images). `CLAUDE.md` "API Authentication" still says machine-to-machine uses JWT via `Authorization: Bearer`. The INTEROP doc wins for "what is live"; the CLAUDE sentence is a miscitation hazard.

`docs/effector_plant_seam.md` is **not** the interrogator proxy contract. It is the sim-to-real-vehicle seam: pure `Augur.Effector.Plant` / `Guidance` / `ProNav`, `InternalKinematicPlant` now, `RealHammerheadPlant` "Phase 2, not built." The only interrogator link in that file is the provenance atom `interrogator_proxy`, which points at `docs/INTEROP_EFFECTOR_EFFICACY.md`. The safety rule in the same file is current, not future: a simulated effector must never fire a real action (`real_effector?/1` is `source_type != "simulated"`, and `manual` effectors are real).

Other Augur architecture-shaped docs, none of them a trailhead:

- `docs/ontology.md` — semi-flat entity list (schemas, processes). Guidance, and likely stale relative to code.
- `docs/SIMULATION_ARCHITECTURE.md` — UAV vs unit simulation data flow. Separate from the plant seam and from Interrogator's UAV world (`CLAUDE.md` "Simulation world").
- `docs/SWARM_ARCHITECTURE.md` — status **active**, with module names. A swarm is observed, never intercepted.
- `docs/pki/ARCHITECTURE.md` — CAC/YubiKey design principles. Overlaps ZCAP and `INTEROP_INTERROGATOR_AUTH` but is not the live listener contract.
- `docs/published/` — operator/runbook material (for example mobile pairing). Not an architecture index.
- `project_doc/*architecture*` — older chat/search writeups. Do not promote them to trailhead.
- `docs/archive/` — retired. Do not ingest as current.
- Augur source rules under `test/source_rules/` are cited inline in `CLAUDE.md` (canonical commands, catch-all rescue, test-owned processes, outbound links, antimeridian, theater subscriptions, disconnected-mount queries). Same pattern as interrogator's architecture tests.

### Precedence already in the docs (the three layers, unnamed)

The future skill's three layers already exist as conventions. They are not labeled rules / guidance / targets.

| Layer | What it means here | Where it shows up |
|---|---|---|
| Rules (always true) | Violating them is a bug, often a failing test or an explicit "this doc wins, the code is the bug" | Plugin guides over `SYSTEM_MANIFESTS.md` and `ARCHITECTURE.md`; locked wire docs (`INTEROP_TRACK_COVARIANCE.md` status **locked**); `INTEROP_INTERROGATOR_AUTH.md` over dormant moduledocs; source-rule tests; simulated-vs-real effector filter; Gleam geometry single source (`augur/CLAUDE.md`); ZCAP allow-list and "never trust a header" |
| Guidance (generally true) | How the system is built today, useful, allowed to be incomplete | Context overviews in both `CLAUDE.md` files; `ARCHITECTURE.md` supervision tree (server variant); `ontology.md`; `SWARM_ARCHITECTURE.md`; active INTEROP docs that name modules but are not tagged locked |
| Targets (future, may contradict today's rules) | Marked not-built, draft, retiring, or phase-2 | `[spec]` sections; `[built]` but mode `off`; retiring `zephyr_client` overlay; `RealHammerheadPlant`; `INTEROP_SENSOR_COVERAGE.md` status **draft** (Augur implemented, Interrogator emit not started); `INTEROP_COVERAGE_GEOMETRY.md` status "Interrogator shipped, Augur not yet"; ZCAP "transitional" Perimeter Guard that shares a host with Augur |

`io:new` already tells the next session to copy verification commands from `CLAUDE.md` rather than invent them. Arc should do the same when it hands work to `/phx:*`.

## 2. Gaps where new docs or skill files are needed

**Skill files (do not exist):**

- `plugins/io/skills/arc/SKILL.md` — parent. Must say it reads, classifies, and routes; it does not edit architecture unless the user explicitly asks in an interactive session and confirms.
- `plugins/io/skills/arc/references/` — system-wide trailhead for concerns that no single repo owns: Interrogator ↔ Augur wire seams, and the zephyr network (overlay vs membership vs retiring in-app client, plus the external `zephyr-*` repos). Keep it an index of paths and invariants, not a third copy of `ZEPHYR.md`.
- README skill table and `plugins/io/.claude-plugin/plugin.json` description. Both are hand-maintained and already miss `worktree`.

**Per-repo trailheads (do not exist):**

- `augur/docs/architecture/README.md`
- `interrogator/docs/architecture/README.md` (umbrella). The app already has `apps/interrogator/docs/ARCHITECTURE.md`; a new README must point at it and at umbrella `docs/ZEPHYR.md`, not replace either.
- Interrogator is an umbrella. A trailhead that only lives under `apps/interrogator/docs/` will miss `docs/ZEPHYR.md`, `docs/ZEPHYR_SCOPES.md`, `apps/zephyr_client`, `apps/zephyr_desktop`, `zephyr_edge/`, and `deploy/zcap/`. A trailhead that only lives at the umbrella root will miss the plugin guides and the INTEROP files under the app.

**Index gaps inside existing docs (the trailhead should link them, not rewrite them):**

- Augur `CLAUDE.md` omits half of `docs/INTEROP_*.md`, omits `effector_plant_seam.md`, and its JWT sentence contradicts `INTEROP_INTERROGATOR_AUTH.md`.
- No doc lists both sides of a seam together. Covariance is canonical in interrogator and cited by relative path from augur. Efficacy, coverage profile, ADS-B, enrollment, OTLP, and ZCAP are canonical in augur. Coverage geometry and optics/radar media are canonical in interrogator. Status is asymmetric and must stay that way.
- Export and federation plugins have no guide (`SYSTEM_MANIFESTS.md` says so). `docs/drivers/TAK_FEDERATION.md` is the worked example only.
- `ZEPHYR.md` points at repositories (`zephyr-node`, `zephyr-guard`, `zephyr-native-client`, `zephyr-cloud`) that are not in this workspace. The system trailhead can name them and their strand; it cannot pretend their trees were read.
- Augur `docs/published/` and `project_doc/` and `docs/archive/` need an explicit "do not treat as architecture" line or they will be ingested by filename.

Do not create those README files in this scan. The skill's own rule is that architecture edits wait for an explicit, confirmed request.

## 3. Architectural constraints

These must not be flattened into one "how the system works" paragraph. Targets may contradict rules; that contradiction is the point of the tags.

### [spec] vs [built], and [built] vs on

- `docs/ZEPHYR.md` and `docs/ZEPHYR_SCOPES.md`: do not cite **[spec]** as a property of the running system. Do not cite **[built]** as enabled. Scope containment and the policy fold ship behind flags that default to `off`.
- `apps/interrogator/docs/ARCHITECTURE.md` "Zephyr overlay" describes the intended open specification and assurance floor (formally verified OS, TPM, tamper resistance) without [spec] tags. `ZEPHYR.md` says today's implementation meets **none** of the formal-verification or TPM requirements, and that the in-app overlay is frozen and retiring. The umbrella spec wins over the app architecture page for "what zephyr is." The app page wins for the server-vs-KOS supervision tree.
- Three strands, not one network: production overlay (`zephyr-cloud`, classical TLS for Guards, hybrid for clients), membership network (not deployed), retiring in-app overlay (`ZephyrClient.*`, desktop, tunnel). "Session namespaces", "WebSocket through the loopback proxy", and "TLS passthrough" in `ZEPHYR.md` describe the **retiring** code.
- KOS appliance ≠ zephyr overlay ≠ Zephyr Guard. `ZEPHYR_SCOPES.md` withdrew the five-class model (Protector, Edge, Operator, Retrofit, Visitor) on 2026-10-01. Class letters survive only as a legacy wire encoding (§8.4). Do not revive them as current roles.
- Normative scope text must stay language-agnostic. `augur/docs/echelon_scope_mapping.md` is Augur's mapping of battalions onto opaque paths. It is not part of the spec. `ZEPHYR_SCOPES.md` says the reference server documents that mapping in its own repo; the file is in augur, not in the interrogator umbrella.
- Zephyr repos named in the spec are outside this workspace. Shas in `ZEPHYR.md` (2026-10-27) are a snapshot, not a live claim.

### Cross-repo seams

- **Interrogator owns the description; Augur consumes wire fields only.** Repeated in efficacy, detection class, sensor coverage, threat media, covariance, coverage profile, ADS-B, Titan-SV. No per-driver code on the Augur side. A trailhead that "simplifies" this into shared types or Augur knowledge of sensor models is wrong.
- **Which file is canonical differs per seam**, and implementation status differs per side:
  - Covariance: interrogator doc, status locked, "code is the bug."
  - Coverage geometry: interrogator doc, Interrogator shipped, Augur not.
  - Sensor coverage (`INTEROP_SENSOR_COVERAGE.md`): draft, Augur implemented, Interrogator emit not started. This is not the same document as coverage geometry or as `INTEROP_SENSOR_COVERAGE_PROFILE.md` (measured range-per-bearing, active).
  - Efficacy: augur doc, status active. `effector_plant_seam.md` only records provenance `interrogator_proxy` → that doc. The plant behaviour is an intra-Augur sim/real swap and is not the proxy.
  - ZCAP: augur `INTEROP_ZCAP.md` plus `deploy/zcap/` in interrogator. The listener is a transitional Perimeter Guard **inside** Augur. A compromised ZCAP can observe who connected, not impersonate. Effector control is refused in the domain layer for internet-origin processes. `/mcp` must stay off the ZCAP allow list. New `/admin` routes are reachable on internet names and must carry the admin check. Do not describe ZCAP as "the zephyr trust domain."
  - Auth: live model is request signatures v2/v3, with v1 still required by sealed images (`INTEROP_INTERROGATOR_AUTH.md`). Do not teach the dormant JWT path from moduledocs or the CLAUDE.md JWT sentence. Acoustic arrays are the remaining mTLS consumer of `InterrogatorMtls`.
  - Detection class picks entirely different Augur pipelines (`INTEROP_DETECTION_CLASS.md`). Wrong class is not cosmetic.
  - Titan-SV field mapping is enforced by an ICD conformance test corpus in interrogator (`INTEROP_TITAN_SV_FIELDS.md`). Do not paraphrase the ICD into a shorter field list.
  - One home Augur per Interrogator (`AUGUR_REHOME.md`). Delegated enrollment (`INTEROP_DELEGATED_DEVICE_ENROLLMENT.md`) makes the asking Interrogator provenance, never a parent.
- **Plugin boundary:** core must not reference `Drivers.Tcut` or similar. Canonical capability tags live on `Interrogator.EffectorDriver` and are mirrored in Augur. A copied command list fails the canonical-commands source test on **both** repos (`Augur.CanonicalCommands` / `Interrogator.Effectors.CanonicalCommands`).
- **Two simulations.** Augur's plant/emplacement sim (`effector_plant_seam.md`, `SimulationServer`) is not Interrogator's UAV world (`World.Local` / `World.Remote`, mTLS on `world.feed_port`, intents decided only by the authoritative world). KOS never simulates.
- **Storage variants.** Interrogator `server` uses Postgres; `kos` freezes config into `StaticConfig`, has no Repo, no journal, no Phoenix endpoint. Mode branches stay in context modules. Augur is a single server variant. Do not describe one supervision tree for both products.
- **Geometry single source (Augur).** Local-frame math is `gleam/augur_geo`. Do not hand-edit generated Erlang or JS. ECEF/MGRS stay on the Rust NIF. `radius` on effectors is kilometers in the emplacement notes and meters in the efficacy wire. The trailhead must not unify those units.
- **Authz is not Phoenix Scope and not Bodyguard.** `Augur.Scope` (`lib/augur/scope.ex`) is theater, echelon visibility, and search types, built only on the server. It is not Phoenix 1.8's generated scope struct. Web loads go through scoped fetchers; `test/source_rules` keeps `lib/augur_web` off unscoped getters. LiveView events use `AugurWeb.EventPolicy`. Interrogator has no Scope module. `LiveAuthz.attach/1` re-reads the account before every `handle_event` in an authenticated `live_session`; a LiveView that calls `LiveAuthz.authorize/1` itself fails a test. LiveComponents must open each event with that call. Iron Law 8 in the two `CLAUDE.md` plugin blocks disagrees on purpose. A parent that applies `phoenix-contexts` ("scopes are mandatory") or `security` (Bodyguard in every event) will structure the code incorrectly.
- **LiveView component default disagrees.** Augur `CLAUDE.md` says favor LiveComponents. `liveview-patterns` says prefer function components. Repo text wins.
- **Verification commands disagree with `/phx:verify`'s defaults.** Augur: do not cold `mix compile` against a running dev server (`compile.lock` wedges Tidewave); use `MIX_TEST_PARTITION` because the test database is dropped. Interrogator: `MIX_ENV=test` and `MIX_TEST_PARTITION` together, or the suite hits the dev database; `mix precommit` is the pre-commit alias; do not leave tasks under `Interrogator.TaskSupervisor`. `/phx:verify` says always `mix compile --warnings-as-errors` and `mix test --trace` unless discovery says otherwise. Arc must pass the repo's commands, including the umbrella cwd.
- **Inside-out** (Augur `CLAUDE.md`) and "guides win, code is the bug" (Interrogator) are rules about change order, not style.
- **Do not edit architecture docs** as a side effect of answering a structure question. `io:new` already refuses to rewrite an in-flight plan. Arc extends that to `docs/**` architecture files.

## 4. Which elixir-phoenix skills a parent should call first

Frontmatter only, from the installed skill set. None of these skills know about zephyr tags or the wire docs. Arc loads the trailhead first, then calls these so generated code matches Elixir structure **without** overriding section 3.

Call **first**, in this order, when the task is "put this code in the right shape":

1. **`elixir-idioms`** — "OTP/BEAM patterns and Elixir idioms — GenServer, Supervisor, Task, Registry, pattern matching, with chains, pipes. Use when designing processes or debugging BEAM issues." Both `CLAUDE.md` plugin blocks already say load it for any `.ex`. It answers "process or function?" before a context is drawn. Call it before the others because a GenServer invented to hold a pure plant step violates the plant seam and OTP iron law 10.

2. **`boundaries`** — "Analyze Phoenix context boundaries and module coupling via mix xref. Use when checking cross-context calls, validating dependencies, before splitting modules, or reviewing architecture." Its own iron law says do not refactor a boundary without `mix xref` first. Call it before designing a split. Run xref from the interrogator app directory, not the umbrella root. It does not understand driver plugins or cross-repo wire contracts; Arc must add those as extra forbidden edges (core aliasing a driver, Augur branching on a sensor name).

3. **`phoenix-contexts`** — "Phoenix context design — creating/splitting contexts, Scope (1.8+), Ecto.Multi, PubSub, routers, plugs, controllers. Use when editing contexts, routers, or designing boundaries." This is the right skill for where a schema, router, plug, and Multi live, and for "controllers stay thin." Do **not** apply its "scopes are mandatory" law as Phoenix `%Scope{}`. In these repos the first argument, when it exists, is `Augur.Scope` (theaters and echelons) or there is no scope (`LiveAuthz`). Ash redirect in that skill does not apply.

4. **Domain pattern skills, only if the paths match** (they are `user-invocable: false` and path-scoped; a parent still has to invoke them because path auto-load is not a substitute for a procedure):
   - **`ecto-patterns`** — "Use when a task touches Ecto, even a how-to question… Load it before writing Ecto code. Skip for Ash." Schemas, changesets, Multi, migrations. KOS has no Repo; do not invent one.
   - **`liveview-patterns`** — "Build LiveView: async data (assign_async), PubSub (check connected?), phx-change events, form components/modals/uploads, streams for lists, live_patch." Use it for mount, streams, and `connected?/1`. For function-vs-live component, Augur's "favor LiveComponents" wins over the skill; Interrogator follows its own `CLAUDE.md` (streams, no second `LiveViewTest` import).
   - **`security`** — "Build and harden Phoenix auth and security — OAuth, password hashing, sessions, RBAC, rate limiting, CSRF, XSS, SQL injection, secrets. Use when adding login flows or permissions, or handling user input." Use it for input, atoms, and `raw/1`. Do not use its Bodyguard example. Augur events go through `EventPolicy`. Interrogator LiveViews must not re-call `LiveAuthz.authorize/1`; LiveComponents must. ZCAP and interrogator signatures are not in this skill.
   - **`oban`** — "Use when writing, scheduling, testing or debugging Oban jobs… Load it before touching job code." Augur uses Oban (search, builds). Do not add Oban to the KOS supervision tree.

**`plan` is the wrapper when the request is a multi-domain feature, not a structure checker.** Description: "Plan features spanning multiple domains: billing (Stripe), auth (RBAC), real-time (Presence), webhooks, jobs (Oban). Use when designing interconnected systems or converting review findings into tasks." The body says it understands Phoenix context boundaries, routes tasks with `[ecto]` / `[liveview]` / `[oban]`, and **stops** for the user before `/phx:work`. Call it first only when the change spans contexts or repos. Pass the trailhead (rules vs targets) in the prompt so a [spec] section is not planned as if it were built. Its iron law "never auto-start work" matches arc's confirm-before-editing-architecture rule, but plan writes `.claude/plans/`, not `docs/architecture/`.

Call **after** code exists, not first:

5. **`testing`** — "Write or repair Elixir tests with ExUnit, sandbox isolation, async reliability, Mox, ExMachina, and LiveViewTest. Use for test files, test setup, or failing/flaky tests. NOT for investigating an application bug outside the test suite." Aligns with both repos on no `Process.sleep`. Conflicts: Interrogator `ConnCase` already imports `LiveViewTest`; world and settings tests are `async: false`; partition env vars are mandatory. App bugs stay on `investigate`, failing tests can also go to `/io:fix-tests` (regression vs stale vs flaky), which this skill does not classify.

6. **`verify`** — "Verify Elixir/Phoenix changes — compile, format, and test in one loop. Use after implementation, before PRs, or after fixing bugs." It discovers aliases from `mix.exs`. Arc must still override discovery with the repo rules in section 3 (no cold compile against a live Augur server; interrogator `mix precommit`; partition variables; umbrella cwd). "Always compile --warnings-as-errors" is not safe on a running Augur.

7. **`review`** — "Review Elixir/Phoenix changes before committing — bugs, security, Ecto, LiveView, and Oban anti-patterns, via parallel specialist agents. Use when asked to review changes, a component, a diff, or a PR." Read-only. It does not fix. It is the check that the earlier skills were actually followed. It will not notice a [spec] cited as built, a driver name in core, or a flattened wire contract unless the parent puts those invariants in the review prompt.

Useful later, not part of "structured correctly" on the first pass: `trace` (callers before a signature change), `audit` (health, including architecture checks), `investigate` (root cause, not structure), `full` (end-to-end delivery; too coarse to be the structure parent), `document` (moduledoc only, and only for tested code — wrong tool for architecture docs), `brainstorm` / `brief` (before plan, for a person who needs the reasoning).

### Suggested parent sequence

For a structural change that is not a brand-new multi-domain feature:

`elixir-idioms` → `boundaries` → `phoenix-contexts` → path skills (`ecto-patterns`, `liveview-patterns`, `security`, `oban`) → `testing` → `verify` → `review`.

For a new feature that crosses contexts or the interrogator/augur seam:

`plan` (with the trailhead's rule/guidance/target classification in the prompt; stop for the user) → the sequence above inside `/phx:work`, not instead of it.

`help` can choose between those two openings ("which /phx: command fits"). It should not replace the sequence. Its routing table sends "new feature" to `plan` → `work` and "review" to `review`, and it does not mention `boundaries`, `phoenix-contexts`, or `elixir-idioms` at all. Those three are how the code ends up structured; `plan` only schedules them.

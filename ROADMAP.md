# harnessed — ROADMAP

**Current as of 2026-07-05.** Reconciled against the code, the `docs/codebase/*.md` structural
maps, the `codebase-memory-mcp` graph, and the live `bd` issue graph (ultra-detailed design review,
Phases 1–3).

**`bd` is the source of truth for tracked work.** This document renders the open `bd` graph plus
decision history — it does **not** restate issue detail (that drifts). For any item below, run
`bd show <id>`. Do **not** re-create `docs/todos/` (retired 2026-07-05); new work goes straight to
`bd`.

---

## Strategy (set by CEO review 2026-06-27 — still holds)

**Capability-first / dogfood.** The goal is *not* outside adoption yet (no PyPI / install-script /
remote needed now — that's why `main-qbi` sits low). The loop is **author recipe → compose stack →
`harnessed test`**. Everything is ranked by *"does this serve that loop."* Multi-container services
(`main-9cf`) are explicitly the bottom priority.

## Status snapshot (verified against `catalog/` + cbm, 2026-07-05)

- **16 recipes on `main`:** `agent-carnet`, `beads`, `beads-stealth`, `caveman`,
  `codebase-memory-mcp`, `context-mode`, `floating-recipe`, `greet`, `gstack`,
  `mikes-universal-setup`, `openbrain-example`, `ping`, `repowise`, `rtk`, `serena`, `time`.
- **2 agents:** `claude` (canonical), `omp`. **1 service:** `ping` (single-container `service:`
  reference). **13 stacks** under `catalog/stacks/`.
- **Capability-confirmed live this session** (the `claude_review-harness` dogfood stack):
  `beads`, `caveman`, `rtk`, `codebase-memory-mcp`, `mikes-universal-setup` all work. **Caveat:**
  `beads` as-shipped (embedded Dolt) cannot do dependency edges / `close` / `stats` / `sql` /
  `doctor` — it only works in server mode (see `main-8oz`).
- **`persist:` is live** (typed-array schema as of #18); `context-mode` exercises it.
- **Not yet verified:** the 9 unmerged `feat/recipe-*` / `feat/agent-*` branches (Phase 1) have
  **never been build + capability-tested** — "exists in a branch" ≠ "works."

## Shipped (verified in code, not just planned)

- **2026-06-29 "locked next slice"** — schema `--strict` (T1), `persist:` schema + project scope +
  global allowlist + ownership guard (T4/T5), `context-mode` (T3), `capability.py` cleanup (T2),
  HATAGO_PORT consolidation (T7), `_service_refs`/`rules:`/local-catalog-symlinks tests (T8/T10/T11).
- **Secrets flow** (§B/§C) — `_resolve_launch_secrets()` + `url_env` wiring, shipped via #10;
  `docs/guides/secrets.md` matches. (Closed decision D4.)
- **persist lifecycle GC** — `persist_gc.py` + `harnessed-tools persist-list`/`persist-prune`.
- **Recipe-catalog buildout** — hooks registration (GAP 2, first consumer `caveman`), plus the
  `beads`, `caveman`, `rtk`, `codebase-memory-mcp`, `serena`, `agent-carnet`, `beads-stealth`,
  `mikes-universal-setup` recipes now on `main` (this is what the old "recipes that exist" list
  predated).

---

## Open work (rendering the `bd` graph)

### A · Init / schema foundation — the collision hub, land first
- `main-jeb` **feat/core-recipe-infra** (P2, near-ready, behind=1) — persist typed-array + init
  infra baseline. **Blocks the 10 stale branches in §D** (they must adopt its schema). Land, then
  rebase the rest.
- `main-24l` (P2) — Model A: source recipe `init/` scripts in the attach shell, delete the transient
  init container (`_run_init_for_stack`/`_init_mount_args`/`_resolve_marker_host_path`).
- `main-liw` (P2, blocked by `main-24l`) — build lint: reject bash `exit` in sourced `init/` scripts.
- `main-3va` (P2) — bug: `rules:` fan-out must support flat `.md` files, not just directories.

### B · beads reliability (found during this review)
- `main-8oz` (P2) — beads recipe defaults to embedded Dolt, which silently can't do the dependency
  graph. Switch to server mode + pinned `dolt` in the recipe image (per-container server). Validated
  by hand this session (dolt v2.1.10, `bd init --server`).
- **PENDING bd issue (2026-07-05) — beads-as-a-shared-service.** Host-side `bd` was just uninstalled
  (see incident below) as a stopgap; this is the real fix. No bd ID yet — host `bd`/`dolt` were
  removed as part of the incident this entry documents, so there's nothing to create the issue
  *with* until it's re-added inside a container. Run the `bd create` block below from inside a
  `claude_review-harness` (or any beads-recipe) container against this repo, then delete this
  bullet and replace it with the resulting `main-xxx` reference.

  **Incident that surfaced this (2026-07-05):** `harnessed init claude_review-harness` failed with
  `bd list`/`bd init` unable to reach a Dolt server — `bd dolt status` reported `Port: 0` / "not
  running" while `ps` showed a live `dolt sql-server` (PID, port 37055, up since that afternoon).
  Every `bd` invocation (host or container) computed a fresh ad hoc port, tried to bind, and
  collided with that process's **exclusive file lock on `.beads/dolt/main/.dolt`** — dolt locks the
  on-disk data directory itself, independent of network namespace, so a host process and a
  container process can never both hold a live server against the same `.beads/` at once. Killing
  the stale process wouldn't have fixed anything — as soon as either side (host meta-tracking bd,
  or the container's beads-recipe bd) started again, they'd re-collide. Stopgap applied: host `bd`
  (a `go install`-built binary that had ended up in mise's Go `GOBIN`, shadowing an older manual
  install at `~/.local/bin/bd`) was deleted from the host entirely; `dolt` (pacman package
  `dolt 1:2.1.10-1`, `/usr/bin/dolt`) was left for the user to remove via `sudo pacman -R dolt`.
  Host-only bd is gone for now — this repo's own meta-tracking (the `bd prime` workflow context)
  needs a place to live again once the service below exists.

  **Proposed design — `beads` as a harnessed `service:`** (see `catalog/services/ping` for the
  existing single-container service pattern, and §D's `ServiceDef`/`_ensure_service` in
  `src/harnessed/launcher.py`): one long-running `dolt sql-server` sidecar, started once via
  `harnessed svc up beads` and outliving any single instance, publishing its port to the host loopback
  so **both** the host `bd` CLI and every container's `bd` can point at the same live server —
  never spawn their own.
  - **Multi-project via multi-database, not multi-server.** A single `dolt sql-server` process can
    host many databases; today each project's beads recipe spins up its *own* server process
    against its *own* `.beads/dolt` dir with an ad hoc port — that per-project-server model is
    exactly what collided here. The service should host one database per project (keyed by
    `metadata.json`'s `project_id` or the issue prefix), all behind one server/port.
  - **Recipe rework.** The `beads` recipe's `init:` (`bd init --quiet --non-interactive --role
    maintainer`) currently assumes a local/embedded-or-per-container server. It needs to shrink to:
    point `bd` at the service (`bd dolt set host <service-host> --update-config`, `bd dolt set port
    <service-port> --update-config`, `bd dolt set database <project-id>`), never call `bd dolt
    start`/rely on auto-start. Same reconfiguration applies to a reinstalled host `bd`.
  - **Data migration.** This repo's existing `.beads/dolt/main/.dolt` (issues, dep edges, the
    `bd prime` memories) needs to move into the shared service's storage as its "database" for this
    project — not a fresh `bd init --reinit-local`, which would lose history.
  - **Open questions:** does the service need auth/multi-tenancy beyond "one database per project"
    (single-user local dev — probably not); how `harnessed svc up beads` interacts with `harnessed
    init` (does init become "ensure the service is up" instead of "run bd init locally"); whether
    this belongs under §D's `main-9cf` compose-backed-services umbrella or is simple enough for the
    existing single-container `ServiceDef` (leans single-container: one image, one port, one
    volume — no compose needed).

  ```
  bd create --validate \
    --title="beads: run as a shared harnessed service (dolt sql-server sidecar), not per-project/per-container" \
    --type=feature --priority=2 \
    --description="Host bd and every beads-recipe container currently each try to run their own \
  dolt sql-server against the same in-repo .beads/dolt directory when a project is both self-tracked \
  (host bd for harnessed's own issues) and self-reviewed (claude_review-harness launched against \
  harnessed itself). Dolt takes an exclusive file lock on the on-disk data directory, independent of \
  network namespace, so a host-side server and a container-side server can never coexist against the \
  same .beads/ — whichever starts second fails, and worse, bd's own port-tracking (bd dolt status/show) \
  desyncs from whichever process actually holds the lock, producing confusing 'Port: 0 / not running' \
  errors even when a real server is alive. Incident: 2026-07-05, harnessed init claude_review-harness \
  failing on bd init inside the beads recipe's init step; root-caused to this lock collision, not the \
  mise-trust bug that was fixed alongside it. Stopgap: host bd was uninstalled entirely so only \
  containers touch .beads/dolt for now — not a real fix, since the container-side beads recipe still \
  spins up its own per-project server the same fragile way, and this repo's own bd-prime meta-tracking \
  has nowhere to run until this lands." \
    --design="Add a beads service (catalog/services/beads/, following the ping service pattern + \
  ServiceDef/_ensure_service in src/harnessed/launcher.py): one long-running dolt sql-server sidecar, \
  started via 'harnessed svc up beads', publishing its port to host loopback so host bd and every \
  container's bd connect to the SAME process instead of each starting their own. Host one database \
  per project (keyed by metadata.json's project_id or issue prefix) on that single server -- \
  multi-database-per-server, not multi-server. Rework the beads recipe's init: step to point bd at \
  the service (bd dolt set host/port/database --update-config) instead of calling bd init/bd dolt \
  start locally; apply the same reconfiguration to host bd once reinstalled. Migrate this repo's \
  existing .beads/dolt/main/.dolt data into the shared service's storage as its per-project database \
  -- do not bd init --reinit-local, that would lose issue/dependency history. Decide whether this is \
  simple enough for the existing single-container ServiceDef or belongs under main-9cf's compose-backed \
  services umbrella (leans single-container: one image, one port, one volume)." \
    --acceptance="1) harnessed svc up beads starts one dolt sql-server reachable from both host bd \
  and a launched container's bd. 2) Two projects (e.g. harnessed itself + one other repo) each get \
  their own database on that single server with no port/lock collisions. 3) This repo's existing \
  .beads issue/dependency history is migrated in, not reinitialized. 4) beads recipe's init: step no \
  longer calls bd init/bd dolt start against a local per-container server -- it points at the service. \
  5) Host bd (reinstalled) and container bd can both operate on this repo's beads data without one \
  blocking the other."
  ```

### C · Cross-harness identity + rules
Research: `research/cross-harness-identity-and-rules.md`, `research/harness-rules-directory-support.md`,
`research/home-folder-*-requirements.md`. Governing principle: **containerize the configuration, not
the storage.**
- `main-ylz` (P3) — stack-level `instructions:` field (→ `.claude/CLAUDE.md`).
- `main-72j` / `main-7rh` / `main-rlw` / `main-w8k` (P3) — bake identity + rules concatenation for
  antigravity / codex / opencode / omp respectively.

### D · Recipe-branch backlog (Phase 1 — unmerged, unverified, all blocked on `main-jeb` rebase)
None build/capability-tested. All behind=34 (rebase onto current `main` first).
- `main-9sv` — feat/agent-antigravity (antigravity + codex + opencode agents; drops gemini). Also
  collides with `main-jeb` on `schema.py`/`launcher.py`.
- `main-91t` / `main-3do` — Superpowers / hyperpowers skill-suites. **Overlap — consolidate before
  merging either.**
- `main-b3o` / `main-a3y` — agentmemory / gbrain (service-backed; relate to `main-9cf`).
- `main-tl6` — headroom (edits shared `Dockerfile.hatago`).
- `main-13i` — hindsight (relate to `main-9cf`).
- `main-tln` — solidspec (CLI recipe).
- `main-p9b` — tokensave. **Overlaps `rtk` (already on main)** — clarify distinct value or drop.

### E · New recipes / features
- `main-4tp` (P2) — ccstatusline recipe (reverse-engineered config default).
- `main-c98` (P3) — design: recipe-authored bash `tests/` as an alternative/supplement to `expect:`.
- `main-ec5` (P3) — self-contained in-pod keyring for antigravity auth persistence.
- `main-asg` (P3) — Apple `container` support (named network + dynamic MCP endpoint).

### F · Hygiene / tooling
- `main-fut` (P3) — **decision D2:** keep or remove the standalone `scan.py` scanner + `harnessed
  scan` subcommands. (scan.py is *live-wired* to the CLI, not dead — it's just not on the
  build/launch path.)
- `main-l71` (P4) — unify post-build podman create/cp/rm passes into one helper.
- `main-5ki` (P3) — verify macOS SSH-agent forwarding on real hardware.
- `main-2nu` (P4) — **DONE (closed):** overhauled `web/` to match current vocabulary (PR #24 merged:
  web docs-render pipeline + gemini card removal).
- `main-qbi` (P4, deferred) — one-shot user install script (not now; capability-first).

### G · Superseded branches to delete (Phase 1 — verify no unique commits, then prune)
- `main-fbc` (rtk — landed #15), `main-u1h` (serena — landed #17), `main-7oa` (context-mode — on
  main; branch diverges), `main-i9m` (docs-unpin — `main` already has no submodule),
  `main-g9p` (origin/chore/move-docs-to-wiki — remote-only, unfetchable this session).

### H · BOTTOM — explicitly deprioritized
- `main-9cf` (P4) — compose-backed multi-container services (spec §D below). Serves hindsight /
  gbrain-at-scale. Single-container `service:` already works (`ping`).

---

## Decision history
- **D2 · scan subsystem** — open, tracked as `main-fut`. *Corrected 2026-07-05:* `scan.py` is
  reachable via `harnessed scan` subcommands (source-verified: imported at cli.py:24, dispatched by
  the scan/scan-image/scan-image-online/scan-snyk-container subcommands), not dead code — the decision is
  keep-or-remove a standalone scanner feature.
- **D3 · omp rw mount — RESOLVED (2026-07-03).** Governing principle "containerize the
  configuration, not the storage" (`research/cross-harness-identity-and-rules.md`): the full rw
  mount is the *target* pattern, not a risk to trim. `research/home-folder-omp-requirements.md`
  reconciled.
- **D4 · secrets.md — RESOLVED**, see Shipped / §B–§C.
- **beads embedded → server (new 2026-07-05)** — embedded Dolt can't do the dependency graph;
  server mode + pinned dolt per container is the fix. Tracked as `main-8oz`.

## Reference spec — §D compose-backed services (for `main-9cf`)
`ServiceDef` is single-container (name/image/port/volume); `_ensure_service` does one build + one
`run -d`. It cannot express the hindsight reference case (db → init → app, two ports, secrets,
specialized DB image). Direction — **delegate, don't reinterpret:** `ServiceDef` gains a `compose:`
field (path to the user's compose file, mutually exclusive with `image:`); `harnessed svc up` runs
`podman compose -f <file> up -d` with secret-resolved env (built on the shipped secrets flow), waits
on a healthcheck, and the recipe's `service:` MCP ref points at the app port via
`host.containers.internal:<port>`. Open questions: compose runtime dependency, named-vs-bind
volumes, lifecycle surface (`svc up|down|list`).

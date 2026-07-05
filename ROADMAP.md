# harnessed — ROADMAP

**Current as of 2026-07-05.** Verified against code (not just prior planning docs) — the
2026-06-29 "locked next slice" below has **shipped in full**, and so has the secrets flow (§B/§C)
and persist-GC (both confirmed merged to `main`, see TIER 2/TIER 3 below). Remaining tracked work
now lives as `bd` issues — `docs/todos/` (this doc's old home) has been retired in favor of `bd`
per-project task tracking; fully-resolved/superseded planning docs moved to `done/`, and the two
still-valuable reference docs moved to `research/`. See the pointers inline below instead of
duplicating descriptions in both places.

---

## Strategy (set by CEO review, 2026-06-27 — still holds)

**Capability-first / dogfood.** The goal is *not* outside adoption yet (no PyPI / install-script /
remote needed for now). The loop is **author recipe → compose stack → `harnessed test`**. Everything
below is ranked by *"does this serve that loop,"* not by feature glamour. Multi-container services
(hindsight) are explicitly the bottom priority.

## Status snapshot

- **Recipes that exist:** `greet`, `gstack`, `ping`, `time`, `floating-recipe`, `openbrain-example`
  (url-based remote-MCP template), **`context-mode`** (persist-backed, project-scoped — the T3 spike).
- **`persist:` is live** — `context-mode` is the first recipe declaring it; `settings.json`
  post-build merge and the persist allowlist/ownership-guard machinery are both exercised.

## Done — the 2026-06-29 "locked next slice" (verified in code 2026-07-02)

All of the following are confirmed present on `main`, not just planned:

- ✅ **T1 · schema `--strict`** — `schema.py:340` `KNOWN_RECIPE_FIELDS` allowlist (typed ∪ D-14
  forward fields), Levenshtein "did you mean" hint, `schemas/recipe.schema.json` has
  `additionalProperties: false` at the top level.
- ✅ **T4a · `persist:` schema + project scope** — `Recipe.persist` / `_parse_persist` in `schema.py`;
  explicit `{project, global}` key shape as spec'd in §A.
- ✅ **T4b · global allowlist** — `src/harnessed/persist.py`: hard-deny set (`~/.ssh`, `~/.aws`,
  `~/.gnupg`, `~/.config/harnessed`, bare `$HOME`) plus the user-owned default-deny allowlist
  (`paths.persist_allowlist_path()`), both enforced independently of each other.
- ✅ **T3 · author context-mode (project-scoped)** — `catalog/recipes/context-mode/` exists and
  declares `persist:`.
- ✅ **T6 · tests** — `tests/test_persist_allowlist.py`, `tests/test_persist_mounts.py`.
- ✅ **T5 · ownership guard** — `PersistOwnershipError` in `persist.py` (fails loud on uid mismatch
  under `--userns=keep-id`).
- ✅ **T2 · `capability.py` cleanup** — `capability.py:245` host-derives the instance name via
  `paths.instance_name()`; the stdout regex is gone.
- ✅ **T7 · HATAGO_PORT consolidation** — single accessor `paths.hatago_port()` /
  `paths.hatago_endpoint()`; `launcher.py`, `capability.py`, `emit.py` all reference it, no stray
  literals outside comments.
- ✅ **T8 · `_service_refs` test** — `tests/test_service_refs.py` (4 tests: collection, dedup,
  no-services, recipe-without-service-servers).
- ✅ **T10 · `rules:` recipe field** — merged (`feat/recipe-rules-field`, PR #3).
- ✅ **T11 · local catalog symlinks** — merged (`feat/local-catalog-symlinks`, PR #4).
- ✅ **Hooks registration (GAP 2)** — [`docs/research/recipe-stress-test.md`](research/recipe-stress-test.md)'s "one real
  architecture gap": typed `Recipe.hooks` (`schema.py`), rendered into Claude Code's native
  `settings.json` hooks shape by `emit.py` (`_recipe_hooks_settings`/`required_settings`/
  `merge_settings`), wired through `assemble.py`. First consumer: `caveman` (`SessionStart`
  first-run reminder). Unblocks `context-mode`/`hyperpowers`/`agentmemory` if those recipes are
  authored later. Migrated `agent-carnet`'s dead `hooks: new_session` block (leftover from the
  abandoned startup-hooks design) to `init:` in the same pass, since it collided with the newly
  typed field.

Also previously done (TIER 0): settings.json post-build merge, hermetic CI (`uv run --extra dev
pytest` required check), `--agent-start-folder`.

---

## Ranked open work

### TIER 2 — secrets ✅ SHIPPED (confirmed merged to `main` 2026-07-05, not just branched)
- ✅ **launch-time env-secret injection + `url_env` wiring** (spec §B) — `_resolve_launch_secrets()` in
  `launcher.py` detects `~/.config/harnessed/.env.schema` + `varlock`, resolves to a mode-0600 temp
  env-file (plus `OP_SERVICE_ACCOUNT_TOKEN` headless fallback), passed to the container via
  `--env-file` and unlinked in `finally`; no-ops byte-for-bit when schema/varlock absent. `emit.py`
  emits `"url": "${VAR}"` placeholders for `url_env` servers so the resolved secret never touches
  disk. `openbrain-example` now uses `url_env: OB1_URL`. Confirmed on `main` via `git log` (commit
  `feat(secrets): implement launch-time secrets flow via varlock (#10)`), not pending.
- ✅ **`secrets.md` docs drift** (spec §C, D4) — confirmed accurate against the shipped code as of
  2026-07-05 (`docs/guides/secrets.md` describes exactly the flow above). No further action needed.

### TIER 3 — background hygiene, no urgency
- **Scan-subsystem cleanup** — tracked as bd `main-fut` (same issue as D2 below — one decision, one
  issue, not two).
- ✅ **persist lifecycle GC** (confirmed merged to `main` 2026-07-05) — `persist_gc.py`
  (`list_entries`, `prune_project`) plus `harnessed-tools persist-list` and `harnessed-tools
  persist-prune --recipe --project [--name] --yes` (refuses without `--yes`) are on `main` (commit
  `feat(persist): add persist-list and persist-prune CLI subcommands`), not pending.

### BOTTOM — explicitly deprioritized
- **Compose-backed multi-container services** (spec §D, GAP 7) — tracked as bd `main-9cf`. Serves
  the hindsight recipe (lowest priority). The single-container `service:` path already works (see
  `ping`).

## Open decisions
- **D2 · scan subsystem** — tracked as bd `main-fut` (keep `run_image_scan_online` only, or remove
  the gating scanner + `harnessed-tools` + `test_scan.py` entirely?). *(Verified `scan.py` still
  present, still dead code relative to `harnessed build`, as of 2026-07-05.)*
- **D3 · omp rw mount — RESOLVED (2026-07-03), CONFIRMED CORRECT.** Re-weighed per the note above
  and closed: the governing principle is "containerize the configuration, not the storage" (see
  [2026-07-02-cross-harness-identity-and-rules.md](2026-07-02-cross-harness-identity-and-rules.md))
  — conversations/usage/sessions must stay coherent across every omp-harness stack and native host
  omp, regardless of which tool configuration launched a session. The full rw mount is what
  delivers that; it is the *target* pattern, not a risk to trim. `docs/research/home-folder-omp-requirements.md`
  updated to reconcile its original (superseded) recommendation against this.
- **D4 · secrets.md — RESOLVED**, see TIER 2 above.

---

## Item specs (reference — verified against code 2026-07-02)

### §B · launch-time env-secret injection + `secrets:` declaration
At launch, harnessed injects **zero** env secrets and calls varlock **zero** times (only build-time
`SNYK_TOKEN` for the scan layer, `launcher.py:327`). File-based auth (Claude OAuth, omp, gemini/codex)
reaches the pod via ro mounts, but **arbitrary env-var secrets (API keys for MCP servers/services)
have no path in.** Direction: a `secrets:` block on `recipe.yaml`/`service.yaml` naming **key + source
type** (`varlock` / `env` / `envfile`), resolved host-side at launch and injected as `-e` / mode-0600
`--env-file`. Recipes are shared catalog content — name only the key + source, never an inline
`op://` ref (that leaks the author's vault structure). Never write resolved values to disk
(`hatago.config.json` / profile); never log them. First concrete consumer: emit `url_env` for
url-based MCP recipes like `openbrain-example`.

### §C · `secrets.md` documents an unbuilt launch flow
`docs/guides/secrets.md` (lines ~48–54) describes a launch-time flow — detect `.env.schema` →
`varlock load --format env` → mode-0600 temp `--env-file` → spread into both pod members → unlink —
that **does not exist** in code. Either build §B (preferred — the guide is effectively the spec) or
correct the guide to match today's reality (build-time `SNYK_TOKEN` only). See D4.

### §D · compose-backed multi-container services
`ServiceDef` is single-container (name/image/port/volume); `_ensure_service` does one build + one
`run -d`. It cannot express the reference case (hindsight: db → init → app, two ports, secrets,
specialized DB image). Direction — **delegate, don't reinterpret:** `ServiceDef` gains a `compose:`
field (path to the user's existing compose file, mutually exclusive with `image:`); `harnessed svc up`
runs `podman compose -f <file> up -d` with secret-resolved env (built on §B), waits on a healthcheck,
and the recipe's `service:` MCP ref points at the app port via `host.containers.internal:<port>`.
Needs its own design doc — open questions: compose runtime dependency, named-vs-bind volumes,
lifecycle surface (`svc up|down|list`).

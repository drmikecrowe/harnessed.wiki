# hatago consolidation — merge the MCP hub into the harness container

**Status:** design / decision requested. Supersedes **Part 1 + Part 2** of
[2026-06-29-stdio-child-project-access.md](https://github.com/drmikecrowe/harnessed/wiki/2026-06-29-stdio-child-project-access) and unblocks
**codebase-memory-mcp, serena, tokensave** without that feature. Surfaced by the `codebase-memory-mcp`
recipe plan: a stdio MCP server that indexes the project is blocked today because hatago's separate
container has no project mount. The separation is the cause.

## Decision (proposed)

Drop the separate `{inst}-hatago` container. Run the hatago hub **inside the harness container** as a
background process. The pod keeps its shared services (hindsight, …), but hatago stops being a pod
member and becomes an in-process capability of the harness image.

## Why now — the separation rationale has eroded

The design placed hatago in its own container "to keep `npx`/`uvx` out of the harness container"
([docs/harnessed-design.md:520-521](https://github.com/drmikecrowe/harnessed/wiki/harnessed-design)): MCP server runtimes (node, python,
the stdio servers) were to live only in the hatago image, keeping the harness image lean.

That justification no longer holds. `catalog/base/Dockerfile.harnessed-base` — which **every** harness
image derives `FROM` (claude, omp, opencode, gemini, antigravity, codex) — already bakes the full MCP
toolchain: `node@22` + `pnpm@11` + `python@3.12` + `uv` (`Dockerfile.harnessed-base:74-108`). The
runtimes the separation was meant to keep out are **already in the harness image**.

What the separate hatago container actually buys, today:

| Benefit | Status |
|---|---|
| Keep npx/uvx/node out of the harness image | **Defunct** — `harnessed-base` has all of it |
| One shared hatago image across 6 harnesses | **Weak** — derived stack images are per-stack already (`launcher.py:257+`) |
| Process isolation (MCP crash ≠ harness crash) | **Survives** — a detached `exec` of hatago is a separate process group even in one container; merging does not couple their lifecycles |
| Credential file-access boundary | **Real, and the only one left** — see "The one tradeoff" below |

The costs of separation are concrete and compounding:

- **Blocks 3 recipes** (serena, codebase-memory-mcp, tokensave) behind a two-part core change
  ([2026-06-29-stdio-child-project-access.md](https://github.com/drmikecrowe/harnessed/wiki/2026-06-29-stdio-child-project-access)).
- **Makes Apple `container` infeasible** ([docs/harnessed-design.md:38](https://github.com/drmikecrowe/harnessed/wiki/harnessed-design)) — it has
  no shared-netns equivalent (one VM+IP per container). With hatago in-container, `.mcp.json`'s
  `http://localhost:3535/mcp` is same-container localhost — no shared netns needed at all.
- **Forces the docker-vs-podman shared-netns abstraction** (`--pod` vs `--network=container:`,
  `launcher.py:852,865`) whose only consumer is the hatago member.
- Two containers, two health checks, netns-wide firewall coordination per launch
  (`launcher.py:491-511`, `872-873`).

## What changes

### Image

- `catalog/base/Dockerfile.harnessed-base` gains the hatago install (the `pnpm add -g
  @himorishige/hatago-mcp-hub@<ver>` + `uv tool install mcp-server-time` steps currently in
  `catalog/base/Dockerfile.hatago:24-39`). Every harness image inherits it.
- `catalog/base/Dockerfile.hatago` is **deleted**. `_HATAGO_IMAGE` and its build step
  (`launcher.py:52`, `213`, `779-781`, `288`) are removed.

### Launcher (`src/harnessed/launcher.py`)

- The separate `hatago_run` (`:850-859`) is deleted. The hatago member does not exist.
- The harness container keeps its current `sleep infinity` PID 1 (`:868`) — **do not** change this;
  the idle/prune logic depends on it (`_idle`, `:479-489`).
- After `harness_run` (`:863-870`), the launcher `exec`s hatago detached in-container:
  `podman exec -d <inst> bash -lc 'nohup hatago serve --http --port 3535 --config <hatago_cfg_ctr> &'`.
  This is a separate process group — a harness crash does not take hatago with it and vice versa.
- `_wait_hatago` (`:500-511`) **simplifies**: it already checks `/dev/tcp/127.0.0.1/3535` by exec-ing
  into `inst`, so it works unchanged once hatago runs there. (Today that only works because of the shared
  netns; after merge it works because it is the same container.)
- `_apply_firewall(rt, inst)` (`:491`) is unchanged and now unambiguously covers hatago (one container,
  one netns — no "iptables is netns-wide so it gates hatago too" caveat).

### The stdio-child gap dissolves

The entire gap documented in
[2026-06-29-stdio-child-project-access.md](https://github.com/drmikecrowe/harnessed/wiki/2026-06-29-stdio-child-project-access) **disappears**:

- **Part 1 (mount the project into hatago):** moot — there is no separate hatago container; a stdio child
  spawned in-container sees the project bind-mount (`CONTAINER_HOME/<relpath>`, `paths.py:146-148`) by
  default.
- **Part 2 (a per-stack hatago image that bakes stdio children):** moot — recipes already append their
  Dockerfile bodies to `Dockerfile.harnessed-<stack>` (`emit.py:188+`). A recipe's `command:` stdio server
  just installs its binary via the recipe Dockerfile (exactly like any recipe today) and hatago spawns it
  in-container. No new image tier.
- `emit.write_baked_manifest` (`emit.py:242-259`) is dead documentation ("nothing reads it",
  [the todo](https://github.com/drmikecrowe/harnessed/wiki/2026-06-29-stdio-child-project-access) confirms). **Delete it** with the consolidation.

Net: `codebase-memory-mcp`, `serena`, `tokensave` become ordinary stdio-child recipes — `command:` +
recipe Dockerfile — with no feature dependency. The earlier recipe drafts that worked around the gap by
running stdio servers in the harness instance are obsolete (they duplicated hatago's own stdio→HTTP
wrapping, `emit.py:160-171`, solely to route around the missing mount).

## The one tradeoff — the credential file-access boundary

Today a stdio child runs **inside the hatago container**, which mounts only `hatago.config.json:ro`
(`launcher.py:854`). It cannot read auth. The harness container mounts, per harness:

- claude — `~/.claude/.credentials.json` (ro) ([design §4b](https://github.com/drmikecrowe/harnessed/wiki/harnessed-design))
- omp — `~/.omp/agent` (rw) ([design §4c](https://github.com/drmikecrowe/harnessed/wiki/harnessed-design))
- SSH agent socket ([design §4a](https://github.com/drmikecrowe/harnessed/wiki/harnessed-design))
- profile files (`.mcp.json`, `settings.json`, ro)

After consolidation, a stdio child runs in the harness container and can `open()` these.

**Why this is accepted:**

- **Process isolation survives.** hatago is a detached process group; an MCP server crash does not affect
  the harness, and merging does not change that.
- **The boundary was narrow to begin with.** The harness process holds the creds and will relay file
  contents to an MCP server on a tool call — tool-poisoning / prompt-injection is the real threat, and a
  container boundary does not stop it. The boundary only stopped a server *directly* reading a credential
  file off the filesystem.
- **MCP servers that need the project already require this.** cbm, serena, tokensave must read the
  project — the very thing the separation blocked. You cannot have "stdio child sees the project" and
  "stdio child cannot see creds" in one container for free; the design already separates creds (ro config
  mounts) from the project (a distinct mount), which is the meaningful boundary.

**If the boundary is ever wanted back**, the clean recovery is to separate *credentials* from the harness
container (creds behind a sidecar / harness-only path), not to park the whole MCP bus in a second
container. That is a separate, later decision — not a blocker for this consolidation.

## What this unblocks

- **codebase-memory-mcp, serena, tokensave** — plain stdio-child recipes, no feature gate, no bridge.
- **Apple `container` runtime** — no shared-netns requirement; same-container localhost just works.
- **Simpler provider abstraction** — the `--pod` vs `--network=container:` fork
  (`launcher.py:840-844,852,865`) loses its only consumer (the hatago member). The pod remains for
  shared services but no longer needs a hatago member to establish the netns.

## Phasing / migration

1. **Bake hatago into `harnessed-base`** (move the install steps from `Dockerfile.hatago`). Rebuild base.
2. **Launcher: start hatago in-container** (detached exec after `harness_run`), drop `hatago_run`. Keep
   `sleep infinity` as PID 1.
3. **Teach `_idle` to ignore the hatago process** — a real interaction (see Risks). Without this, every
   instance looks active (hatago always running) and `harnessed prune` never fires.
4. **Delete** `Dockerfile.hatago`, `_HATAGO_IMAGE`, `write_baked_manifest`, the `baked-servers.json`
   artifact, and **close** [2026-06-29-stdio-child-project-access.md](https://github.com/drmikecrowe/harnessed/wiki/2026-06-29-stdio-child-project-access).
5. **Relocate the `time` recipe's bake** (currently in `Dockerfile.hatago:37-39`) — into the base image or
   a `time` recipe Dockerfile, so `mcp-server-time` is still resolvable offline at run time.
6. **Re-verify** `harnessed test` against an existing stack (the capability oracle probes MCP through the
   hatago hub at `localhost:3535`; endpoint unchanged, only its host changes).

## Risks / checks

- **Idle detection (`_idle`, `launcher.py:479-489`):** today "an idle instance runs only its PID-1
  `sleep infinity`". With hatago always running in-container, an instance is never idle by that rule →
  auto-prune breaks. **Must** update `_idle` to discount the hatago process (filter by comm) before this
  lands. This is the main implementation hazard.
- **Credential boundary** — deliberately traded away (above); document it in `ARCHITECTURE.md` /
  `harnessed-design.md` so it is not silently re-broken.
- **`hatago serve` lifecycle in-container:** a detached `exec` survives harness attach/detach (the
  container runs until `--fresh`). Re-attach must **not** restart it (it's already up). The launch path
  always creates fresh, so this is a no-op concern for the common case; confirm the re-attach path
  (`_attach`, `:884`) does not re-launch hatago.
- **Port clash:** `:3535` is now in-container and unique per instance (already true). No cross-instance
  collision because each instance is its own netns/container.
- **Tests:** `uv run pytest -q` (assembly) + `HARNESSED_PODMAN=1 uv run pytest
  tests/test_recipes_integration.py` (live capability oracle) must stay green; the live suite is the
  regression gate for the launch-model change.

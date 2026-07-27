# stdio MCP children that need project access (the hatago mount + bake gap)

**Status:** design / not started. Gates: **serena, codebase-memory-mcp, tokensave** (any stdio MCP
server that reads / edits / indexes the **project**). Surfaced by the `serena` recipe plan.

## The gap

A stdio MCP server is spawned by hatago **as a child in the HATAGO container** (`schema.py:91-93`,
`is_stdio_child` at `:108-110`). hatago shares a **network** namespace with the harness container
(`launcher.py:815-823`, via `--pod` / `--network=container:`), **not a filesystem**. `hatago_run`
mounts **exactly one** thing — `hatago.config.json:ro` (`launcher.py:815-823`). So a stdio child has
**no access** to the project, the profile, or anything the harness container sees.

Today this is invisible because the only shipped stdio server, `time` (`mcp-server-time`), is
network-free (it returns the clock; touches no files). It is also **hand-baked** into
`catalog/base/Dockerfile.hatago` — recipes cannot drive a bake into hatago. `emit.write_baked_manifest`
writes `baked-servers.json` as documentation (`emit.py:242-259`); **nothing reads it**.

## What breaks

Any stdio MCP server that reads / edits / indexes the **project** is blocked: `serena` (LSP over
project files), `codebase-memory-mcp` (indexes 158 languages), `tokensave` (semantic code KG). They
run inside hatago and cannot see the project.

## The fix (two parts, both core changes)

### Part 1 — mount the project (rw) into the hatago container

`hatago_run` (`launcher.py:815-823`) gains one `-v` mirroring the harness's project bind-mount at the
same host-absolute path (the "Path mirroring" mount, `launcher.py:563+`). Then a stdio child spawned
by hatago sees the project at the **same path** the harness sees it, so file references agree across
the agent↔server boundary. Localized; hatago is already trusted (same pod/netns as the harness).

### Part 2 — a per-stack hatago image that bakes stdio children

A derived `harnessed-hatago-<stack>` image **FROM `harnessed-hatago`** that consumes
`baked-servers.json` (finally a build input, not documentation) plus per-recipe Dockerfile fragments
to bake the stack's stdio children. The launcher prefers it when present, exactly like it prefers the
derived `harnessed-<stack>` harness image over the plain agent image (`launcher.py:737`). This mirrors
the existing harness-image derivation (`harnessed-<stack>` FROM `harnessed-<harness>` + recipe
Dockerfiles) — the hatago side just never got the equivalent.

Both parts together = a recipe's `mcp.servers[].command` (stdio) with project-touching behavior works
end-to-end. Either alone is insufficient (Part 1 without 2 = nothing to run; Part 2 without 1 =
server present but blind).

## Why not a service instead

A `service:` sidecar (`_ensure_service`, `schema.py ServiceDef`) runs its own container with its own
image + volume and a host-published port. Two problems: (a) it **also** has no project mount by
default (same gap, just relocated), and (b) the service lifecycle is **instance-independent and
shared** (hindsight, ping) — `serena` is **per-project** (`.serena/` in the project) and
**per-instance**. Wrong lifecycle, same gap. Stdio-per-instance is semantically correct.

## Stopgap (non-scaling — temporary only)

Until the feature lands, the only way to ship a project-touching stdio server is to **hand-bake** it
into `catalog/base/Dockerfile.hatago` exactly as `time` is. This pollutes the shared hatago image for
**every** stack (even ones that don't use the server) and couples a shared image to one recipe.
Acceptable as a temporary stopgap for a single recipe; **not** a pattern to repeat. The honest default
for blocked recipes is "blocked until the feature lands" — document the dependency, don't hand-bake
unless explicitly approved.

## Scope note

This is a core feature (schema + assemble + emit + launcher + the new per-stack hatago build + tests
+ docs), comparable to the startup-hooks feature ([2026-06-29-startup-hooks.md](https://github.com/drmikecrowe/harnessed/wiki/2026-06-29-startup-hooks)). It is
**separable** from any single recipe: the affected recipe PLANs (serena / codebase-memory-mcp /
tokensave) document it as a phased dependency and ship nothing until it lands (or use the hand-bake
stopgap with explicit approval). Building the feature itself is a scope decision for the user, not an
implementation detail of any recipe.

---

## Update (2026-06-29) — lighter workarounds identified during recipe planning

The two-part core fix below is **no longer required** for most recipes — the planning of `serena`,
`codebase-memory-mcp`, `tokensave`, and `context-mode` surfaced two patterns that sidestep the gap
using *existing* plumbing plus only the planned **startup-hooks** feature (`pre_agent`). Prefer these;
treat the core fix as optional, reserved for cases neither covers.

### Workaround A — HTTP daemon in the harness instance (server has an HTTP mode)

For a stdio-or-HTTP MCP server that touches the project AND ships an HTTP/streamable-HTTP mode
(`serena`): run it as an HTTP **daemon inside the harness instance** (which already has the project
mounted rw). hatago + the harness share a network namespace (both join the pod — that's why
`_wait_hatago` probes `127.0.0.1:<port>` from inside the harness instance), so a daemon bound to the
harness loopback is reachable from hatago as `http://localhost:<port>/mcp`. The recipe Dockerfile
bakes the server into the **agent** image (the supported gstack path); a `pre_agent` startup-hook
launches the daemon (idempotent, `nohup … & disown`, skip-if-port-bound, wait-for-bind); the recipe
declares `url: http://localhost:<port>/mcp, transport: http`. **Confirmed**: the assembler emits
`url:` VERBATIM (`emit._hatago_entry`, `emit.py:160`) — only `service:` refs get rewritten to
`host.containers.internal` (`assemble.py:74`) — so an intra-pod `localhost` URL passes through
unchanged. Do NOT let a future "helpful" auto-rewrite touch intra-pod `localhost`.

### Workaround B — stdio→HTTP bridge daemon in the harness instance (server is stdio-only)

For a stdio-ONLY server that touches the project (`codebase-memory-mcp`, `tokensave`,
`context-mode`): run a **stdio→HTTP bridge** (`supergateway@3.4.3` via `pnpm add -g`, or
`mcp-proxy==0.12.0` via `uv tool install`) as a daemon in the harness instance. The bridge spawns the
server as a stdio child *inside the harness* (the child inherits project access via the harness mount)
and exposes a Streamable-HTTP port that hatago proxies over the shared netns. Same `pre_agent` +
`url:http://localhost:<port>/mcp` shape as Workaround A, plus a `pre_session` health-check/restart.
Cost: a 3rd-party bridge dep + a managed long-lived daemon. Each bridged recipe claims a UNIQUE
loopback port (cbm=9750, tokensave=9751, context-mode=9752) — encode "bridged recipes need unique
ports" as a cross-recipe rule.

### When the core fix is still worth building

Only if (a) a recipe's server is stdio-only AND a bridge dep is unacceptable, or (b) to retire
existing bridges for a cleaner single-mechanism story. Until then, Workarounds A/B cover every known
case on the lighter `pre_agent` dependency.

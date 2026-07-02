# Recipe startup hooks (new-session / pre-agent / pre-session)

**Status:** design / not started. First consumer: the `beads` recipe
(`catalog/recipes/beads/`, see its `PLAN.md`). Beads can ship without this feature (skill-driven
init), but this makes its init *deterministic* instead of "hope the agent runs `bd init`".

## Motivation

A recipe sometimes needs to run a command **at runtime, inside the instance, against the mounted
project** — something a build-time Dockerfile body cannot do because the project is not mounted
during `harnessed build`. The driving case is `beads`: it must run `bd init --quiet --stealth` in
the project dir to create `.beads/` the first time a project is opened. There is no clean place to
do that today.

There is already a precedent for "a script the launcher runs inside the instance": the egress
firewall. `launcher._apply_firewall` does `<rt> exec <inst> bash /usr/local/sbin/egress-firewall`
(`launcher.py:491-497`), and the script is **mounted** from the host (`launcher.py:558-561`), not
baked into an image. Startup hooks generalize exactly that pattern, recipe-by-recipe.

## Lifecycle recap (what we can hook)

The instance is **long-lived**: `launch()` starts the harness member with PID-1 `sleep infinity`
(`launcher.py:833`); the agent is a *re-attachable* `<rt> exec -it … bash -l -c "<mise> &&
<harness>"` session (`_attach`, `launcher.py:873-878`). The default attach uses `os.execvp`
(`launcher.py:883`), which **replaces** the launcher process — so there is no host-side
"after the agent exits" moment on the normal path. (This is why **post-agent is dropped**, below.)

Two distinct moments matter:

- **Create path** (`launch()`): instance is created → hatago started → firewall applied
  (`:837`) → `_wait_hatago` (`:838`) → `_attach` (`:846`). Runs **once per instance create**;
  a re-attach to an already-running instance returns early at `:772`/`:776` and never reaches here.
- **Attach** (`_attach`): runs on **every** interactive attach, including re-attach.

```mermaid
graph LR
  A[create instance] --> B[start hatago]
  B --> C[harness: sleep infinity]
  C --> D[_apply_firewall]
  D --> E[_wait_hatago]
  E --> NS[new-session hooks*]
  NS --> PA[pre-agent hooks]
  PA --> ATT[_attach]
  ATT --> PS[pre-session hooks] --> H[harness]
  RE[re-attach running instance] --> ATT
```
\* new-session fires only when its recipe's declared sentinel path is absent in the project.

## The three hooks

| Hook | Where it runs | Re-runs? | Gate |
| --- | --- | --- | --- |
| `new-session` | create path, after `_wait_hatago`, before `pre-agent` | only while the sentinel is missing | recipe declares `when_missing: <path>`; fires iff `<project>/<path>` is absent |
| `pre-agent` | create path, after `new-session`, before `_attach` | every instance create (NOT on re-attach) | none |
| `pre-session` | inside `_attach`, before the harness command | every interactive attach (incl. re-attach) | none |

- **`new-session`** = one-time, per-project bootstrap. "First time this project folder is opened."
  Detection is the recipe-declared sentinel (`when_missing`), checked **host-side** against the
  project dir (`(project_path / when_missing).exists()`), not a separate marker — this directly
  matches "detect when the local state folder is missing" and survives re-creates: if the state dir
  exists the hook is skipped. Beads: `when_missing: .beads`, script runs `bd init --stealth`.
- **`pre-agent`** = per-instance-create setup that must happen before the agent attaches but does not
  need a one-time guard (e.g. start a background daemon the instance needs).
- **`pre-session`** = per-attach prep (e.g. print `bd ready`, refresh state). Chained into the
  attach shell so it works despite `os.execvp`:
  `shell_cmd = f"{mise_init} && {pre_session_cmds} && {harness_cmd}"`.

**post-agent: intentionally not built.** The default attach `os.execvp`s, so a host-side post hook
would only fire for `--rm` sessions (`launcher.py:886-891`) — inconsistent. No current recipe needs
teardown-time work. Revisit only if one does; the robust implementation would chain it into the
attach shell (`… ; <post>`), which forces per-session semantics.

## Visible logging (required)

Each hook MUST be announced host-side **before** it runs, naming the recipe + phase + script, so the
user recognizes where a side effect comes from. Mirror the existing `_out.print` INFO style:

```
[INFO] hook new-session: beads — hooks/new-session.sh
[INFO] hook pre-session: beads — hooks/pre-session.sh
```

## Schema (additive — `hooks` is already reserved)

`hooks` is already a forward-parsed `Recipe.raw` field whose string values pass through pin
validation (`schema.py:159-168`, `schema.py:411-417`). Give it a typed shape. A bare string is
shorthand for `{script: <path>}`; `new_session` requires `when_missing`.

```yaml
hooks:
  new_session:
    script: hooks/new-session.sh
    when_missing: .beads      # relative to project root; hook fires only when this path is absent
  pre_agent: hooks/pre-agent.sh
  pre_session: hooks/pre-session.sh
```

- Script paths are relative to the recipe dir (like `skills[].path`).
- `Recipe` gains a typed `hooks` field (`new_session`/`pre_agent`/`pre_session`), each
  `{script, when_missing?}`.
- Pin validation: hook **script paths** are not downloads (no `@latest`/`:latest`/`--branch`), so
  `_recipe_raw_strings` tolerates them already — but confirm a nested `new_session: {script,
  when_missing}` dict does not trip it (it currently only collects top-level string values of the
  `hooks` dict; nested dicts are skipped, which is fine).

## Implementation outline

1. **schema.py** — typed `Hook`/`Hooks`, parse string + dict forms, attach to `Recipe`.
2. **assemble.py / emit.py** — collect each recipe's hooks in **recipe order** and emit into the
   profile:
   - scripts → `profiles/<stack>/hooks/<phase>/<NN>-<recipe>.sh` (`NN` = recipe index for
     deterministic ordering; mirror the skills/commands fan-out at `assemble.py:111-115`).
   - a manifest → `profiles/<stack>/hooks/manifest.json`:
     `[{phase, recipe, script, when_missing?}]` in run order, read by the launcher at runtime.
3. **launcher.py**
   - `_build_mount_args` (`:514-566`): mount `profiles/<stack>/hooks` →
     `<CONTAINER_HOME>/.harnessed/hooks:ro`.
   - `launch()` after `_wait_hatago` (`:838`), before `_attach` (`:846`): read the manifest; for
     each `new_session` entry, if `(project_path / when_missing)` is absent, log + run via
     `<rt> exec -w <start_dir> <inst> bash <ctr_hooks>/new-session/<NN>-<recipe>.sh`; then run each
     `pre_agent` entry the same way (no gate). cwd = `start_dir` so the project dir is `$PWD`.
   - `_attach` (`:849`): build a `pre_session` command string from the manifest and chain it into
     `shell_cmd` before `{harness_cmd}` (host-side log line per hook first).
4. **docs** — fold the typed `hooks` shape into `docs/guides/recipe-authoring.md` (it currently
   lists `hooks` as a forward-parsed-only field at line ~71).

## Contracts / caveats to document

- **Idempotent.** `pre-agent` re-runs on every instance create (e.g. `--fresh`); `new-session`
  re-runs whenever its sentinel is still missing; `pre-session` runs on every attach. Hooks must
  tolerate re-execution. (`bd init` is naturally idempotent.)
- **Failure policy (decide):** proposal — `new-session`/`pre-agent` failure is **advisory** (log a
  warning, continue to attach) rather than aborting launch, matching the advisory posture of the
  firewall/scan surfacing. A recipe that needs hard-fail can `exit` and we revisit.
- **Runtime-agnostic language.** Hooks run via `<rt> exec` on the harness **instance/container** —
  this works identically for podman and docker. No `pod`-specific behavior; do not name anything
  "pod" in the hook code paths.

## Testing

- **Unit:** `schema` parses both hook forms; `assemble`/`emit` write the scripts + manifest in
  recipe order; pin validation accepts hook script paths.
- **Integration (`HARNESSED_PODMAN=1`):** a throwaway recipe whose hooks each append a line to a
  file in the project dir — assert (a) `new-session` writes only when its sentinel is absent and not
  on a second launch, (b) `pre-agent` writes once per create, (c) `pre-session` writes on each
  attach. Add to `tests/` alongside the existing recipe-integration tests.

## Open questions

1. Should `new-session` also be re-checked on **re-attach** (sentinel deleted while the instance
   keeps running)? Proposal: no — keep it create-path only; `--fresh` re-checks. Document the limit.
2. Hook env beyond cwd — do hooks need any harnessed-provided env (e.g. `HARNESSED_STACK`,
   `BEADS_DIR`)? Beads sets `BEADS_DIR` itself in its script; keep the framework env minimal.

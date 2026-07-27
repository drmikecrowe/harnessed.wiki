# Beads (issue tracking) with harnessed

`bd` ([beads](https://github.com/gastownhall/beads)) is a graph issue tracker that keeps your issues
in a database in your repo instead of in someone's SaaS. **harnessed runs the database for you, and
makes `bd` behave the same everywhere you type it.**

That second half is what this page is about. Running a per-project database server is easy; making
it *boring* is not. The interesting failures are never crashes — they are a `bd` that answers
confidently about the wrong repository, or refuses to reach a database that is sitting right there,
healthy. harnessed's job is to make those impossible, or to refuse loudly instead of guessing.

## Setup

Add a beads recipe and the service to your stack:

```yaml
# catalog/stacks/<your-stack>/stack.yaml
recipes: [beads/team]        # or beads/stealth
services: [beads-server]
```

`beads/team` keeps `.beads/` **in the repo, git-tracked** — your team shares the tracker.
`beads/stealth` keeps it **outside the repo entirely** — zero git footprint. Placement is the only
difference; both run one `dolt sql-server` per project.

On first launch in an uninitialized workspace, harnessed offers to run `bd init` and waits for you:

```
Setup for beads-team will change this repository:
  bd init will create and COMMIT beads' files into this repository — AGENTS.md, CLAUDE.md,
  .codex/, .claude/settings.json and .agents/skills/beads/ (18 files on bd 1.1.0) — and point
  this workspace at the project's beads-server. Everyone who pulls this repo gets them.
Proceed? [y/N]
```

Declining skips that launch only; you are asked again next time, because the workspace still is not
initialized. A launch with no terminal to ask — CI, a script — skips it and says so rather than
committing to your repo unattended.

Then run `bd setup <harness> --project` once and restart the agent to wire the `bd prime` workflow
into your harness.

## What you can rely on

### `bd` answers about the repo you are standing in

A `bd` wrapper leads your `PATH` and re-derives the workspace from your current directory on **every
invocation**. Connection details that harnessed set when it launched are a fallback, never the
answer.

This matters because a stale project reaches a process by several routes — one agent process hosting
sessions in more than one project, the daemon forking background jobs with its own launch
environment, ordinary inherited shell state. The wrapper is indifferent to which one you hit: it
asks the same question bd asks, in the directory you are actually in.

When it cannot resolve a foreign project completely, it refuses and tells you why:

```
$ cd ~/code/other-project && bd list
bd (harnessed shim): ~/code/other-project has a beads workspace, but no reachable beads-server for it.
  This session's harnessed launch is bound to ~/code/this-project and will not run bd against
  another project's database over the wrong server. Launch harnessed in ~/code/other-project,
  or cd back to the launch project.
```

A refusal is the point. Half-retargeting — reading one project's issues over another project's
server — is how issues end up in the wrong database.

Escape hatch: `HARNESSED_BD_SHIM=off bd …` uses the launch workspace regardless of where you stand.

### `bd` works in a plain terminal, not only inside the agent

Each launch writes two files:

- `mise.local.toml` in your repo, containing only a pointer, and
- the values themselves in a `0600` file under `$XDG_STATE_HOME/harnessed/project-env/`.

The split is deliberate: **the pointer is in your repo, the password is not.** Credentials are
referenced, never copied into a source tree.

[mise](https://mise.jdx.dev) applies that env per directory, which requires activation in your shell
(`eval "$(mise activate zsh)"` in your `~/.zshrc`). Activation is an interactive-shell hook, so this
covers **you, typing `bd` in a terminal**. Agent-spawned shells, daemon jobs, hooks and scripts do
not need it — the wrapper above already resolves them correctly.

`mise.local.toml` is added to your `.gitignore` automatically. If you already have one, harnessed
leaves it alone and prints the two lines to add.

### The connection does not go stale

Each project's server port is allocated once and recorded in
`$XDG_DATA_HOME/harnessed/svc-ports.json`. It survives restarts, reboots and `--fresh`, so the
configuration above stays correct. The registry is machine-wide, so two projects never share a port.

The port binds to `127.0.0.1` and the server requires a password, so nothing on your network reaches
your issues.

### Your database stays yours

Dolt keeps its user table **inside the data directory** — which, in team placement, is your repo. A
password set on the server is therefore a change to *your project's database*, not just to
harnessed's view of it, and it would lock out any client that expects dolt's default passwordless
`root` — including bd's own `bd dolt start`.

So the password exists, and every client that needs it gets it through the mechanism above. The
workspace belongs to you; harnessed configures access to it rather than taking ownership of it.

## One engine per project

Dolt takes an **exclusive lock** on the data directory, so exactly one server can own it. If a host
`dolt` already holds yours, the launch stops and names it:

```
error: service 'beads-server' cannot start: a host 'dolt' process already holds ~/code/proj/.beads
  PID 1348808: dolt sql-server -H 127.0.0.1 -P 32813 --loglevel=warning
  Stop it and retry, or run this stack with --host so it uses that server instead.
```

Stop the other server with `bd dolt stop` and relaunch.

## Sharing the tracker

A teammate without harnessed must be able to use the tracker, so nothing machine-specific is ever
written into `metadata.json` — the file `bd init` commits. They clone the repo, run plain `bd`, and
get bd's ordinary behaviour.

Git sync is a host command:

```bash
harnessed svc sync beads-server --stack <stack>
```

`bd dolt push` from inside an agent is not supported.

## Troubleshooting

| Symptom | What it means |
| --- | --- |
| `database "…" is locked by another dolt process` | Two engines want one data dir. See *One engine per project*. |
| `Access denied for user 'root'` | The client has no password. Check `mise.local.toml` exists and `mise env` shows `BEADS_DOLT_*`; confirm mise is activated in your shell. |
| `bd list` shows another project's issues | The wrapper is not on `PATH`. `command -v bd` should resolve inside a `bd-shim` directory. |
| `bd doctor` reports a connection failure that isn't real | If `bd list` works, your workspace is fine. |
| `No active beads workspace found` | `bd` is outside the repo with no `BEADS_DIR`. `cd` into the project. |

# Beads (issue tracking) with harnessed

`bd` ([beads](https://github.com/gastownhall/beads)) is a graph issue tracker that keeps your issues
in a database in your repo instead of in someone's SaaS. **harnessed runs the database for you, and
makes `bd` behave the same everywhere you type it.**

That second half is the part worth reading this page for. A per-project database server is easy to
start and surprisingly hard to make *boring*: the failure modes are not crashes, they are a `bd` that
answers confidently about the wrong repository, or refuses to connect to a database that is sitting
right there, healthy. Every guarantee below exists because that happened — each one is a class of
silent wrong answer that harnessed now makes impossible, or refuses loudly rather than guess.

If you have ever had an issue tracker file work into the wrong project and not notice for a day,
this is the page.

The engineering rationale, the decision record and the incident history live in
[BEADS.md](https://github.com/drmikecrowe/harnessed/blob/main/BEADS.md) — read that if you are
changing how the integration works, not if you are using it.

## What you get

Add a beads recipe to your stack and one `dolt sql-server` runs per project, in a container, and
every `bd` you type talks to it:

```yaml
# catalog/stacks/<your-stack>/stack.yaml
recipes: [beads/team]        # or beads/stealth
services: [beads-server]
```

`beads/team` keeps `.beads/` **in the repo, git-tracked** — your team shares the tracker.
`beads/stealth` keeps it **outside the repo entirely** — zero git footprint. Placement is the only
difference; both run the same engine.

## What you stop having to think about

Four guarantees. Each was a real failure with a real cost — the first one silently attributed a
day's work to the wrong project, and the last one locked a team out of their own issue database.
If you hit any of them anyway, that's a bug: please file it.

### 1. `bd` answers about the repo you are standing in

One agent process can host sessions in several projects — Claude Code's session switcher does this
routinely. The connection details are resolved once, when harnessed launches, against the project it
launched in. Left alone, a session opened in a *different* project inherits those and `bd list`
cheerfully lists the **first** project's issues, with no error at all.

harnessed puts a `bd` wrapper ahead of the real one on `PATH`. It re-resolves the workspace from
your current directory on every invocation, and when it cannot resolve a foreign project completely
it **refuses and says why**, rather than showing you plausible wrong data:

```
$ cd ~/code/other-project && bd list
bd (harnessed shim): ~/code/other-project has a beads workspace, but no reachable beads-server for it.
  This session's harnessed launch is bound to ~/code/this-project and will not run bd against
  another project's database over the wrong server. Launch harnessed in ~/code/other-project,
  or cd back to the launch project.
```

Escape hatch: `HARNESSED_BD_SHIM=off bd …` uses the launch workspace regardless of where you stand.

There are three separate ways a stale project can reach a process — the session switcher above, the
daemon forking background jobs with its own launch environment, and inherited shell state. The shim
is deliberately indifferent to which one you hit: it re-derives the answer from your current
directory every single time, so none of them can produce a confident wrong answer.

### 2. `bd` works in a plain terminal, not just inside the agent

harnessed used to configure only the agent it launched. Anything else in the repo — `bd` in your own
terminal, a `claude` you started yourself, a git hook — saw none of it, fell back to bd's
auto-start, collided with the sidecar's lock on the database, and told you to run `bd bootstrap` on a
workspace that was perfectly healthy.

Now the **project** carries its own configuration. On launch, harnessed writes:

- a `mise.local.toml` in your repo containing nothing but a pointer, and
- the actual values in a `0600` file under `$XDG_STATE_HOME/harnessed/project-env/`.

[mise](https://mise.jdx.dev) loads it for any process whose working directory is under the project,
so a plain `bd` is configured like everything else. The split is deliberate: **the pointer is in
your repo, the password is not.** Credentials are referenced, never copied into a source tree.

This covers **you**, in a terminal. It requires mise to be activated in your shell
(`eval "$(mise activate zsh)"` in your `~/.zshrc`) — activation is what applies per-directory env,
and it only fires in interactive shells. Agent-spawned shells, daemon jobs, hooks and scripts do
not get it, and do not need it: they are covered by the launch environment plus the `bd` shim in
(1), which re-resolves per invocation regardless of what they inherited.

`mise.local.toml` is added to your `.gitignore` automatically. If you already have one, harnessed
never rewrites it — it prints the two lines to add and leaves your file alone.

### 3. The connection does not go stale

The sidecar's port is allocated **once per project** and recorded in
`$XDG_DATA_HOME/harnessed/svc-ports.json`. It survives restarts, reboots and `--fresh`, so the
configuration written in (2) is still correct tomorrow. The registry is machine-wide, so two
projects are never handed the same port.

The port is bound to `127.0.0.1` and the server requires a password, so nothing on your network can
reach your issues.

### 4. harnessed does not take ownership of your database

This one is worth understanding, because it is counter-intuitive and it bit us hard.

Dolt stores its **user table inside the data directory** — which, in team placement, is your repo.
So password-protecting the sidecar does not just protect the sidecar: it rewrites the credentials of
*your project's database*. Every client that assumes dolt's default passwordless `root` is then
locked out of your own issues, permanently. That includes bd's own `bd dolt start` server, which
will happily start on the directory and then fail to log in to it.

harnessed's rule is that the workspace belongs to you. The password still exists (bd authenticates
over TCP correctly), but it is delivered to every client that needs it via (2), rather than being
known only to harnessed.

## First-time setup

`bd init` in team placement **creates and commits about 18 files** into your repo — `AGENTS.md`,
`CLAUDE.md`, `.codex/`, `.claude/settings.json`, `.agents/skills/beads/**`. That is a decision about
a repo your teammates share, so harnessed offers and waits:

```
Setup for beads-team will change this repository:
  bd init will create and COMMIT beads' files into this repository — AGENTS.md, CLAUDE.md,
  .codex/, .claude/settings.json and .agents/skills/beads/ (18 files on bd 1.1.0) — and point
  this workspace at the project's beads-server. Everyone who pulls this repo gets them.
Proceed? [y/N]
```

Declining is not remembered as a dismissal — you are asked again next launch, because the workspace
still is not initialized. Nothing runs without a terminal to ask: a scripted or CI launch skips it
and says so rather than assuming consent.

Afterwards, run `bd setup <harness> --project` once and restart the agent to wire the `bd prime`
workflow into your harness.

## One engine per project

The sidecar holds an **exclusive lock** on the database directory — that is dolt, not a harnessed
choice. Only one server can own it, so if a host `dolt` is already holding your `.beads`, the launch
stops and names it:

```
error: service 'beads-server' cannot start: a host 'dolt' process already holds ~/code/proj/.beads
  PID 1348808: dolt sql-server -H 127.0.0.1 -P 32813 --loglevel=warning
  Stop it and retry, or run this stack with --host so it uses that server instead.
```

That guard is a feature. Stop the other server (`bd dolt stop`) and relaunch.

## Sharing the tracker

A teammate without harnessed must still be able to use the tracker — that constraint is why nothing
machine-specific is ever written into `metadata.json`, which `bd init` commits. They clone the repo,
run plain `bd`, and get bd's ordinary behaviour. Git sync is a host command:

```bash
harnessed svc sync beads-server --stack <stack>
```

`bd dolt push` from inside an agent is not supported.

## Troubleshooting

| Symptom | What it means |
| --- | --- |
| `database "…" is locked by another dolt process` | Two engines want one data dir. See *One engine per project*. |
| `Access denied for user 'root'` | The client does not have the password. Check that `mise.local.toml` exists and `mise env` shows `BEADS_DOLT_*`. |
| `bd list` shows another project's issues | The shim is not on `PATH`. Check `command -v bd` — it should resolve inside a `bd-shim` directory. |
| `bd doctor` reports a connection failure that isn't real | Known bd behaviour on some configurations; if `bd list` works, your workspace is fine. |
| "No active beads workspace found" | `bd` is running outside the repo with no `BEADS_DIR`. `cd` into the project, or check (2). |

# Ultra-detailed design review prompt

A full-project design review, reconciliation, and independent audit — meant to run **inside a
harnessed-built dogfood stack**, not a plain host session. The stack gives the reviewing agent
persistent task tracking (`beads`), a durable notebook (`agent-carnet`), compressed tool output
(`rtk`), terse working-mode output (`caveman`), and a structural code graph
(`codebase-memory-mcp`) — all genuinely useful for a task this size: 16+ branches, a separate
`docs/` wiki repo, and several spec docs that may already be stale by the time this runs.

- **Operator (you):** build and launch the stack below, then hand the agent inside it the prompt
  block further down.
- **A plain host session, no stack:** skip to the "Fallback" note at the end — the phases still
  work, just without the tool-assisted parts; strike those instructions as you go.

## Stack setup (operator)

```yaml
# catalog/stacks/claude_review-harness/stack.yaml
name: claude_review-harness
harness: claude
recipes: [beads, agent-carnet, caveman, rtk, codebase-memory-mcp]
```

`beads`, `agent-carnet`, `caveman`, `codebase-memory-mcp` are on `main` as of this writing. `rtk`
is pending merge (PR #15) — if it hasn't landed yet, add it from the `recipe-rtk` worktree (copy
`catalog/recipes/rtk/` into your working tree, or wait for the merge) before building.

```bash
harnessed build claude_review-harness
harnessed claude_review-harness    # launch + attach, with THIS repo as the mounted project
```

Once attached, hand the agent the prompt below.

---

````markdown
# Task: ultra-detailed design review of the harnessed project

You are running inside a `claude_review-harness` container — confirm before doing anything else:
you should have `bd` (beads) on PATH, a `.carnet/` notebook available, the `rtk` CLI, the
`caveman` skill loaded, and `codebase-memory-mcp`'s MCP tools connected through hatago. If any of
these are missing, stop and tell the operator — the phases below assume they're real, not
optional flourishes.

## How to use the stack's tools across this review

- **`bd` — the source of truth for tracked work**, not markdown bullets. Every branch in Phase 1
  becomes a `bd` issue (tested? merge-ready? blockers?). Every roadmap item in Phase 3 becomes a
  `bd` issue with real dependency edges where one thing blocks another. Markdown docs at the end
  should *describe* what's in `bd`, not duplicate it as a second source of truth that can drift.
- **`.carnet/` — durable notes that survive compaction**, not a chat scratchpad. Write one note
  per phase as you complete it (`.carnet/review/phase1-branch-inventory.md`,
  `.carnet/review/phase3-roadmap-decisions.md`, etc.) so a context compaction or session restart
  doesn't lose findings you've already made. Re-read your own notes before assuming you need to
  re-derive something.
- **`rtk` — wrap the heavy investigation commands.** Phase 1 runs `git`/`fd`/`rg` across 16+
  worktrees; that output is exactly what `rtk` exists to compress before it reaches your context.
  Use `rtk git status`, `rtk read <file>`, etc. instead of the raw commands wherever you're doing
  broad exploration rather than a targeted single check.
- **`caveman` — use it for your own working narration during Phases 1–3, not for Phase 4's
  deliverables.** Terse output is a genuine win while you're grinding through branch inventories
  and roadmap reconciliation — you don't need prose there. But the actual files you write in
  Phase 4 (user-facing capability docs) need normal, readable prose regardless of how tersely
  you've been talking to the operator. Don't let caveman-mode leak into the deliverables.
- **`codebase-memory-mcp` — your primary tool for Phase 2's structural questions**, not a
  supplement to grep. Use `search_graph`/`trace_path`/`get_architecture` to answer "what calls
  what" and "is this actually referenced anywhere" instead of re-deriving it from raw file reads.
  `detect_changes` is specifically suited to Phase 1's "what did this branch actually touch"
  question — prefer it over a manual `git diff` read where it applies.

## Starting context you need

- `main` is the trunk. Run `git worktree list` — don't trust any branch list from outside this
  session, it will be stale by the time you read it.
- `docs/` is a **separate git repository** per worktree (a live clone of the GitHub wiki, not a
  submodule) — `git status` in the main repo won't show docs changes; check `git -C docs status`
  separately. It carries real, recent work: an updated `ROADMAP.md`, guides, research docs, and
  design specs. Read what's there before assuming anything is missing or stale.
- `web/` (in `main`) is a real Astro site — a harness-comparison marketing page. This is the "user
  website" Phase 4 feeds into — don't invent a separate doc site.
- Several recipes exist only as unmerged branches and have never been build/test-verified
  end-to-end. "Exists in a branch" does not mean "works" — Phase 1 checks this explicitly.

## Phase 1 — Inventory every branch before touching anything

For each worktree/branch: what it adds, whether it's been tested (build + capability test, not
just `pytest`), and whether it conflicts with or duplicates another branch. Recipes sharing
`catalog/base/Dockerfile.harnessed-base` or touching `schema.py` are the likely collision points.

**File one `bd` issue per branch**, fields: adds-what, tested-how, merge-ready (y/n), blockers
(as dependency edges to other issues where one branch blocks another). Use `codebase-memory-mcp`'s
`detect_changes` to characterize each branch's actual diff against `main` rather than reading it
by hand. Use `rtk` for the `git`/`fd`/`rg` legwork.

**Do not merge anything yet.** This phase is inventory only.

## Phase 2 — Re-map the codebase

Run the `/map-codebase` skill against `main`. This regenerates
`docs/codebase/{ARCHITECTURE,STRUCTURE,CONVENTIONS,INTEGRATIONS,STACK,TESTING,CONCERNS}.md`.

Cross-check its output against `codebase-memory-mcp`'s own graph (`get_architecture`,
`search_graph`) where the two might disagree — `/map-codebase`'s subagents read files fresh each
time; cbm has a persisted index that can catch something a one-pass read misses, and vice versa.
Note any discrepancy in `.carnet/review/phase2-map-discrepancies.md` rather than silently picking
one source.

Map `main` only — annotate afterward with "also exists on branch X, unmerged" from Phase 1's `bd`
issues, rather than trying to map a hypothetical merged-everything state that doesn't exist.

## Phase 3 — Reconcile the roadmap

`docs/todos/ROADMAP.md` has been substantially rewritten more than once this project's history
after being found stale (describing as "planned" work that had already shipped). Don't assume
it's still accurate now either. Cross-reference it against:

- Phase 1's `bd` issues (branch inventory)
- Phase 2's codebase map (what's actually implemented, not just documented)
- Every doc under `docs/todos/*.md` — each dated spec/planning doc needs a disposition: done / in
  progress / still accurate / superseded and should move to `done/`. **File each disposition as a
  `bd` issue**, don't just narrate it.
- `docs/research/*.md` — first-hand technical research (home-folder layouts per harness,
  rules-directory support) that the roadmap's technical claims need to stay consistent with.

Output: an updated `ROADMAP.md` whose "next actions" section is a human-readable rendering of the
`bd` issue graph, not a parallel, driftable list.

## Phase 4 — User-facing capability documentation

**Drop caveman-mode for this phase.** Using Phase 1's branch inventory and
`docs/guides/recipe-catalog.md` (developer-facing categorization of every recipe, overlaps, and
harness support) as source material, write user-facing content for the `web/` Astro site: what
harnessed does, which harnesses it supports, which tools/recipes are available, and the
team-deployable-configuration story (see the "governing principle" section in
`docs/todos/2026-07-02-cross-harness-identity-and-rules.md` — containerize configuration, not
storage).

Stay factually accurate against Phase 1 and Phase 3's findings: don't claim a recipe works if
Phase 1 found it untested; don't claim a feature exists if Phase 3 found it's still a spec.

## Phase 5 — Independent deep review

Only after Phases 1–4 are complete: spawn a **fresh agent on the Opus model**, with **no memory of
how this review was conducted**, running against the **same `claude_review-harness` stack** so it
can independently query `bd` and `codebase-memory-mcp` rather than trust your prose about them.
Hand it the final state (updated `ROADMAP.md`, codebase map, `bd` issue graph, the new user docs)
as things to read/query itself — not a summary you write for it. It may read your `.carnet/` notes
for context, but its own verification must come from directly querying `bd`/cbm/the codebase, not
from trusting what the notes claim.

Ask it to independently assess:

- Design coherence — does the roadmap's stated direction match what the codebase map shows is
  built? Any contradictions across docs?
- Dead code — anything cbm's graph shows with no incoming references that no `bd` issue, recipe,
  or test accounts for
- Unresolved concerns — re-check anything flagged "unverified"/"open question"/"TBD" across every
  doc touched in Phases 1–4; is any of it actually blocking something the roadmap now claims is
  ready?
- Scattered/orphaned scope — anything Phase 1's `bd` issues surfaced that isn't reflected anywhere
  in the reconciled roadmap

This agent should be adversarial, not confirmatory. Report its findings verbatim, not summarized
into agreement.

## Fallback (no stack, plain host session)

Same five phases; replace `bd` issues with a plain `TaskCreate`/`TaskUpdate` list, replace
`.carnet/` notes with markdown files in a scratch directory, skip the `rtk`/caveman guidance
entirely, and use whatever code-search tools are actually available for Phase 2's cross-check
instead of `codebase-memory-mcp`.
````

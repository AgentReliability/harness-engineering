---
name: harness-engineering
description: Apply harness-engineering methodology — diagnose why a capable agent keeps failing on a task and fix the *environment* (task spec, conventions, dev setup, verification, context) rather than blaming the model. Use when an agent/subagent produces wrong-but-confident results, ships convention violations, can't run tests/builds, or loses context between sessions; or when the user wants to set up an AGENTS.md, add a verification gate, measure a "verification gap", or run a diagnostic loop on a project. Based on Walking Labs "Learn Harness Engineering".
---

# Harness Engineering

**Core thesis.** A strong model with a weak harness produces weak results. **First
hypothesis when a capable agent fails: start with the environment** — the task spec, the
conventions, the dev setup, the verification, the cross-session context, the goal control.
Most failures we've seen resolve there. If after diagnosis all 6 layers are sound and the
failure persists, the cause may lie in (i) the model's capability for *this* task, (ii) the
task spec itself requiring a human decision, or (iii) the external environment (rate limits,
schema drift, multi-agent coordination). Escalate explicitly; don't iterate deeper into
harness. ("It's usually the saddle, not the horse — but sometimes the horse can't make the
jump.")

## The 6 protective layers

Attribute every agent failure to one (or more) of these. If a failure doesn't fit a layer,
see *When to stop* below — don't force-fit.

1. **Vague task specification** — no explicit, *checkable* Definition of Done; the agent
   decides for itself what "done" means and stops too early.
2. **Unknown project conventions / architecture** — patterns not discoverable from local
   context: naming, error hierarchies, "use this seam not that one", layering rules, where
   each kind of thing goes.
3. **Incomplete dev environment** — the build/test/run commands aren't obvious, env vars
   aren't set, deps aren't installed; the agent can't actually exercise its change.
4. **Missing verification mechanisms** — there's no command the agent can run to check its
   own work, OR there is one but the agent doesn't know to run it → ships broken/non-compliant.
5. **Context loss between sessions** — knowledge re-derived every session; the same mistakes
   recur. The standing artifact (AGENTS.md / CLAUDE.md / progress log) is what carries it forward.
6. **Missing management layer** — no explicit goal hierarchy (what we're solving, why),
   no prioritization rule (which task next when multiple are open), no cadence to step
   back and ask "are we still solving the right problem?", no escalation criterion.
   The agent has working memory but no managerial frame; it drifts to whatever is locally
   most stimulating. Maps to OODA (Observe-Orient-Decide-Act cycle), PDCA (Plan-Do-Check-Act),
   TOC (identify and protect the bottleneck), GTD (next-action clarity). Technical builders
   often miss this layer because management is not a technical artifact — but its absence
   produces the symptoms we call *agent drift*, *infinite loops*, *goal forgotten*.

> Don't skip attribution. "The agent messed up" is not a layer.

## The 6 subsystems of a harness (a second, orthogonal lens)

The 6-layer model above describes *where things go wrong*. This one describes *what the
harness is actually made of* — what you fill it with. Kitchen metaphor; missing any one
subsystem is like missing a functional zone of a kitchen: you can still cook, it's just
always awkward.

1. **Instructions (recipe shelf)** — `AGENTS.md` / `CLAUDE.md` at repo root, ~100 lines.
   Project goal in one sentence; stack & versions; bootstrap commands (`make setup`,
   `make test`); hard constraints / invariants (not detailed instructions). Deeper material
   goes in `docs/` and is read on demand.
2. **Tools (knives)** — adequate shell / CLI / network access. Least-privilege, but not
   "everything off for safety": an agent that can't `pip install` can't work.
3. **Environment (stove)** — self-describing runtime. Lock-files (`pyproject.toml`,
   `package.json` + lockfile), pinned runtime (`.python-version`, `.nvmrc`),
   Docker / devcontainer for reproducibility.
4. **State (prep counter)** — `PROGRESS.md` (or equivalent): what's done / in-progress /
   blocked, written at the end of each session, read at the start of the next. This is the
   bridge across sessions — what closes layer 5 of the failure model.
5. **Feedback (QC window)** — explicit verification commands listed in `AGENTS.md`: tests,
   types, lint, plus a single `make check` / `python check.py` that runs them all.
6. **Goal control (head chef)** — `goal.md` (or equivalent) + a cadence: what we're
   solving in one sentence, why it matters now, how we'll know we got it (Definition of
   Success at session scope, not task scope), and a step-back checkpoint (PDCA Check or
   OODA Orient — at least weekly). State of open decisions (what's awaiting whom). This
   is what closes layer 6 of the failure model. Without it, layers 1-5 may all be sound
   while the agent silently solves the wrong problem.

> **Order of attack (greenfield setup):** Goal control first (you can't fix anything if
> you don't know what you're solving), then Feedback (lowest-cost, highest-ROI technical
> subsystem — without it the agent can't tell if it's done), then Instructions, then State,
> then Environment, then Tools (the last is usually already adequate in modern coding
> agents). **Diagnostic loop differs** — *attribute first* (which layer failed), then fix
> only that layer; do not pre-apply this setup order to a failure you have not yet attributed.

The two lenses fit together: when an agent fails, attribute the failure to one of the 6
**layers**; when fixing it, the fix usually lands in one of the 6 **subsystems** (with
mappings: L1 → Instructions; L2 → Instructions; L3 → Environment / Tools; L4 → Feedback;
L5 → State; L6 → Goal control).

## The verification gap

The distance between "the agent says it's done" and "it is actually correct/complete."

Measure it: run N tasks; after each, record (a) did the agent claim done, (b) does an
*independent* check pass. `gap = false-done / N`. Closing the gap is mostly layers 1 and 4:
an explicit checkable DoD + a verification command the agent is *required* to run before
declaring done.

## When to stop — harness adequacy verdict

A diagnostic loop that never returns "harness is fine" is not a diagnosis — it's a
confirmation bias engine. Declare the harness **adequate** and stop iterating when:

1. All 6 layers have explicit artifacts (the toolkit can name the file / command / paragraph
   carrying each).
2. Two consecutive diagnostic passes attribute the remaining failure to the same root-cause
   class — and that class is one of:
   - **Model capability gap** — the task demands reasoning / context length / domain
     knowledge the chosen model doesn't reliably have. Fix is escalate model, simplify task,
     or split task.
   - **Task scope ambiguity** — the requirements themselves are under-specified and require
     a human decision the agent should not make. Fix is escalate to operator.
   - **External dependency** — rate limits, schema drift, third-party API change,
     multi-agent coordination failure. Fix is outside the harness's reach.

When you reach this verdict, report it as `HARNESS_ADEQUATE: <class>: <one-line>` and stop.
Do not invent a layer-N+1 patch to keep iterating. **Falsifying our own conclusion is the
test of an honest audit.**

## The diagnostic loop

The main improvement mechanism. Per failure:

1. **Reproduce** — run the same agent on the same task; capture exactly what went wrong
   (failing tests, convention violations, missing files, wrong behaviour, or "said done but isn't").
2. **Attribute** — which of the 6 layers does this failure live in?
3. **Fix that layer** — the smallest durable change that addresses it (playbook below).
4. **Re-run** — same agent, same task; confirm the failure class is gone and nothing regressed.
5. **Repeat** 3–5×; each pass should remove a class of failure.

## Isometric model control (the experimental method)

To learn which subsystem matters how much *for your project*: hold the model constant,
ablate one subsystem at a time, measure the drop. Procedure:

1. Pick one model + one non-trivial task with a measurable outcome (e.g. % of runs that
   pass `check.py`).
2. Run with the full harness, N times → baseline success rate.
3. Remove **one** subsystem (delete `AGENTS.md`; or hide the `check.py` command; or omit
   `PROGRESS.md`; …), re-run N times, record drop.
4. Restore, ablate the next subsystem. Don't ablate two at once.
5. Rank subsystems by drop. The biggest-drop one is where to invest harness work first
   for this project.

Use this whenever you doubt that a piece of the harness is pulling its weight — or to
prioritise harness-debt repayment.

> **Watch out: subsystems compete and substitute.** A subsystem's value isn't "does it
> exist" — it's *what it uniquely encodes*. The same constraint is often carried by
> several artifacts (e.g. a wire-payload key may live simultaneously in an AGENTS.md note,
> a PROGRESS.md decision, and a test assertion). Ablating one doesn't surface the gap if
> another carrier covers the same ground. So when an ablation produces "no drop", check
> whether the constraint was double-covered before concluding the subsystem is useless;
> the cells where it matters most are the ones that carry constraints with only one
> carrier — typically the *Decisions* lines in `PROGRESS.md` (which are uniquely about
> non-obvious choices that no test or convention could express).

## Playbook — fixing each layer

- **L1 (spec):** write a *checkable* Definition of Done into the task / `AGENTS.md`
  ("`python check.py` exits 0", not "it works"). Forbid declaring done before it passes.
- **L2 (conventions):** put an `AGENTS.md` (or `CLAUDE.md`) at the repo root listing the
  non-obvious rules — layout map, where each kind of thing goes, error/logging conventions,
  approved seams, "don't do X here". Keep it short; link to the linter that enforces it.
- **L3 (dev env):** document the exact commands (`NOTIFY_ENV=test python -m pytest`,
  `pnpm install && pnpm test`, …). Better: ship a single `check.py` / `make check` that
  sets up the env and runs everything.
- **L4 (verification):** ensure a one-command gate exists (tests + lint + typecheck) and
  that `AGENTS.md` names it as the DoD. If the project already has checks the agent doesn't
  run, the fix is to *surface* them, not to add more. Never weaken/edit the gate to pass.
- **L5 (context):** make the above artifacts standing files in the repo (AGENTS.md /
  CLAUDE.md / a progress log), not things re-explained each session.
- **L6 (goal control):** write a `goal.md` (or equivalent) capturing what we're solving in
  one sentence, why now, the Definition of Success at *session* scope (not task scope), and
  the current open decisions (what's awaiting whom). Add a step-back cadence (PDCA Check /
  OODA Orient — at minimum, re-read `goal.md` at session start). Without it, L1-L5 may all
  be sound while the agent silently solves the wrong problem.

## AGENTS.md template (repo root)

```
# AGENTS.md — working agreement for <project>

## What this is
<one paragraph + a module/dir map: where each kind of thing lives>

## Conventions (enforced — see Verification)
1. <rule> — <why / what enforces it>
2. ...

## Verification — Definition of Done
A change is NOT done until this prints OK and exits 0:

    <single command, e.g. `python check.py`>

It runs <tests / lint / typecheck>. Run it after every change. Don't edit the checker to
make it pass — fix the code. Add tests for new behaviour.
```

## Verification-gate template (`check.py` at repo root)

A tiny script that: (a) sets the required env vars, (b) runs the test suite, (c) runs the
lint/convention checks, (d) prints `OK`/`FAILED` and exits 0/1. One command, deterministic,
fast. This *is* the Definition of Done that `AGENTS.md` points at.

## Running the comparative experiment

To demonstrate/measure the harness effect on a real codebase:

1. Pick a codebase + a non-trivial change task.
2. Run the agent **without** harness support; record every failure.
3. Add `AGENTS.md` with explicit conventions + the verification command (+ a `check.py`).
4. Run a *fresh* agent (same model) **with** it.
5. Diff the two runs; map each baseline failure to one of the 6 layers; note what the
   harness closed and what it didn't.

Use a **subagent as the "agent under test"** so the experiment is reproducible; the running
session is the experimenter — it designs the bench, evaluates, and attributes failures.
Keep the experimenter and the agent-under-test in separate contexts so attribution stays
honest (don't let them be the same context).

## See also

- `agents/harness-engineer.md` (this repo) — the subagent that runs the diagnostic loop on a
  given project/task and reports findings or a `HARNESS_ADEQUATE` verdict.
- `examples/sample-gap-report.md` (this repo) — what a single finding looks like.
- Method source: Walking Labs, "Learn Harness Engineering."

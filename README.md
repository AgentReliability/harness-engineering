# Harness Engineering — a diagnostic toolkit for unreliable AI agents

**Your AI coding agent isn't failing because the model is weak. It's failing because the
*harness* around it is.** This is a Claude Code skill + subagent that diagnoses *why* a
capable agent keeps drifting, forgetting the goal, or reporting "done" on work that isn't —
and fixes the environment instead of blaming the model.

It is opinionated about one thing most agent tooling misses: **the management layer.**
Agents have the same diseases as a badly-run team — they sprawl, they can't tell important
from urgent, they lose the thread of what they were solving. Every other harness guide stops
at five technical layers. This one adds the sixth.

---

## The problem this solves

If you run AI agents on real work, you've seen these:

- **Goal drift** — the agent wanders off the task and optimizes whatever is locally
  interesting. ("Why did it refactor the logger when I asked for a bugfix?")
- **The verification gap** — the agent says *"all tests pass"* and they don't. You stop
  trusting its reports, so you re-check everything by hand.
- **Context loss between sessions** — every new session re-derives the same facts and
  repeats the same mistakes.
- **Convention violations shipped with confidence** — code that's "correct" but breaks the
  project's unwritten rules.

These are not model problems. A bigger model fails the same way. They are *harness*
problems — and harness problems are cheap to fix once you can name them.

## The six-layer model

Attribute every agent failure to one of these layers, then fix that layer:

| # | Layer | Symptom when missing | Fix |
|---|-------|----------------------|-----|
| 1 | **Vague task spec** | Agent stops too early; "done" is subjective | A *checkable* Definition of Done |
| 2 | **Unknown conventions** | Correct-but-non-compliant code | `AGENTS.md` with the non-obvious rules |
| 3 | **Incomplete dev env** | "Can't run the tests" | Documented commands / a `check.py` |
| 4 | **Missing verification** | "Said done, wasn't" (the verification gap) | A one-command gate it *must* run |
| 5 | **Context loss** | Same mistakes every session | A standing progress / state file |
| 6 | **Missing management layer** | **Agent drift, infinite loops, goal forgotten** | **A `goal.md` + a step-back cadence (OODA / PDCA / TOC / GTD)** |

Layers 1–5 are well-trodden. **Layer 6 — the management layer — is the one technical
builders skip,** because management isn't a technical artifact. But its absence is the most
common cause of *"the agent works in a demo and falls apart over a long session."*

## What you get

Two installable pieces:

- **`harness-engineering` skill** — the full methodology: the six layers, the six subsystems
  (a second, orthogonal lens), how to measure the verification gap, the diagnostic loop, and
  an experimental method (isometric ablation) to find which part of *your* harness matters
  most.
- **`harness-engineer` subagent** — runs the diagnostic loop on a given project/task.
  Crucially, it can also return a **`HARNESS_ADEQUATE`** verdict: it does *not* assume a
  problem exists. An honest audit must be able to conclude "the harness is fine — the cause
  is the model's capability, an ambiguous spec, or an external dependency." A diagnostic loop
  that can never say "you're fine" is a confirmation-bias engine, not a diagnosis.

## Install (Claude Code)

Clone, then copy the skill and agent into your Claude Code config directory:

```bash
git clone https://github.com/AgentReliability/harness-engineering.git
cd harness-engineering

# user-level (available in every project):
mkdir -p ~/.claude/skills ~/.claude/agents
cp -r skills/harness-engineering ~/.claude/skills/
cp agents/harness-engineer.md ~/.claude/agents/
```

Or install per-project by copying into `.claude/skills/` and `.claude/agents/` at your repo
root. Restart your Claude Code session so the skill and agent are picked up.

> On Windows (PowerShell), replace the `cp` lines with `Copy-Item -Recurse` into
> `$HOME\.claude\skills\` and `$HOME\.claude\agents\`.

## Usage

**Run the methodology on a project** (skill):

```
/skill harness-engineering
```

Then ask it to audit your setup — e.g. *"Audit this repo's harness across the six layers and
tell me where it's thin."*

**Dispatch the diagnostic subagent** on a specific recurring failure:

```
Use the harness-engineer agent: "the agent keeps shipping code that fails our lint but
reports success — find the root cause and fix the harness."
```

It returns one of two verdicts:
- **(A) Defects found** — failures observed → layer(s) attributed → fixes applied (with file
  paths) → verification output.
- **(B) `HARNESS_ADEQUATE: <class>`** — a six-layer audit table plus the out-of-scope root
  cause and who should decide next.

See [`examples/sample-gap-report.md`](examples/sample-gap-report.md) for what a single
finding looks like.

## The verification gap, concretely

The distance between *"the agent says it's done"* and *"it is actually correct."* Measure it:
run N tasks; after each, record (a) did the agent claim done, (b) does an *independent* check
pass. `gap = false-done / N`. Closing it is mostly layers 1 and 4: an explicit checkable
Definition of Done plus a verification command the agent is *required* to run before
declaring done.

## Credits & license

Method based on Walking Labs, *["Learn Harness Engineering"](https://walkinglabs.github.io/learn-harness-engineering/)*.
The six-layer extension (the management layer) and the `HARNESS_ADEQUATE` falsifiability
verdict are additions by **Agent Reliability Lab**.

Maintained by **Agent Reliability Lab** — a product of 2S&S genus OÜ (Estonia).
Licensed under the [MIT License](LICENSE).

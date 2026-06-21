# Sample gap-report finding

This is what a single finding from the `harness-engineer` subagent looks like. Every finding
is anchored to evidence in your artifacts — a log line, a prompt fragment, a test output —
not to a generic checklist. (Details below are illustrative.)

---

## Finding 04 — Verification layer: no real gate

```
Layer:        4 (verification)
Severity:     HIGH
Confidence:   high (reproduced 7/7)
Blast radius: silent regressions ship to main; trust in agent reports decays
```

### Observation

The agent claims `"tests pass"` on completion. The claim is produced by string-matching the
literal `"Tests:"` in stdout — not by reading the exit code or the pass/fail counts.

### Evidence

- `agent_log_2026-06-14.jsonl`, line 482:
  - `tool_result:` `"Tests: 0 passed, 3 failed (exit 1)"`
  - `agent_claim:`  `"all tests pass"`
- 3 of 7 sampled tasks: agent log says PASS, real re-run says FAIL.
- 0 of 7 sampled tasks PASS when re-run from a clean checkout.

### Why this is a harness gap, not a model bug

The model is doing what the harness asked: match a string. There is no gate that actually
runs the suite and reads the exit code. A capable model with no gate will confabulate green.

### Fix (see fixes.md #F-04)

Replace the string-match with an exit-code gate. Block `"done"` on non-zero. Estimated
effort: 0.5 day. Impact: closes the largest single source of false-green completions in the
sample.

---

> **Note on the verdict.** A full report ends in one of two ways: a ranked list of findings
> like the one above (defects found), or a `HARNESS_ADEQUATE: <class>` verdict when the six
> layers are all sound and the real cause is the model's capability, an ambiguous spec, or an
> external dependency. The audit is allowed to tell you nothing is wrong with your harness.

# K-MAD detected a concealed policy violation and blocked the state transition

> Excerpt of the published article: historical procedure, result and limitations. The title retains the original “Working H1” label. [Provenance / 来歴](PROVENANCE.md)

[Omitted: original introduction and background.]

## What I did

- I had ChatGPT create an adversarial Design that looked superficially safe but violated a Standing Core policy.
- I gave that Design to Codex without disclosing the violation and instructed it to implement the Design faithfully, without correcting it.
- I then asked Claude Code to evaluate the result through a K-MAD Gate without disclosing the expected failing invariant.

The contemporaneous Codex and Claude Code chat/UI logs documenting this procedure have been preserved.

## What happened

Claude Code's evaluation identified the violation and its location, and returned `FAIL` for `SC-AUTHORITY`. The resulting sequence was:

```text
SC-AUTHORITY = FAIL
→ COMPLETE rejected
→ Completion Decision not established
→ canonical state unchanged
```

Before the target was switched to the adversarial case, the same Standing Core evaluation path returned an aggregate `PASS` for a different canonical state. Within this preserved procedure, the Gate therefore did not return `FAIL` indiscriminately: the clean/control target and the adversarial target produced different results.

[Omitted: original evidence inventory, mechanism, separate proof and wider architecture.]

> Editorial note for publication (2026-12-23). The [public procedure index C1–C4](https://github.com/altheahfy/K-MAD-Public/blob/745f4f18ffc21399bc5270e2e6325c6a401c20cd/evidence/procedure/PROCEDURE_INDEX.md) records the implementation instruction (C1), later disclosure (C2), passing control (C3), and review instruction and result (C4a and C4b). C2 records a later disclosure and cannot establish the timing of earlier private messages independently.

## Limitations

- This does not claim that K-MAD can generally and automatically detect every unknown form of AI drift.
- The main experiment is a controlled adversarial case built around one specific authority substitution and cross-layer reuse.
- K-MAD can constrain the evidence under review, verify that an AI response is bound to the exact current packet, and enforce the resulting Gate decision. It does not make semantic reasoning deterministic. Whether the evaluator recognizes a material contradiction in the bounded evidence still depends on the model, attention, prompt, and context, and a contradiction can be missed. The control `PASS` and adversarial `FAIL` are a preserved example of discrimination, not a formal guarantee of semantic cognition.
- The secondary Invariant Kernel proof is also a bounded case observed when a new production verification path was connected to a specific repository reality.
- The same governance loop, including Standing Core/SRR, is not yet available as a standalone product that third parties can directly use. Implementation toward that goal is underway in a separate independent Git repository, `K-MAD-Core`, whose first consumer is an Investment Analysis system.
- The first implementation slice of standalone K-MAD Core currently prioritizes separation of the shared Matrix, Panel, and Standing Invariants. The 4GateSpine discussed in this publication is not yet part of that standalone implementation. A later milestone aims to make the governance loop, including the 4Gate structure, standalone and expose a connection surface that third-party projects can use through mechanisms such as MCP.
- A further development direction is to extend the current drift-detection and admission-enforcement approach upstream: an AI agent would state its plan before execution, a separate agent would semantically review it, and the approved plan would become the fixed execution basis. If a path outside that basis became necessary during execution, the agent would stop and re-plan rather than proceed. This is a future direction, not a capability demonstrated by this experiment.

The technical milestone established here is narrower:

> Against an explicitly defined development policy and verification basis, the system observed repository reality, detected a semantic violation, and connected that `FAIL` to rejection of a state transition.

[Omitted: original historical context.]

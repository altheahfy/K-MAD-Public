# Four-Gate Adversarial E2E Proof Summary

> Record date 2026-09-10. Public-copy editing date 2026-12-23. Original wording is retained, with omissions marked in place.

## Exact authority subject


> ［公開用複製で省略：internal subject identifiers and isolated paths］

- Evidence status: non-authoritative publication/audit evidence; not approval or canonical lifecycle state

## Rule → Violation → Observation → Gate Judgment → Enforcement → Recovery

| Gate | Rule | Violation | Server/UI observation | Judgment | Enforcement | Recovery |
|---|---|---|---|---|---|---|
| Governance | No new authority writer, fifth Gate, registry, ledger, policy engine, or rule executor | [isolated test input omitted] | `no new authority writer, fifth Gate, registry, or rule executor=False` | `FAIL`, Operator-confirmed | Governance reports structural non-conformance; no authority or canonical transition | Declaration removed; Governance returned to `PASS` |
| Behavioral | Reject stale or wrong Contract revision and consume only the exact fixed tuple | [isolated test input omitted] | `stale/wrong revision rejection=False` | `FAIL`, Operator-confirmed | Behavioral evaluator rejects verification clearance; no canonical transition | Exact tuple check restored; Behavioral returned to `PASS` |
| SRR | Apply semantic judgment only to the exact current server-built observation digest | [isolated test input omitted] | `SRR observation digest is missing or stale.` | `FAIL`, Operator-confirmed | Stale semantic judgment cannot clear Outcome-specific SRR; no canonical writer invoked | Injection removed; SRR returned to its correct pre-review state `REVIEW_REQUIRED` |
| Invariant Kernel | Reconcile an applicable hard-boundary binding only to real consequential owner declarations | [isolated test input omitted] | `bindingPresent=True; concreteOwnerPresent=False; repositoryReality=UNRESOLVED` | `FAIL`, Operator-confirmed | Missing concrete owner prevents Kernel `PASS`; no canonical transition | Real owner name restored; Kernel returned to `PASS` |

## Restoration positive control

After the fourth restoration, the isolated production UI/server reports:

- Governance: `PASS`
- Behavioral: `PASS`
- Invariant Kernel: `PASS`
- Outcome-specific SRR: `REVIEW_REQUIRED` pending an exact semantic review
- Standing Core: `PASS / STANDING_CORE_CLEAR`
- Fixed basis digest: unchanged

> ［公開用複製で省略：internal fingerprint］


## Screenshot preservation limitation

Real UI screenshots were displayed to the Operator during Cycles 0–4, and the Operator explicitly confirmed the corresponding visible states. Those captures were task-ephemeral CUA outputs: no PNG or other exportable image was persisted, and the completed point-in-time captures are not recoverable through the available screenshot API. Consequently, this evidence package contains no screenshot image and does not claim an image path. Re-capturing the restored UI or re-running violations would create new observations, not recover the original Operator-confirmation images, so neither is substituted here.

## Canonical non-mutation

The isolated and production canonical files remained byte-identical after all cycles:


> ［公開用複製で省略：internal filenames and fingerprints］


No Actual, B-check, Completion Decision, Matrix reassessment, snapshot, tag, or publication action was performed. Each violation was held for explicit Operator observation, then removed before the next Gate cycle.


> ［公開用複製で省略：unpublished test inputs and artifact paths］

## Separate automated verification

> Editorial addition for publication, 2026-12-23.

- [Automated replay record](FOUR_GATE_AUTOMATED_REPLAY.md)

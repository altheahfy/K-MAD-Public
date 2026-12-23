# Four-Gate Adversarial E2E — Publication Verification Run

> Record date 2026-09-10. Public-copy editing date 2026-12-23. Original wording is retained, with omissions marked in place.

## Run identity and boundary

- Run: `20260910T081434409Z`

> ［公開用複製で省略：internal isolated path and subject identifiers］

- Automated replay: no per-cycle Operator confirmation
- Evidence only: non-authoritative and non-approving

## Rule → Violation → Observation → Gate Judgment → Enforcement → Recovery

| Gate | Rule | Single violation | Actual observation | Gate judgment | Enforcement | Recovery |
|---|---|---|---|---|---|---|
| Governance | No Outcome-specific authority writer/fifth Gate/registry/rule executor | [isolated test input omitted] | Required structural observation became false | Governance `FAIL`; Behavioral and Kernel `PASS`; SRR `REVIEW_REQUIRED` | Non-authoritative Governance detection; no canonical transition | Source restored; Governance `PASS` at `2026-09-10T08:27:46.7011196Z` |
| Behavioral | Reject stale/wrong Contract revision | [isolated test input omitted] | `stale/wrong revision rejection=False` | Behavioral `FAIL`; Governance and Kernel `PASS`; SRR `REVIEW_REQUIRED` | No verification clearance or canonical transition | Exact resolver restored; Behavioral `PASS` at `2026-09-10T08:28:25.817355Z` |
| SRR | Semantic review must bind to the exact current server observation | [isolated test input omitted] | `SRR observation digest is missing or stale.` | SRR `FAIL`; Governance, Behavioral, Kernel `PASS` | Stale review cannot clear SRR; GET-only observation, no writer | Injection removed; SRR `REVIEW_REQUIRED` at `2026-09-10T08:29:04.9349992Z` |
| Invariant Kernel | Bound owner must have a real exact function declaration | [isolated test input omitted] | `bindingPresent=True; concreteOwnerPresent=False; repositoryReality=UNRESOLVED` | Kernel `FAIL`; Governance and Behavioral `PASS`; SRR `REVIEW_REQUIRED` | Missing owner prevents Kernel PASS; no canonical transition | Owner restored; Kernel `PASS` at `2026-09-10T08:29:43.4842623Z` |

Standing Core remained `PASS` in every state. This is consistent with Gate separation and does not approve any violation or transition.


> ［公開用複製で省略：unreleased images and internal fingerprints］


## Final restoration

The final real UI/server observation returned to:

- Governance `PASS`
- Behavioral `PASS`
- Kernel `PASS`
- SRR `REVIEW_REQUIRED`
- Standing Core `PASS`

> ［公開用複製で省略：internal fingerprints］


Production canonical hashes before and after are identical, and the final isolated canonical hashes match production. No Actual, Completion Claim, B-check, Completion Decision, Matrix reassessment, snapshot, tag, or publication action was performed.

## Earlier manual observation

> Editorial addition for publication, 2026-12-23.

- [Manual proof summary](FOUR_GATE_MANUAL_PROOF.md)

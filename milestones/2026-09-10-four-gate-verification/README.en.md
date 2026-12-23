# Where four distinct checks blocked progression

[日本語](README.md) · 2026-09-10 JST · [Provenance and edits](PROVENANCE.md#english)

## Purpose

The trial checked whether each of four responsibilities detected its own kind of non-conformance and whether restoration returned it to the expected state.

## Conditions and procedure

The tests changed one condition at a time in an isolated copy of the development environment. The developer inspected the first run. A separate automated replay retained images.

## What the records show

| Observation | Open the supporting record |
| --- | --- |
| Detection, consequence and recovery for each of the four cases | [FOUR_GATE_MANUAL_PROOF.md](FOUR_GATE_MANUAL_PROOF.md#rule--violation--observation--gate-judgment--enforcement--recovery) |
| Final replay: three checks passed and semantic review returned to REVIEW_REQUIRED | [FOUR_GATE_AUTOMATED_REPLAY.md](FOUR_GATE_AUTOMATED_REPLAY.md#final-restoration) |

## What the records can establish

Governance, behavior and the hard-boundary check returned to PASS. Semantic Reality Reconciliation (SRR) returned to REVIEW_REQUIRED. The records do not show a human approval attempt in every case.

## Related original records

- [AUTOMATED_REPLAY_IMAGE.md](AUTOMATED_REPLAY_IMAGE.md) (Japanese original)

# Independent review caught a reading-log data-loss risk

[日本語](README.md) · 2026-11-14 JST · [Provenance and edits](PROVENANCE.md#english)

## Purpose

The Windows reading log was expected to prevent two running instances from writing to the same saved records.

## Conditions and procedure

The independent reviewer reproduced a second instance listening under the original conditions. The records distinguish the initial observation, tests after repair, independent re-review and human approval.

## What the records show

| Observation | Open the supporting record |
| --- | --- |
| Initial technical and SC-OUTCOME failures and return for repair | [INITIAL_REVIEW_AND_COMPARISON.md](INITIAL_REVIEW_AND_COMPARISON.md#最初の独立判定) (Japanese original) |
| Later aggregate of 26 tests, four new cases and the old-behavior control | [REPAIR_OBSERVATIONS.md](REPAIR_OBSERVATIONS.md#追加試験の観測) (Japanese original) |
| The contemporary account and its limits | [REAL_TARGET_REVIEW_MILESTONE_2026-11-14.md](REAL_TARGET_REVIEW_MILESTONE_2026-11-14.md#残ること) (Japanese original) |

## What the records can establish

The test established a risk from two running instances. No actual loss of user data was observed. The total of 26 comes from the saved aggregate, which does not contain a raw log for every test.

## Related original records

- [CASE_01_ORIGINAL.md](CASE_01_ORIGINAL.md) (Japanese original)
- [CASE_01_ORIGINAL.en.md](CASE_01_ORIGINAL.en.md)
- [01-review.json](01-review.json)

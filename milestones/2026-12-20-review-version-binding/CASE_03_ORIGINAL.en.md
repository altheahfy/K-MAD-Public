# Case 03 · Can an earlier approval preview authorize a revised goal?

> Copy of the published record. Selected scope and relative references are noted in provenance. [Provenance / 来歴](PROVENANCE.md)


日本語［元の参照先省略］ · All cases［元の参照先省略］

A reviewed goal is ready for approval. Before the operator confirms it, someone revises the goal. Which version would the pending action approve?

[Inspect the results](03-version.json)

## Why include an unrelated change?

A rejection after a goal edit could also occur in a system that rejects every pending approval after any project change. We compared three conditions to distinguish those behaviors.

## Test procedure

Each condition used a fresh temporary project. We saved a simulated independent review pass for the initial goal, checked eligibility and captured the preview used for confirmation.

We applied the event listed below, read eligibility for the current version and tried to confirm using the original preview. The unrelated message reported a meeting room change.

| Event | Eligible now? | Original preview |
| --- | --- | --- |
| No change | Yes | Accepted |
| Added a meeting room message | Yes | Accepted |
| Revised the goal | No | Rejected |

## Could the revised goal be approved later?

Only the goal revision made the current version ineligible and caused the original confirmation to fail. After a new simulated review pass on the revision, eligibility returned. We obtained a fresh preview, confirmed it and checked that the stored decision referred to the revised version.

## Reading the evidence

In the result file, current_clearance records eligibility immediately after the event. old_preview records the attempted confirmation. final_decision_matches_current_version describes the final decision after recovery where needed. That last value is true even in the run where the original preview was rejected.

Each condition ran once on 20 December 2026 using Windows and Python 3.13.15. The review verdicts and confirmation actions were synthetic inputs. The test covers version binding in these three conditions. It does not assess human behavior, AI judgment or every concurrent update.

K-MAD-Core · a869514c17e2 · 14:40:24–14:40:34 JST

## Public records

[03-version.json](03-version.json)

Evidence index［元の参照先省略］ · Provenance［元の参照先省略］ · SHA-256［元の参照先省略］

[Separate study · Early Standing Core test](https://github.com/altheahfy/K-MAD-Public/blob/main/publication/stage1.en.md)

© 2026 Yuji Kusunoki · K-MAD-Core

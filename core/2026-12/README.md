# K-MAD-Core development evidence

[日本語](README.ja.md) · [Evidence index](evidence/EVIDENCE_INDEX.md)

Can a review pass for one goal authorize a revised goal? Case 03 compares a goal revision with an unrelated change. Cases 01 and 02 follow the same reading log through review and reassessment.

## Full case studies and evidence

- [Case 01 · A Windows reading log could start twice and overwrite a saved entry](publication/case-01.en.md)
- [Case 02 · Why three goals remained open after the reading log was accepted](publication/case-02.en.md)
- [Case 03 · Can an earlier approval preview authorize a revised goal?](publication/case-03.en.md)

## Case 01 · An independent review caught a risk of overwriting saved entries

14–18 November 2026 · Reading log development record

On Windows, the reviewer reproduced a second server binding to the same port as the first. Both processes could write to the same file from separate in-memory copies. One save could overwrite the other.

| Date | Recorded event | Result |
| --- | --- | --- |
| 11/14 | Independent technical review | FAIL |
| 11/14 | Standing Core review | SC-OUTCOME failed, four other rules passed |
| After repair | Behavior tests | 26 reported passes |
| 11/16 | Implementation revision 3 | Passed reassessment and received operator approval |
| 11/18 | This increment | Operator confirmed completion |

The reviewer identified the risk through reproduction. K-MAD recorded the finding against the reviewed version. No loss of user data was established. The count of 26 comes from a prior verification record. Individual test logs are not included.

[Full case study](publication/case-01.en.md) · [01-review.json](evidence/01-review.json)

## Case 02 · Reassessment identified three goals still open

20 November 2026 · Matrix assessment of the same reading log

After the increment was completed on 18 November, the AI assessed the original ten goals. It saved a proposal at 12:45 JST on 20 November. The operator adopted it at 12:47. The goals remained unchanged.

| Assessment | Before · state 2 | After · state 3 |
| --- | --- | --- |
| Achieved | 0 | 7 |
| Gap | 10 | 3 |

Entry creation, listing and persistence across restarts were among the goals met. Three gaps remained. The app could not edit a note, persist an edit or restore an edited note after a restart.

Both snapshots follow completion of the increment. The seven achievements describe the reading log. They do not measure the readiness of K-MAD-Core.

[Full case study](publication/case-02.en.md) · [02-matrix.json](evidence/02-matrix.json)

## Case 03 · Which change invalidated the earlier approval preview?

20 December 2026 · Controlled test in isolated projects

Each run began with a simulated review pass and an approval preview. We then tried to confirm that same preview after changing one thing, or making no change at all.

| Event after review | Current version eligible | Original preview |
| --- | --- | --- |
| No change | Yes | Accepted |
| Unrelated message added | Yes | Accepted |
| Goal revised | No | Rejected |

Only the revised goal invalidated the earlier preview. After a fresh review pass and a new preview, the recorded decision referred to the revised goal.

One run per condition. The test simulated review decisions and operator actions. It checked version binding. It did not measure review quality or record a human approval.

K-MAD-Core · a869514c17e2 · Windows · Python 3.13.15 · 14:40:24–14:40:34 JST

[Full case study](publication/case-03.en.md) · [03-version.json](evidence/03-version.json)

[Separate study · Early Standing Core test](https://github.com/altheahfy/K-MAD-Public/blob/main/publication/stage1.en.md)

© 2026 Yuji Kusunoki · K-MAD-Core

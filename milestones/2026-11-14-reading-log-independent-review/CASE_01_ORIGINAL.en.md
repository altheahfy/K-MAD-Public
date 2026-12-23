# Case 01 · A Windows reading log could start twice and overwrite a saved entry

> Copy of the published record. Selected scope and relative references are noted in provenance. [Provenance / 来歴](PROVENANCE.md)


日本語［元の参照先省略］ · All cases［元の参照先省略］

Imagine adding a book in one window and saving another book in a second window. The first book could disappear. An independent review of a reading log on 14 November 2026 identified the conditions that made this possible.

[Inspect the results](01-review.json)

## Two processes, one file

Suppose two processes each load the same five books. The first adds A and saves six books. The second still has the original five, adds B, then saves its own six. That last write drops A. This example illustrates the risk. No loss of user data was established.

## What the reviewer checked

The author’s tests had missed the issue. The AI reviewer compared the plan and design with four implementation files and the test record. It then checked a startup assumption on Windows using a separate test port.

The app relied on the second server failing to bind to a port already held by the first. In the reported Python 3.13.15 test, the second bind succeeded under the default HTTPServer address reuse setting. With address reuse disabled, the second bind failed.

## From the first failure to completion

| Date in Japan | Record | Result |
| --- | --- | --- |
| 2026-11-14 | Initial technical review | FAIL |
| 2026-11-14 | Standing Core | SC-OUTCOME failed, four other rules passed |
| After repair | Behavior tests | 26 reported passes |
| 2026-11-16 | Implementation revision 3 | Passed reassessment and received operator approval |
| 2026-11-18 | This increment | Operator confirmed completion |

The AI reviewer spotted the risk and tested it. K-MAD tied the failure to the reviewed version and recorded that acceptance required a repair or updated evidence. The 14 November record ends at the return for repair. Later records establish approval and completion.

## Reading the evidence

In the result file, technical and standing_core describe the initial review. follow_up describes the repair and later decisions. The count of 26 comes from an earlier verification record. Individual logs are excluded. The initial record also reported that the system could not verify reviewer independence. The cause was unresolved at the time. These records do not show that every approval path was automatically blocked.

## Public records

[01-review.json](01-review.json)

Evidence index［元の参照先省略］ · Provenance［元の参照先省略］ · SHA-256［元の参照先省略］

[Separate study · Early Standing Core test](https://github.com/altheahfy/K-MAD-Public/blob/main/publication/stage1.en.md)

© 2026 Yuji Kusunoki · K-MAD-Core

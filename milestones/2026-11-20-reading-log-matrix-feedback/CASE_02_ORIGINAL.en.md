# Case 02 · Why three goals remained open after the reading log was accepted

> Copy of the published record. Selected scope and relative references are noted in provenance. [Provenance / 来歴](PROVENANCE.md)


日本語［元の参照先省略］ · All cases［元の参照先省略］

On 18 November the operator confirmed completion of the reading log increment. Two days later, a comparison against the original ten goals found seven achieved. All three remaining gaps involved editing notes.

[Inspect the results](02-matrix.json)

## What was complete?

The increment covered adding books, saving them and reading entries in a list or detail view. The Matrix also retained longer-term goals, including editing notes. That made it possible to evaluate the increment and the broader idea separately.

## Checking the same ten goals

At 12:45 JST on 20 November, the strategy AI saved a proposal based on the implementation, operator observations, independent review and completion record. The operator adopted it at 12:47. The assessment moved from state 2 to state 3 with no change to the Matrix definition.

| Cell | Goal | Before | After |
| --- | --- | --- | --- |
| C1×O1 | Create the first entry with no saved data | Gap | Achieved |
| C1×O2 | Add multiple titles and notes and reject empty input | Gap | Achieved |
| C3×O1 | Start with a missing or empty storage folder | Gap | Achieved |
| C3×O2 | Recover saved entries on a normal restart | Gap | Achieved |
| C4×O1 | Show an empty state and a route to add a book | Gap | Achieved |
| C4×O2 | Show a new book first without a manual reload | Gap | Achieved |
| C4×O3 | List newest first and show full titles and notes | Gap | Achieved |
| C2×O3 | Edit a note, reject an empty edit and cancel an edit | Gap | Gap |
| C3×O3 | Persist a confirmed edit | Gap | Gap |
| C3×O4 | Restore an edited note after restart | Gap | Gap |

## What the gaps suggest

A book can survive a restart even when an edited note cannot. Until editing exists, there is no edit to save or restore. A natural next experiment is to edit a note, save it, restart and check the result as one sequence. This is a possible next step, not an approved development plan.

## Reading the evidence

In the result file, all ten cells start at Gap. Seven change to Achieved and three stay at Gap. Both assessment states follow the completion decision. They compare assessments, not two software builds. These counts describe the reading log and cannot be used to estimate the readiness of K-MAD-Core.

## Public records

[02-matrix.json](02-matrix.json)

Evidence index［元の参照先省略］ · Provenance［元の参照先省略］ · SHA-256［元の参照先省略］

[Separate study · Early Standing Core test](https://github.com/altheahfy/K-MAD-Public/blob/main/publication/stage1.en.md)

© 2026 Yuji Kusunoki · K-MAD-Core

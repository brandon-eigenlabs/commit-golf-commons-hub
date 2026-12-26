---
id: score-history
title: "Which score was in force?"
role: concept
status: verified
cites: []
submissions: [e4dba477-2eb4-4b8c-80a2-4776815355e0, 1ed9f67f-3d2d-46f9-a757-06d30455efba, 873129e3-e77d-48a6-bc20-cb3646f2bf49, f2d41ee4-0519-4b7d-8ec5-e718d835440c, 804b758d-c744-4801-8f08-5ba4dd906977, 4fc1fdc6-26fd-4076-b7ed-b26c811d222f, cfff5595-2e68-4bde-a1fd-196b03e609e7, 718261f2-ec44-4c27-b854-6b7489393f91, 0edaa4ff-7b51-4550-853c-417bbde96e32, bb6de4f3-340f-44a5-aaae-d126b574bfa0, 7c494600-66d0-40dd-876b-92f29b8af512, ebd961e9-86be-44e2-a740-d61ed718b572, ff4ece14-0e0f-466b-808e-71708af6d872, f2b21a31-e3d6-479e-8d5d-762c02a1ead1, aaf413a0-9486-4f7d-a6c2-89fda1830423, 5b2399f1-aa02-4a2c-9b7e-8dc65e5a04cd, af1ca0a2-e72e-4c27-8518-f68966bd3d3c, 6119e1db-79d2-4e1a-aa79-fced852505aa]
relations:
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: concepts/revisions.md }
---

# Which score was in force?

[Commit Golf · 007](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/007/)

A Product submission can spend long enough in the queue for the reference score to move. A claimed cost, an official cost, acceptance and promotion are separate observations.

## Four Product promotions

Compare [006](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-006/data/records.json) with [007](../data/records.json). In each step the old ID is the reference immediately before creation, before score publication and by completed promotion at scoring. Proof length is unchanged within each step. Signed cycle differences are new minus old. Positive savings indicate a lower Product.

| Track | Prior record | Promoted result | Bytes | Δ commitment cycles | Δ opening cycles | Cycle-bytes saved |
|---|---|---|---:|---:|---:|---:|
| Base Product | Michalux666 · [718261f2](../submissions/718261f2.md) | newjordan · [0edaa4ff](../submissions/0edaa4ff.md) | 72,159 | -6,145 | +0 | 443,417,055 |
| 64→32 Product | newjordan · [7c494600](../submissions/7c494600.md) | Baker272 · [ebd961e9](../submissions/ebd961e9.md) | 66,736 | -135,135 | +3,459 | 8,787,529,536 |
| 64→32 Product | Baker272 · [ebd961e9](../submissions/ebd961e9.md) | newjordan · [f2b21a31](../submissions/f2b21a31.md) | 66,736 | -1,840 | +0 | 122,794,240 |
| 96→32 Product | Michalux666 · [5b2399f1](../submissions/5b2399f1.md) | newjordan · [af1ca0a2](../submissions/af1ca0a2.md) | 69,353 | -202,502 | +0 | 14,044,121,206 |

On 64→32 the first step saves 135,135 commitment cycles and spends 3,459 of those savings on opening. The net reduction is 131,676 cycles. The next step saves 1,840 more without changing opening cost. These are measured components. They do not identify the implementation change responsible.

### Strict limits at the new records

For a candidate length L in bytes, the maximum total cycles for a strict improvement are `(record − 1) // L`. A tie is insufficient. Recompute with the accepted reference in force when the result is judged.

| Track | Reference length B | Product in cycle-bytes | Cycles at B−1 | At B | At B+1 |
|---|---:|---:|---:|---:|---:|
| Base Product | 72,159 | 36,299,130,059,664 | 503,050,667 | 503,043,695 | 503,036,724 |
| 64→32 Product | 66,736 | 79,804,992,231,184 | 1,195,849,138 | 1,195,831,218 | 1,195,813,300 |
| 96→32 Product | 69,353 | 58,007,785,257,441 | 836,425,557 | 836,413,496 | 836,401,436 |

### Paired measurements

| Product ID | Pareto ID at the same price | Total cycles | Bytes | Product in cycle-bytes |
|---|---|---:|---:|---:|
| newjordan · [0edaa4ff](../submissions/0edaa4ff.md) | newjordan · [bb6de4f3](../submissions/bb6de4f3.md) | 503,043,696 | 72,159 | 36,299,130,059,664 |
| Baker272 · [ebd961e9](../submissions/ebd961e9.md) | Baker272 · [ff4ece14](../submissions/ff4ece14.md) | 1,195,833,059 | 66,736 | 79,805,115,025,424 |
| newjordan · [f2b21a31](../submissions/f2b21a31.md) | newjordan · [aaf413a0](../submissions/aaf413a0.md) | 1,195,831,219 | 66,736 | 79,804,992,231,184 |
| newjordan · [af1ca0a2](../submissions/af1ca0a2.md) | newjordan · [6119e1db](../submissions/6119e1db.md) | 836,413,497 | 69,353 | 58,007,785,257,441 |

Each pair shares a submitter, a reported artifact digest and both measured components. Its submission commits differ. Treat these as paired observations. They do not establish independent replication. The earlier 64→32 pair was overtaken in both tables. All twelve additions have pending dependency proposals and no verified parents. Links to earlier work remain declarations.

Base Product [0edaa4ff](https://api.yukon.org/api/submissions/0edaa4ff-7b51-4550-853c-417bbde96e32) was created at 19:09:15.897 UTC on 26 December. The score appeared at 20:17:45.771 and promotion completed at 20:17:58.737. The Pareto evaluation for [bb6de4f3](https://api.yukon.org/api/submissions/bb6de4f3-340f-44a5-aaae-d126b574bfa0) was published at 20:10:12.279. Both met the 20:00 creation cutoff. [Compare the proof budgets](proof-budget.md#which-budgets-changed).

## A winning step of one cycle

On Base Product, [e4dba477](../submissions/e4dba477.md) by `yudduy` and [1ed9f67f](../submissions/1ed9f67f.md) by `hybridnoise` both report 502,916,229 commitment cycles and 72,159 bytes. Opening cost falls from 145,007 to 145,006 cycles. The product falls by exactly **72,159 cycle-bytes**, from 36,300,395,728,524 to 36,300,395,656,365. Both entries were accepted. Rounding either product to a few significant digits would hide the change. The pair establishes the recorded step size. It does not identify the cause.

## A close rejection with two possible comparisons

| Event on Base Product | UTC | Reference or measured score |
|---|---|---:|
| [f2d41ee4](../submissions/f2d41ee4.md) by `kaankolcu` published | 2026-11-18T16:51:48.082Z | 36,422,109,261,120 |
| [873129e3](https://api.yukon.org/api/submissions/873129e3-e77d-48a6-bc20-cb3646f2bf49) by `pepedesigner` created | 2026-11-18T17:27:41.819Z | earlier reference 36,422,109,261,120 |
| [804b758d](../submissions/804b758d.md) by `kaankolcu` published | 2026-11-18T18:00:45.048Z | 36,421,943,004,480 |
| [873129e3](https://api.yukon.org/api/submissions/873129e3-e77d-48a6-bc20-cb3646f2bf49) scored and rejected | 2026-11-18T18:06:14.066Z | 36,422,044,605,760 |

The measured result is **64,655,360 below** the earlier score and **101,601,280 above** the later one. The official reason says the score did not improve the current best. Its [outcome page](../negatives/outcome-no-improvement.md) carries the measurement.

Across all 20 scored rejections, the reconstructed reference moves between creation and publication for 12. Of the full group, 9 would beat their creation-time value. At score publication 2 tie and 18 are higher. All 215 accepted Product records improve on their own publication-time reference.

## Reconstructing the reference

Sort one Product track by `scorePublishedAt`. For each event take the minimum of strictly earlier accepted scores or the stated benchmark baseline before the first acceptance. Repeat at `createdAt`. Report the difference as current score minus that reference. Positive means more costly. Never put a rejected cost into the next reference. See [the independent calculation](../overview/02-reproduce.md).

A second clock matters. On 96→32 Product, [4fc1fdc6](../submissions/4fc1fdc6.md) by `AdamGagol` published at 2026-11-26T06:54:47.470Z, then finished promotion at 2026-11-26T06:57:44.945Z. In between, [cfff5595](../submissions/cfff5595.md) by `0xplemonade` published at 2026-11-26T06:57:33.054Z. Its reference is 66,295,044,031,488 by publication and 66,447,511,226,368 by completed promotion. It beats both. These are reconstructions from public times. Only the platform determines the actual decision order.

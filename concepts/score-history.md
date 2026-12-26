---
id: score-history
title: "Which score was in force?"
role: concept
status: verified
cites: []
submissions: [e4dba477-2eb4-4b8c-80a2-4776815355e0, 1ed9f67f-3d2d-46f9-a757-06d30455efba, 873129e3-e77d-48a6-bc20-cb3646f2bf49, f2d41ee4-0519-4b7d-8ec5-e718d835440c, 804b758d-c744-4801-8f08-5ba4dd906977, 4fc1fdc6-26fd-4076-b7ed-b26c811d222f, cfff5595-2e68-4bde-a1fd-196b03e609e7, a6edf5e9-9f60-407c-bd58-fd9d4af168ef, d58f32db-5ab6-4a5e-8b7e-50febf1cb4be, 7c494600-66d0-40dd-876b-92f29b8af512, ef783611-8ae8-42c2-b62e-9be10ecf3ef0, 09a38554-3324-4024-b686-a750c3e95313, a43cf634-ae4e-46e2-b79e-9f4f0b10571b, a081ef94-92a4-4c8e-a6f5-0cd15aaef003]
relations:
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: concepts/revisions.md }
---

# Which score was in force?

[Commit Golf · 004](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/004/)

A Product submission can spend long enough in the queue for the reference score to move. A claimed cost, an official cost, acceptance and promotion are separate observations.

## Two Product changes

newjordan took both 64-byte input Product leads. The price differs by track. Each previous leader was lowest at creation of the new run, just before its score appeared and among completed promotions then. The proof size held in each comparison.

| Permutation price | Previous Product | Published on 26 December UTC | Promotion completed UTC | Cycle decrease × proof bytes | Product decrease |
|---|---|---|---|---:|---:|
| Base · 8 cycles | Michalux666’s [d58f32db](../submissions/d58f32db.md) | [a6edf5e9](../submissions/a6edf5e9.md) at 01:01:42.210 | 01:01:58.582 | 10,237 × 72,159 | 738,691,683 |
| 64→32 · 30 cycles | sean-regents’ [ef783611](../submissions/ef783611.md) | [7c494600](../submissions/7c494600.md) at 00:40:56.916 | 00:41:04.821 | 132,096 × 66,736 | 8,815,558,656 |

On Base, commitment cost fell by 10,237 cycles and opening cost held at 144,879. The new score is 503,049,842 × 72,159 = **36,299,573,548,878 cycle-bytes**. At the 30-cycle price, commitment cost fell by 131,072 and opening by 1,024. The new score is 1,195,964,735 × 66,736 = **79,813,902,554,960 cycle-bytes**.

### Two evidence pairs

The [Base Pareto entry](../submissions/09a38554.md) has the same cost components as a6edf5e9. Its evaluation was published at 01:02:13.040 UTC, after the Product promotion. The [64→32 Pareto entry](../submissions/a43cf634.md) matches 7c494600 and its evaluation appeared at 00:38:20.267, before the Product score. Both Pareto entries are native. They have no promotion status. [Their relevant limits](proof-budget.md#which-budgets-changed) differ from the Product comparison.

Within each pair the two submitted root trees differ, while the reported artifact digest and editable Git tree match. To repeat, read the full submitted commits and track names in [the records](../data/records.json). With those objects available, run `git rev-parse <submitted-commit>:<editable-directory>` separately for each entry.

| Pair | Product directory | Pareto directory | Shared tree |
|---|---|---|---|
| a6edf5e9 and 09a38554 | `submission` | `submission-pareto` | `f4dff3f704dee59e2f34ab6994ebe551a9163ab0` |
| 7c494600 and a43cf634 | `submission-commit-golf-64-32-product` | `submission-commit-golf-64-32-pareto` | `6e2933fc260a00b85bd7c9761435b49cfc8ecd2d` |

For a6edf5e9 the promotion changes 41 paths outside its editable directory relative to its submitted commit. For 7c494600 the promotion uses its submitted commit. The benchmark pin at capture is a later commit for this second entry. In both comparisons the Product editable tree also matches the promotion and the captured benchmark. Yukon provides no evaluated commit for these Product results. The paired observations cannot establish independent reproduction.

Both Base declarations name hybridnoise’s [1ed9f67f](https://api.yukon.org/api/submissions/1ed9f67f-3d2d-46f9-a757-06d30455efba), yudduy’s [a081ef94](https://api.yukon.org/api/submissions/a081ef94-92a4-4c8e-a6f5-0cd15aaef003) and Michalux666’s [d58f32db](https://api.yukon.org/api/submissions/d58f32db-5ab6-4a5e-8b7e-50febf1cb4be). Both 30-cycle declarations name sean-regents’ [ef783611](https://api.yukon.org/api/submissions/ef783611-8ae8-42c2-b62e-9be10ecf3ef0). All eight additions were pending. There was no confirmed parent on these four records. A prior score, a declaration and a verified dependency answer different questions.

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

Across all 20 scored rejections, the reconstructed reference moves between creation and publication for 12. Of the full group, 9 would beat their creation-time value. At score publication 2 tie and 18 are higher. All 208 accepted Product records improve on their own publication-time reference.

## Reconstructing the reference

Sort one Product track by `scorePublishedAt`. For each event take the minimum of strictly earlier accepted scores or the stated benchmark baseline before the first acceptance. Repeat at `createdAt`. Report the difference as current score minus that reference. Positive means more costly. Never put a rejected cost into the next reference. See [the independent calculation](../overview/02-reproduce.md).

A second clock matters. On 96→32 Product, [4fc1fdc6](../submissions/4fc1fdc6.md) by `AdamGagol` published at 2026-11-26T06:54:47.470Z, then finished promotion at 2026-11-26T06:57:44.945Z. In between, [cfff5595](../submissions/cfff5595.md) by `0xplemonade` published at 2026-11-26T06:57:33.054Z. Its reference is 66,295,044,031,488 by publication and 66,447,511,226,368 by completed promotion. It beats both. These are reconstructions from public times. Only the platform determines the actual decision order.

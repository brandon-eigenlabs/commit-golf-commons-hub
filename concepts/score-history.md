---
id: score-history
title: "Which score was in force?"
role: concept
status: verified
cites: []
submissions: [e4dba477-2eb4-4b8c-80a2-4776815355e0, 1ed9f67f-3d2d-46f9-a757-06d30455efba, 873129e3-e77d-48a6-bc20-cb3646f2bf49, f2d41ee4-0519-4b7d-8ec5-e718d835440c, 804b758d-c744-4801-8f08-5ba4dd906977, 4fc1fdc6-26fd-4076-b7ed-b26c811d222f, cfff5595-2e68-4bde-a1fd-196b03e609e7, d58f32db-5ab6-4a5e-8b7e-50febf1cb4be, a6ec3deb-6f07-4fd9-844c-eefc3b25ec76, 14bf401c-28b3-46c0-8c12-fa8a69792b44, 69a50050-b56c-4164-8e53-fc42b20df7a4, a081ef94-92a4-4c8e-a6f5-0cd15aaef003]
relations:
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: concepts/revisions.md }
---

# Which score was in force?

[Commit Golf · 003](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/003/)

A Product submission can spend long enough in the queue for the reference score to move. A claimed cost, an official cost, acceptance and promotion are separate observations.

## The Base Product change in 003

On Base Product, 64 input bytes and 8 cycles per permutation, Michalux666’s [d58f32db](../submissions/d58f32db.md) displaced hybridnoise’s [1ed9f67f](../submissions/1ed9f67f.md).

| Result | Commitment | Opening | Total cycles | Proof bytes | Cycle-bytes |
|---|---:|---:|---:|---:|---:|
| 1ed9f67f | 502,916,229 | 145,006 | 503,061,235 | 72,159 | 36,300,395,656,365 |
| d58f32db | 502,915,200 | 144,879 | 503,060,079 | 72,159 | 36,300,312,240,561 |

Both proofs have the same size. The drop of **1,156 cycles** comprises 1,029 commitment cycles and 127 opening cycles. Multiply by 72,159 to get **83,415,804 cycle-bytes**. This accounts for the recorded difference without identifying its cause.

**When the score became public.** On 25 December 2026, d58f32db was created at 19:07:10.737 UTC, before the 21:00 creation cutoff. Yukon published its score at 20:06:11.274 and finished promotion at 20:06:18.044. At creation and immediately before publication, the lowest published score belonged to 1ed9f67f. Restricting the second comparison to completed promotions gives the same answer.

**Which earlier result should get credit?** The prior score to beat was hybridnoise’s 1ed9f67f. Michalux666’s [declaration](https://api.yukon.org/api/submissions/d58f32db-5ab6-4a5e-8b7e-50febf1cb4be/attribution) instead names Baker272’s [a6ec3deb](../submissions/a6ec3deb.md), which used three more cycles than 1ed9f67f at the same size. The proposed dependency is pending. The public graph showed no accepted edge for d58f32db.

**Which source changed?** The three Product benchmarks point to the same revision at each observation. From [002](https://github.com/Layr-Labs/commit.golf/blob/9774f738602088ad270373804ad653d60f928249/benchmark.json) to [the Base promotion](https://github.com/Layr-Labs/commit.golf/blob/f71ab1ae0493f03e37b0d2658847ef979d86c573/benchmark.json), 38 paths changed in `submission/`. The next 22 were in `submission-commit-golf-96-32-product/` by the [003 capture](https://github.com/Layr-Labs/commit.golf/blob/56ff7838c42d036149063b3b70753fd895bb5fe2/benchmark.json). Across the [60 changed paths](https://github.com/Layr-Labs/commit.golf/compare/9774f738602088ad270373804ad653d60f928249..56ff7838c42d036149063b3b70753fd895bb5fe2), the Git objects for `benchmark.json`, `RULES.md` and `README.md` stayed identical. The submission, metric and promotion revisions coincide for d58f32db at the intermediate revision and for 14bf401c at the later one. Neither Product record gives an evaluated commit or evaluation source. The Pareto benchmarks retained their own revisions.

## The 96-byte Product change

At 30 cycles per permutation, newjordan’s [14bf401c](../submissions/14bf401c.md) used **836,879,097 + 97,349 = 836,976,446 cycles**. At 69,353 proof bytes the score was **58,046,827,459,438 cycle-bytes**. At the same size, yudduy’s [a081ef94](../submissions/a081ef94.md) used 837,325,971 cycles. The difference was 349,525 cycles, or 24,240,607,325 cycle-bytes. That earlier result was the reference at creation, immediately before score publication and among completed promotions at that time.

On 25 December, 14bf401c was created at 20:57:41.334 UTC. The [Pareto entry](../submissions/69a50050.md) followed at 20:57:52.723. Both precede the **21:00 creation cutoff**. Yukon published the Product score at 21:30:15.877, completed its promotion at 21:30:21.984 and published the Pareto evaluation at 21:31:05.413. The capture came later. A reader at 21:00 would still have seen the earlier result.

Both entries report the same artifact digest and measured costs. The [Product declaration](https://api.yukon.org/api/submissions/14bf401c-28b3-46c0-8c12-fa8a69792b44/attribution) and the [Pareto declaration](https://api.yukon.org/api/submissions/69a50050-b56c-4164-8e53-fc42b20df7a4/attribution) each name a081ef94. The latter crosses tracks. Both proposals are pending with no accepted edge. Treat these as two scoring contexts for one reported digest. The evidence cannot establish independent replication. [Check the affected byte limits](../concepts/proof-budget.md#the-96-byte-pareto-change).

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

Across all 20 scored rejections, the reconstructed reference moves between creation and publication for 12. Of the full group, 9 would beat their creation-time value. At score publication 2 tie and 18 are higher. All 206 accepted Product records improve on their own publication-time reference.

## Reconstructing the reference

Sort one Product track by `scorePublishedAt`. For each event take the minimum of strictly earlier accepted scores or the stated benchmark baseline before the first acceptance. Repeat at `createdAt`. Report the difference as current score minus that reference. Positive means more costly. Never put a rejected cost into the next reference. See [the independent calculation](../overview/02-reproduce.md).

A second clock matters. On 96→32 Product, [4fc1fdc6](../submissions/4fc1fdc6.md) by `AdamGagol` published at 2026-11-26T06:54:47.470Z, then finished promotion at 2026-11-26T06:57:44.945Z. In between, [cfff5595](../submissions/cfff5595.md) by `0xplemonade` published at 2026-11-26T06:57:33.054Z. Its reference is 66,295,044,031,488 by publication and 66,447,511,226,368 by completed promotion. It beats both. These are reconstructions from public times. Only the platform determines the actual decision order.

---
id: score-history
title: "Which score was in force?"
role: concept
status: verified
cites: []
submissions: [e4dba477-2eb4-4b8c-80a2-4776815355e0, 1ed9f67f-3d2d-46f9-a757-06d30455efba, 873129e3-e77d-48a6-bc20-cb3646f2bf49, f2d41ee4-0519-4b7d-8ec5-e718d835440c, 804b758d-c744-4801-8f08-5ba4dd906977, 4fc1fdc6-26fd-4076-b7ed-b26c811d222f, cfff5595-2e68-4bde-a1fd-196b03e609e7, 98b47203-ee48-4b1c-a511-ca40fd3856c9, 5011b019-811a-4b41-bebd-a08bbb4bc4b1, 30438be6-3502-4e40-a609-05956a4e624c, cf25be73-1b3f-4ef1-94ca-3fc4dab63cec, 4188f8e6-de24-400c-a078-50ddd9dc9ab5, 078a85bc-c34d-4fa7-962a-53ef33c4242e, 6af8ee0a-087d-48fd-8995-f328dfd026fe, d01a26a7-2a51-4737-85cb-fbb8f81bd8df]
relations:
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: concepts/revisions.md }
---

# Which score was in force?

[Commit Golf · 014](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/014/)

A Product submission can spend long enough in the queue for the reference score to move. A claimed cost, an official cost, acceptance and promotion are separate observations.

## Three records at unchanged sizes

Only 96→32 moved. Compare newjordan · [cf25be73](../submissions/cf25be73.md) with GumbiiDigital · [30438be6](../submissions/30438be6.md) at 69,353 bytes. Commitment went from 835,999,769 to 835,988,645 cycles. Opening stayed at 91,284. The 11,124-cycle difference saves exactly **771,482,772 cycle-bytes**. Both the Base and 64→32 Product records held. [See 013 at the same sizes](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-013/concepts/score-history.md#strict-limits-at-the-new-records).

### Strict limits at the new records

To beat a Product score `S` with a positive whole byte count `b`, the largest permitted total is `(S − 1) // b` cycles. One more cycle ties or loses. The last three columns use **b − 1, b and b + 1 bytes**, respectively. Recheck the live record before using the cap.

| Price | Current record | b in bytes | Score in cycle-bytes | One byte less | Same bytes | One byte more |
|---|---|---:|---:|---:|---:|---:|
| Base | newjordan · [98b47203](../submissions/98b47203.md) | 72,159 | 36,297,367,215,294 | 503,026,237 | 503,019,265 | 503,012,295 |
| 64→32 | newjordan · [5011b019](../submissions/5011b019.md) | 66,736 | 79,798,183,090,368 | 1,195,747,105 | 1,195,729,187 | 1,195,711,270 |
| 96→32 | GumbiiDigital · [30438be6](../submissions/30438be6.md) | 69,353 | 57,984,651,315,937 | 836,091,984 | 836,079,928 | 836,067,873 |

At 69,353 bytes the 96→32 total is **836,079,929 cycles**. With the same number of bytes, a one-cycle reduction suffices. One fewer byte leaves room for 12,055 extra cycles. One extra byte requires saving 12,056 cycles. Subtracting the measured 11,124 again gives 836,068,805 cycles, **932 over** the strict ceiling at 69,354 bytes. This is arithmetic on the recorded costs. It says nothing about how costs would respond to an edit.

### One new promotion

The prior score led at filing, at publication of the new score and among promotions completed before that score. Times below are UTC on 29 December. The score appeared at 05:58:08.807 and promotion finished at 05:58:11.294. The [submitted commit](https://github.com/Layr-Labs/commit.golf/commit/5ce418c914d5de13481ee0c6c03685936984bbe8) is also the recorded promotion and measured revision. The [previous Product source](https://github.com/Layr-Labs/commit.golf/commit/24857ee76735266c40c1d66402e54167b6c628c1) changed only under `submission-commit-golf-96-32-product/`. The three pricing and rules files held.

| Price | Promoted | Prior | Commit | Opening | Total cycles | Saved |
|---|---|---|---:|---:|---:|---:|
| 96→32 | GumbiiDigital · [30438be6](../submissions/30438be6.md) | newjordan · [cf25be73](../submissions/cf25be73.md) | 835,988,645 | 91,284 | 836,079,929 | 11,124 |

### Match the scoring rule first

At the Product record size, which Pareto result has the fewest cycles among all accepted proofs that fit? Each row uses the same price on both tracks. The gap is the Pareto total minus the Product total.

| Price | Bytes | Product | Cycles | Pareto | Cycles | Gap |
|---|---:|---|---:|---|---:|---:|
| Base | 72,159 | newjordan · [98b47203](../submissions/98b47203.md) | 503,019,266 | newjordan · [4188f8e6](../submissions/4188f8e6.md) | 503,019,266 | 0 |
| 64→32 | 66,736 | newjordan · [5011b019](../submissions/5011b019.md) | 1,195,729,188 | newjordan · [078a85bc](../submissions/078a85bc.md) | 1,195,729,188 | 0 |
| 96→32 | 69,353 | GumbiiDigital · [30438be6](../submissions/30438be6.md) | 836,079,929 | GumbiiDigital · [6af8ee0a](../submissions/6af8ee0a.md) | 836,079,929 | 0 |

**One set of editable files, two declarations.** Each pair above matches on total, size, commitment, opening, artifact digest and the editable Git tree at the two metric commits. [The new Product tree](https://github.com/Layr-Labs/commit.golf/tree/5ce418c914d5de13481ee0c6c03685936984bbe8/submission-commit-golf-96-32-product) and [its Pareto counterpart](https://github.com/Layr-Labs/commit.golf/tree/7c63ad903e2124f37e5db87e6e95921e38b67993/submission-commit-golf-96-32-pareto) share tree ID `b296638805e720158d5ec5e3ef40c604606fdaea`. Compare those directories, since the two repository commits differ. Count this as one implementation at two scoring rules. No independent reproduction is demonstrated.

The [Product declaration](https://api.yukon.org/api/submissions/30438be6-3502-4e40-a609-05956a4e624c/attribution) lists 12 IDs including newjordan · [cf25be73](../submissions/cf25be73.md). The [Pareto declaration](https://api.yukon.org/api/submissions/6af8ee0a-087d-48fd-8995-f328dfd026fe/attribution) lists all 12 plus five including newjordan · [d01a26a7](../submissions/d01a26a7.md). These are **29 pending additions** across the two filings and **17 distinct IDs**. Neither has a verified parent. Read each declaration separately when checking attribution.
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

Across all 20 scored rejections, the reconstructed reference moves between creation and publication for 12. Of the full group, 9 would beat their creation-time value. At score publication 2 tie and 18 are higher. All 253 accepted Product records improve on their own publication-time reference.

## Reconstructing the reference

Sort one Product track by `scorePublishedAt`. For each event take the minimum of strictly earlier accepted scores or the stated benchmark baseline before the first acceptance. Repeat at `createdAt`. Report the difference as current score minus that reference. Positive means more costly. Never put a rejected cost into the next reference. See [the independent calculation](../overview/02-reproduce.md).

A second clock matters. On 96→32 Product, [4fc1fdc6](../submissions/4fc1fdc6.md) by `AdamGagol` published at 2026-11-26T06:54:47.470Z, then finished promotion at 2026-11-26T06:57:44.945Z. In between, [cfff5595](../submissions/cfff5595.md) by `0xplemonade` published at 2026-11-26T06:57:33.054Z. Its reference is 66,295,044,031,488 by publication and 66,447,511,226,368 by completed promotion. It beats both. These are reconstructions from public times. Only the platform determines the actual decision order.

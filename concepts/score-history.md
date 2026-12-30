---
id: score-history
title: "Which score was in force?"
role: concept
status: verified
cites: []
submissions: [e4dba477-2eb4-4b8c-80a2-4776815355e0, 1ed9f67f-3d2d-46f9-a757-06d30455efba, 873129e3-e77d-48a6-bc20-cb3646f2bf49, f2d41ee4-0519-4b7d-8ec5-e718d835440c, 804b758d-c744-4801-8f08-5ba4dd906977, 4fc1fdc6-26fd-4076-b7ed-b26c811d222f, cfff5595-2e68-4bde-a1fd-196b03e609e7, 28db920a-79f6-43ed-a8a9-f8b15fb14cc9, ac703078-b48c-4c74-b8b3-34afe0a2bd84, 685d0335-7974-44af-959d-64dfdb0853e3, 9e727556-eded-4095-bd96-7f1675dcb501, 4cabec7f-d70c-4164-b2fe-7ff7cf780abe, d3ae78e2-bc07-4e53-b36d-c89bdc3cab46, 58610826-1c5f-4c1d-8016-66026eb9a008, 65851e95-ff3c-44cf-b5ce-18a82d84b47a, 66f1706d-cd22-4378-9c9c-cef5a1fcc8c9, 259b16e9-8af8-4ad0-8479-33fe666da3ec]
relations:
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: concepts/revisions.md }
---

# Which score was in force?

[Commit Golf · 019](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/019/)

A Product submission can spend long enough in the queue for the reference score to move. A claimed cost, an official cost, acceptance and promotion are separate observations.

## Three records at unchanged sizes

The [018 records](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-018/concepts/score-history.md) all fell on December 30, 2026. Each new Product result reduced opening cycles and left the commitment cycles and proof size unchanged relative to its predecessor. Compare within each price. Base charges 8 cycles per permutation. The two named variants charge 30.

### Four promotions

| Price | Promoted | Prior | Commitment | Opening | Total cycles | Saved |
|---|---|---|---:|---:|---:|---:|
| Base | staccDOTsol · [ac703078](../submissions/ac703078.md) | GumbiiDigital · [28db920a](../submissions/28db920a.md) | 502,897,632 | 109,816 | 503,007,448 | 3 |
| 64→32 | staccDOTsol · [9e727556](../submissions/9e727556.md) | GumbiiDigital · [685d0335](../submissions/685d0335.md) | 1,195,640,008 | 87,432 | 1,195,727,440 | 384 |
| 64→32 | rajdeep-singha · [4cabec7f](../submissions/4cabec7f.md) | staccDOTsol · [9e727556](../submissions/9e727556.md) | 1,195,640,008 | 87,304 | 1,195,727,312 | 128 |
| 96→32 | staccDOTsol · [58610826](../submissions/58610826.md) | GumbiiDigital · [d3ae78e2](../submissions/d3ae78e2.md) | 835,982,805 | 90,390 | 836,073,195 | 1 |

The two 64→32 steps add to **512 cycles**. The second saved 128 against staccDOTsol · [9e727556](../submissions/9e727556.md), which had already saved 384 against GumbiiDigital · [685d0335](../submissions/685d0335.md). On 96→32 the drop from 90,391 to 90,390 opening cycles cut the product by exactly **69,353 cycle-bytes**. The Base saving of three cycles cut its product by **216,477 cycle-bytes**.

All four filings had the same previous accepted and previous promoted result on their own track at filing and score publication. Compare each case’s timestamps. The three Product benchmarks share the [latest source revision](https://github.com/Layr-Labs/commit.golf/tree/3b06a34de0db813d972ce74d7d899af340555bbd) at capture. It belongs to the second 64→32 promotion. For Base and 96→32, the measured and promoted commits differ, while each submitted directory matches its own promotion byte for byte. Use the metric revision on the individual case when checking the result.

### Strict limits at the new records

For a current Product score S and positive whole byte count b, the largest whole cycle total that wins is the integer quotient of (S − 1) divided by b. Each of the last three columns gives this ceiling at the indicated size. At the same size, matching the current cycles ties the score.

| Price | Record in 019 | b in bytes | Score in cycle-bytes | One byte less | Same bytes | One byte more |
|---|---|---:|---:|---:|---:|---:|
| Base | staccDOTsol · [ac703078](../submissions/ac703078.md) | 72,159 | 36,296,514,440,232 | 503,014,418 | 503,007,447 | 503,000,477 |
| 64→32 | rajdeep-singha · [4cabec7f](../submissions/4cabec7f.md) | 66,736 | 79,798,057,893,632 | 1,195,745,229 | 1,195,727,311 | 1,195,709,394 |
| 96→32 | staccDOTsol · [58610826](../submissions/58610826.md) | 69,353 | 57,984,184,292,835 | 836,085,250 | 836,073,194 | 836,061,139 |

On 96→32 the winner took 836,073,195 cycles. A proof of 69,354 bytes would have to save at least **12,056** of them. At 69,352 bytes it could take up to **12,055 more**. Check the integer product before rounding a proposed allowance.

### Match the scoring rule first

For the same price and byte limit, the gap below subtracts the Product record’s cycles from the fewest cycles among accepted Pareto proofs that fit. The two tracks have separate submissions and standings.

| Price | Bytes | Product | Cycles | Pareto | Cycles | Gap |
|---|---:|---|---:|---|---:|---:|
| Base | 72,159 | staccDOTsol · [ac703078](../submissions/ac703078.md) | 503,007,448 | GumbiiDigital · [65851e95](../submissions/65851e95.md) | 503,007,451 | 3 |
| 64→32 | 66,736 | rajdeep-singha · [4cabec7f](../submissions/4cabec7f.md) | 1,195,727,312 | rajdeep-singha · [66f1706d](../submissions/66f1706d.md) | 1,195,727,312 | 0 |
| 96→32 | 69,353 | staccDOTsol · [58610826](../submissions/58610826.md) | 836,073,195 | GumbiiDigital · [259b16e9](../submissions/259b16e9.md) | 836,073,196 | 1 |

Only the 64→32 pair has matching costs and reported artifact digest. Compare the measured directories for [4cabec7f](https://github.com/Layr-Labs/commit.golf/tree/3b06a34de0db813d972ce74d7d899af340555bbd/submission-commit-golf-64-32-product) and [66f1706d](https://github.com/Layr-Labs/commit.golf/tree/bd4324cea2ee8ac29cea6dab4fc5b43659b53dc4/submission-commit-golf-64-32-pareto). They have the same Git tree across 504 files. The equal result supplies one implementation example across two rules. Both [Product](https://api.yukon.org/api/submissions/4cabec7f-d70c-4164-b2fe-7ff7cf780abe/attribution) and [Pareto](https://api.yukon.org/api/submissions/66f1706d-cd22-4378-9c9c-cef5a1fcc8c9/attribution) name GumbiiDigital · [685d0335](../submissions/685d0335.md) and staccDOTsol · [9e727556](../submissions/9e727556.md) in their declarations.

The five new filings proposed seven links to four distinct IDs. Each staccDOTsol filing named the previous record on its Product track. The two rajdeep-singha declarations named the same two Product filings. All seven proposals were pending. The service reported no verified parent for any of the five. Read the declarations separately from the measured credit and scoring history.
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

Across all 20 scored rejections, the reconstructed reference moves between creation and publication for 12. Of the full group, 9 would beat their creation-time value. At score publication 2 tie and 18 are higher. All 268 accepted Product records improve on their own publication-time reference.

## Reconstructing the reference

Sort one Product track by `scorePublishedAt`. For each event take the minimum of strictly earlier accepted scores or the stated benchmark baseline before the first acceptance. Repeat at `createdAt`. Report the difference as current score minus that reference. Positive means more costly. Never put a rejected cost into the next reference. See [the independent calculation](../overview/02-reproduce.md).

A second clock matters. On 96→32 Product, [4fc1fdc6](../submissions/4fc1fdc6.md) by `AdamGagol` published at 2026-11-26T06:54:47.470Z, then finished promotion at 2026-11-26T06:57:44.945Z. In between, [cfff5595](../submissions/cfff5595.md) by `0xplemonade` published at 2026-11-26T06:57:33.054Z. Its reference is 66,295,044,031,488 by publication and 66,447,511,226,368 by completed promotion. It beats both. These are reconstructions from public times. Only the platform determines the actual decision order.

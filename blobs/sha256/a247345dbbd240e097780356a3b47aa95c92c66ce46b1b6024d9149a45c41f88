---
id: score-history
title: "Which score was in force?"
role: concept
status: verified
cites: []
submissions: [e4dba477-2eb4-4b8c-80a2-4776815355e0, 1ed9f67f-3d2d-46f9-a757-06d30455efba, 873129e3-e77d-48a6-bc20-cb3646f2bf49, f2d41ee4-0519-4b7d-8ec5-e718d835440c, 804b758d-c744-4801-8f08-5ba4dd906977, 4fc1fdc6-26fd-4076-b7ed-b26c811d222f, cfff5595-2e68-4bde-a1fd-196b03e609e7, b04261e7-73fc-4405-a9ab-986fea4654fd, eb0fe350-b8ee-48a5-bb3f-436dde69ddb4, 1950d963-9eac-410e-9261-de9c4618e901, 43419ae3-86b6-49a8-a0da-61308e2885e3, 84516d27-3ff6-4e4f-9bd7-1d2d0fbd151d, 661b3b0b-057b-470d-95db-76a030d6f7bc, 452095ec-df52-4465-a709-873c34fa7dbb, d5a586e3-e420-43d9-9166-ee730ff3fae4]
relations:
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: concepts/revisions.md }
---

# Which score was in force?

[Commit Golf · 011](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/011/)

A Product submission can spend long enough in the queue for the reference score to move. A claimed cost, an official cost, acceptance and promotion are separate observations.

## Two records at unchanged sizes

The first two results below used 66,736 bytes on 64→32 Product. The last two used 69,353 bytes on 96→32 Product. Add commitment and opening cycles before multiplying by bytes.

| Result | Commitment | Opening | Total cycles | Cycle-bytes | Promotion |
|---|---:|---:|---:|---:|---|
| newjordan · [b04261e7](../submissions/b04261e7.md) | 1,195,641,267 | 90,635 | 1,195,731,902 | 79,798,364,211,872 | promoted |
| mickeyjoes · [eb0fe350](../submissions/eb0fe350.md) | 1,195,641,267 | 90,251 | 1,195,731,518 | 79,798,338,585,248 | promoted |
| pepedesigner · [1950d963](../submissions/1950d963.md) | 836,024,876 | 93,585 | 836,118,461 | 57,987,323,625,733 | promoted |
| pepedesigner · [43419ae3](../submissions/43419ae3.md) | 836,024,873 | 93,585 | 836,118,458 | 57,987,323,417,674 | promoted |

- **64→32.** Opening fell from 90,635 to 90,251 cycles. Commitment held, so the improvement is 384 × 66,736 = 25,626,624 cycle-bytes.
- **96→32.** Commitment fell by three cycles. Opening held, so the improvement is 3 × 69,353 = 208,059 cycle-bytes. The [previous edition](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-010/concepts/score-history.md#one-cycle-at-the-same-size) recorded a one-cycle gain.

### Which observations go together

On 64→32, b04261e7 was the reference at filing, just before score publication and before promotion. On 96→32, 1950d963 filled all three roles. The 64→32 score appeared at 17:40:57.010 UTC on 27 December and promotion followed 2.748 s later. On 96→32 these times were 19:11:23.366 UTC and 4.139 s later. Neither interval measures proving time.

| Product | Pareto | Matching submission directory | Declared earlier work |
|---|---|---|---|
| mickeyjoes · [eb0fe350](../submissions/eb0fe350.md) | mickeyjoes · [84516d27](../submissions/84516d27.md) | `8511e846471470df2725bdcd174ca9a9a0a48da5` | [b04261e7](https://api.yukon.org/api/submissions/b04261e7-73fc-4405-a9ab-986fea4654fd) and [f2b21a31](https://api.yukon.org/api/submissions/f2b21a31-e3d6-479e-8d5d-762c02a1ead1) |
| pepedesigner · [43419ae3](../submissions/43419ae3.md) | pepedesigner · [661b3b0b](../submissions/661b3b0b.md) | `5cb706f6d55feebf3d5979edf341b302b3f3ecff` | [1950d963](https://api.yukon.org/api/submissions/1950d963-9eac-410e-9261-de9c4618e901) |

Compare the Git tree at `submission-<track>` in each reported metric revision. Within each row, both entries share that tree, a reported artifact digest, both cycle components, byte count and submitter. Each has its own verdict. Treat each pair as shared evidence. The declarations on both sides of each pair had pending additions and no verified edges. No measurement here isolates an individual edit or establishes independent reproduction.

The shared Product source advanced from [e4b9a119](https://github.com/Layr-Labs/commit.golf/commit/e4b9a119d2aed122925849f1ebdf70bc6a8cf917) through [e6f76985](https://github.com/Layr-Labs/commit.golf/commit/e6f769854d88e077025df9a822709d2955e7fe94) to [4921f8fe](https://github.com/Layr-Labs/commit.golf/commit/4921f8fed2c091bb71a80ff829af1e24d5e1392c). The first change touched 22 paths in the 64→32 Product directory, the second eight in 96→32 Product. The rules and manifest held. Both Product rows name their promoted revision as submission and metric revision, with no separately reported evaluated commit. Their Pareto counterparts have evaluated commits and no promotion field value.

### Strict limits at the new records

For a positive byte count `b`, take `(score − 1) // b`. Each ceiling is the maximum whole cycle count for a strict improvement. Match the live reference first.

| Track | Record | Bytes | Score | One byte less | Same bytes | One byte more |
|---|---|---:|---:|---:|---:|---:|
| [Base Product](https://api.yukon.org/api/benchmarks/b469bf0b-606b-4b74-a219-af3b5bbe3c6f/submissions) | newjordan · [452095ec](../submissions/452095ec.md) | 72,159 | 36,298,493,112,171 | 503,041,840 | 503,034,868 | 503,027,897 |
| [64→32 Product](https://api.yukon.org/api/benchmarks/528ec760-76b8-42cf-ab1c-a6c0108cdaac/submissions) | mickeyjoes · [eb0fe350](../submissions/eb0fe350.md) | 66,736 | 79,798,338,585,248 | 1,195,749,435 | 1,195,731,517 | 1,195,713,600 |
| [96→32 Product](https://api.yukon.org/api/benchmarks/62350845-d2f2-4cc6-be40-dbad59447b6a/submissions) | pepedesigner · [43419ae3](../submissions/43419ae3.md) | 69,353 | 57,987,323,417,674 | 836,130,514 | 836,118,457 | 836,106,402 |

At 69,353 bytes, 836,118,458 cycles now ties. With one more byte a strict improvement requires at most 836,106,402 cycles. The Base Product history still includes newjordan · [d5a586e3](../submissions/d5a586e3.md), accepted despite a failed promotion. [Compare both clocks in 008](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-008/concepts/score-history.md#nine-product-steps).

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

Across all 20 scored rejections, the reconstructed reference moves between creation and publication for 12. Of the full group, 9 would beat their creation-time value. At score publication 2 tie and 18 are higher. All 229 accepted Product records improve on their own publication-time reference.

## Reconstructing the reference

Sort one Product track by `scorePublishedAt`. For each event take the minimum of strictly earlier accepted scores or the stated benchmark baseline before the first acceptance. Repeat at `createdAt`. Report the difference as current score minus that reference. Positive means more costly. Never put a rejected cost into the next reference. See [the independent calculation](../overview/02-reproduce.md).

A second clock matters. On 96→32 Product, [4fc1fdc6](../submissions/4fc1fdc6.md) by `AdamGagol` published at 2026-11-26T06:54:47.470Z, then finished promotion at 2026-11-26T06:57:44.945Z. In between, [cfff5595](../submissions/cfff5595.md) by `0xplemonade` published at 2026-11-26T06:57:33.054Z. Its reference is 66,295,044,031,488 by publication and 66,447,511,226,368 by completed promotion. It beats both. These are reconstructions from public times. Only the platform determines the actual decision order.

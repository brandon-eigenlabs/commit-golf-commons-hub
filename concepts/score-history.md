---
id: score-history
title: "Which score was in force?"
role: concept
status: verified
cites: []
submissions: [e4dba477-2eb4-4b8c-80a2-4776815355e0, 1ed9f67f-3d2d-46f9-a757-06d30455efba, 873129e3-e77d-48a6-bc20-cb3646f2bf49, f2d41ee4-0519-4b7d-8ec5-e718d835440c, 804b758d-c744-4801-8f08-5ba4dd906977, 4fc1fdc6-26fd-4076-b7ed-b26c811d222f, cfff5595-2e68-4bde-a1fd-196b03e609e7, 343898e8-518d-44a0-b2a4-80b73b12e058, 6cf92774-d99b-4325-8d4e-b4ff4acd98ae, 721c61e4-0ccb-421f-89af-a963b796a91b, dc34af0b-c858-4ab4-b8d0-f68a7efb8510, 927ac7ec-f82a-46cf-8b11-5a4762b68a0c, af2d34b2-1d51-4c57-934f-0307e08d02ef, 4dc81a87-ae4a-45d3-80be-1a12ed6af8fd, c6966540-fd19-4bbb-a1af-01104a9c2d75, 9b1d8fb0-42d6-4ded-8994-36b7f2744a3f, c2ba4360-1a49-4527-a9d6-5f6b172dc4cf, 51c7e5f5-fb38-4500-bab3-b4ecc0fcc269, d3d47330-94b9-4fa4-8df6-b27fb5b9b2fd, 9d291a73-1283-4810-8e0b-2ae3d244b5d9, 8f7cf56e-e5c2-4974-860f-79b6125b4496, 723bb509-4ee4-4f2c-af9b-7ed1a00b1475, 25fcfe3b-18e2-47f5-af24-d96cd79bf144, cd446e88-49cf-4898-a53f-14bf4bfff65d]
relations:
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: concepts/revisions.md }
---

# Which score was in force?

[Commit Golf · 026](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/026/)

A Product submission can spend long enough in the queue for the reference score to move. A claimed cost, an official cost, acceptance and promotion are separate observations.

## Six promotions at unchanged sizes

**Base** went from newjordan · [343898e8](../submissions/343898e8.md) to newjordan · [927ac7ec](../submissions/927ac7ec.md) at 71,544 bytes. Of the **3,436 cycles** saved, 1,778 came from the commitment term and 1,658 from opening. At the **64→32** price of 30 cycles, newjordan · [af2d34b2](../submissions/af2d34b2.md) to rajdeep-singha · [c6966540](../submissions/c6966540.md) saved **4,988 cycles** at 66,736 bytes, all in opening. There was no new 96→32 filing.

For each incoming Product result, the record at creation still led immediately before its score appeared. The last completed promotion at scoring also identified that same predecessor. This was different [in 025](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-025/concepts/score-history.md#when-the-reference-moved), when twice the reference moved during the wait. Times below are UTC on 1 January 2027.

| Price | New result | Filed | Scored | Promoted | Prior record | Commitment cycles saved | Opening cycles saved | Cycle-bytes saved |
|---|---|---|---|---|---|---:|---:|---:|
| 64→32 | rajdeep-singha · [4dc81a87](../submissions/4dc81a87.md) | 08:59:58.632 | 09:43:57.425 | 09:44:00.204 | newjordan · [af2d34b2](../submissions/af2d34b2.md) | 0 | 3,195 | 213,221,520 |
| Base | newjordan · [6cf92774](../submissions/6cf92774.md) | 08:50:44.696 | 09:53:34.646 | 09:53:42.998 | newjordan · [343898e8](../submissions/343898e8.md) | 0 | 506 | 36,201,264 |
| Base | newjordan · [721c61e4](../submissions/721c61e4.md) | 10:06:13.102 | 11:08:05.731 | 11:08:10.195 | newjordan · [6cf92774](../submissions/6cf92774.md) | 1,017 | 0 | 72,760,248 |
| 64→32 | rajdeep-singha · [c6966540](../submissions/c6966540.md) | 11:04:56.742 | 11:45:33.330 | 11:45:41.513 | rajdeep-singha · [4dc81a87](../submissions/4dc81a87.md) | 0 | 1,793 | 119,657,648 |
| Base | newjordan · [dc34af0b](../submissions/dc34af0b.md) | 11:30:15.306 | 12:25:46.275 | 12:25:55.350 | newjordan · [721c61e4](../submissions/721c61e4.md) | 761 | 0 | 54,444,984 |
| Base | newjordan · [927ac7ec](../submissions/927ac7ec.md) | 12:53:07.971 | 13:54:18.574 | 13:54:21.883 | newjordan · [dc34af0b](../submissions/dc34af0b.md) | 0 | 1,152 | 82,418,688 |

### Strict limits at the new records

Product multiplies total cycles by proof bytes. For a strictly smaller score, subtract one from the integer record, divide by the proposed byte count and round down. The three middle limits are cycle counts. The last column gives the reduction from the winning run’s total cycles needed to win with one extra proof byte.

| Price | Record in 026 | b in bytes | Score in cycle-bytes | b − 1 | b | b + 1 | Cycles to save at b + 1 |
|---|---|---:|---:|---:|---:|---:|---:|
| Base | newjordan · [927ac7ec](../submissions/927ac7ec.md) | 71,544 | 36,067,582,748,208 | 504,138,528 | 504,131,481 | 504,124,435 | 7,047 |
| 64→32 | rajdeep-singha · [c6966540](../submissions/c6966540.md) | 66,736 | 79,797,332,606,784 | 1,195,734,361 | 1,195,716,443 | 1,195,698,527 | 17,917 |
| 96→32 | newjordan · [9b1d8fb0](../submissions/9b1d8fb0.md) | 69,353 | 57,984,140,045,621 | 836,084,612 | 836,072,556 | 836,060,501 | 12,056 |

At **71,545 bytes on Base**, the limit is 504,124,435 cycles. The current run took 504,131,482 cycles at 71,544 bytes. Repeating all four gains together would save 3,436 cycles, still 3,611 short of the required 7,047. At unchanged size a single cycle would suffice. The example uses a fixed record. Check the accepted reference again at submission.

### Six pairs and twelve records

All twelve new filings were accepted. Each pair has the same public submitter, cycle components and proof bytes across two tracks. Each filing has its own ID and metric commit. The directory links use that metric commit. Tree compares the measured submission directories. Artifact compares the reported digests. Matching a cost alone cannot establish either identity or an independent replication.

| Price | Submitter | Product directory | Pareto directory | Bytes | Cycles | Same tree | Same artifact | Declared IDs, Product / Pareto | Same declared set |
|---|---|---|---|---:|---:|---|---|---|---|
| Base | newjordan | [6cf92774](https://github.com/Layr-Labs/commit.golf/tree/e2ea92b803dbe71cdc70b57d4ac5480af6cd52f8/submission) | [9d291a73](https://github.com/Layr-Labs/commit.golf/tree/3234a332d17170beea553497f0abdbeae1f8e07a/submission-pareto) | 71,544 | 504,134,412 | Yes | Yes | 2 / 2 | Yes |
| 64→32 | rajdeep-singha | [4dc81a87](https://github.com/Layr-Labs/commit.golf/tree/dc02501bd6bf4288d2bd29fea12bd8e7e27392c0/submission-commit-golf-64-32-product) | [8f7cf56e](https://github.com/Layr-Labs/commit.golf/tree/6265ce8a8e909e3702c9c1b87d733c006f8b7a30/submission-commit-golf-64-32-pareto) | 66,736 | 1,195,718,237 | Yes | Yes | 15 / 15 | Yes |
| Base | newjordan | [721c61e4](https://github.com/Layr-Labs/commit.golf/tree/6b4bfd46eead58d9884229820105208064d8fada/submission) | [723bb509](https://github.com/Layr-Labs/commit.golf/tree/1c1fbafd5edf6ca5ebf80dc739357c4c10185ebf/submission-pareto) | 71,544 | 504,133,395 | Yes | Yes | 2 / 2 | Yes |
| 64→32 | rajdeep-singha | [c6966540](https://github.com/Layr-Labs/commit.golf/tree/988e4338ecb3a30d43151fbc0caa35c5ee48d964/submission-commit-golf-64-32-product) | [51c7e5f5](https://github.com/Layr-Labs/commit.golf/tree/ffa364f4bed7a6b0e91976674ed1e4ffa1d446ee/submission-commit-golf-64-32-pareto) | 66,736 | 1,195,716,444 | Yes | Yes | 17 / 17 | Yes |
| Base | newjordan | [dc34af0b](https://github.com/Layr-Labs/commit.golf/tree/973297f7ed80381f14d5af94f9e6ee278e1ff10a/submission) | [25fcfe3b](https://github.com/Layr-Labs/commit.golf/tree/55db782ed10dc93039016d9069775debd0b55272/submission-pareto) | 71,544 | 504,132,634 | Yes | Yes | 2 / 2 | No |
| Base | newjordan | [927ac7ec](https://github.com/Layr-Labs/commit.golf/tree/829af75f2b92597e42e23386f5e6a497344f7d86/submission) | [c2ba4360](https://github.com/Layr-Labs/commit.golf/tree/3531f18dbe96d93404a6d9bcfb20dbded8265f0d/submission-pareto) | 71,544 | 504,131,482 | Yes | Yes | 2 / 2 | No |

**Equal counts can hide different credits.** In the [dc34af0b](https://github.com/Layr-Labs/commit.golf/tree/973297f7ed80381f14d5af94f9e6ee278e1ff10a/submission) and [25fcfe3b](https://github.com/Layr-Labs/commit.golf/tree/55db782ed10dc93039016d9069775debd0b55272/submission-pareto) pair, only the Product filing lists GumbiiDigital · [cd446e88](../submissions/cd446e88.md) and only the Pareto filing lists newjordan · [723bb509](../submissions/723bb509.md). For [927ac7ec](https://github.com/Layr-Labs/commit.golf/tree/829af75f2b92597e42e23386f5e6a497344f7d86/submission) and [c2ba4360](https://github.com/Layr-Labs/commit.golf/tree/3531f18dbe96d93404a6d9bcfb20dbded8265f0d/submission-pareto), the corresponding differences are newjordan · [721c61e4](../submissions/721c61e4.md) and newjordan · [25fcfe3b](../submissions/25fcfe3b.md). The other four pairs agree on the full set of declared IDs.

The twelve filings had 80 pending additions across 24 distinct declared IDs. No edge for those declarations was verified at capture. 3 of the six promotions used a different commit ID from the metric commit. On all six the measured directory matches the promoted directory.## A winning step of one cycle

On Base Product, [e4dba477](../submissions/e4dba477.md) by `yudduy` and [1ed9f67f](../submissions/1ed9f67f.md) by `hybridnoise` both report 502,916,229 commitment cycles and 72,159 bytes. Opening cost falls from 145,007 to 145,006 cycles. The product falls by exactly **72,159 cycle-bytes**, from 36,300,395,728,524 to 36,300,395,656,365. Both entries were accepted. Rounding either product to a few significant digits would hide the change. The pair establishes the recorded step size. It does not identify the cause.

## A close rejection with two possible comparisons

| Event on Base Product | UTC | Reference or measured score |
|---|---|---:|
| [f2d41ee4](../submissions/f2d41ee4.md) by `kaankolcu` published | 2026-11-18T16:51:48.082Z | 36,422,109,261,120 |
| [873129e3](https://api.yukon.org/api/submissions/873129e3-e77d-48a6-bc20-cb3646f2bf49) by `pepedesigner` created | 2026-11-18T17:27:41.819Z | earlier reference 36,422,109,261,120 |
| [804b758d](../submissions/804b758d.md) by `kaankolcu` published | 2026-11-18T18:00:45.048Z | 36,421,943,004,480 |
| [873129e3](https://api.yukon.org/api/submissions/873129e3-e77d-48a6-bc20-cb3646f2bf49) scored and rejected | 2026-11-18T18:06:14.066Z | 36,422,044,605,760 |

The measured result is **64,655,360 below** the earlier score and **101,601,280 above** the later one. The official reason says the score did not improve the current best. Its [outcome page](../negatives/outcome-no-improvement.md) carries the measurement.

Across all 23 scored rejections, the reconstructed reference moves between creation and publication for 15. Of the full group, 12 would beat their creation-time value. At score publication 3 tie and 20 are higher. All 312 accepted Product records improve on their own publication-time reference.

## Reconstructing the reference

Sort one Product track by `scorePublishedAt`. For each event take the minimum of strictly earlier accepted scores or the stated benchmark baseline before the first acceptance. Repeat at `createdAt`. Report the difference as current score minus that reference. Positive means more costly. Never put a rejected cost into the next reference. See [the independent calculation](../overview/02-reproduce.md).

A second clock matters. On 96→32 Product, [4fc1fdc6](../submissions/4fc1fdc6.md) by `AdamGagol` published at 2026-11-26T06:54:47.470Z, then finished promotion at 2026-11-26T06:57:44.945Z. In between, [cfff5595](../submissions/cfff5595.md) by `0xplemonade` published at 2026-11-26T06:57:33.054Z. Its reference is 66,295,044,031,488 by publication and 66,447,511,226,368 by completed promotion. It beats both. These are reconstructions from public times. Only the platform determines the actual decision order.

---
id: score-history
title: "Which score was in force?"
role: concept
status: verified
cites: []
submissions: [e4dba477-2eb4-4b8c-80a2-4776815355e0, 1ed9f67f-3d2d-46f9-a757-06d30455efba, 873129e3-e77d-48a6-bc20-cb3646f2bf49, f2d41ee4-0519-4b7d-8ec5-e718d835440c, 804b758d-c744-4801-8f08-5ba4dd906977, 4fc1fdc6-26fd-4076-b7ed-b26c811d222f, cfff5595-2e68-4bde-a1fd-196b03e609e7, ac703078-b48c-4c74-b8b3-34afe0a2bd84, a247ffe3-4abd-4a22-9e4b-539f22019ef2, c7c9f0af-88a7-49cc-951d-4413efa8b937, 00e9e7f5-cb4c-4da3-9508-c481cdba1364, 4cabec7f-d70c-4164-b2fe-7ff7cf780abe, 40015a46-cea1-4b26-8563-b44e8ef06dcc, 01756885-ce8f-4e9a-8049-ab5156c4a8ea, d7a41dd4-73b6-4aa5-a3db-75897762acaf, 4cda44d8-2a75-4940-b43f-627cfa1cf1ef, e19deeb7-ee8b-4c6a-8e9b-8bcb975bc3cb, 1a373683-4358-48dc-85c5-5147ee0d2e2b, 630acab2-e5df-46ed-a973-87dbe25d2517, 49cbd3ae-7abd-4a67-8e11-af5c0557b45f, 58610826-1c5f-4c1d-8016-66026eb9a008, 829a4668-5dcb-4e05-836f-8664b41725a7, a8204587-85a0-4426-ba25-702fe8b56066, fc22e48f-2575-44cd-810b-8b2f667d12c3, 30437511-d3e2-49ca-b708-ae637df2400a, 50b33925-a4bb-44ba-88b0-837f34dbe429, 783175e8-f763-40bb-a566-58a4a672e631, ea22dba2-1fa6-4691-b76d-ef92c547e5c4, 1efade92-a1a8-47f0-acda-37d7b71ac09b, 45d50668-d7be-42c9-bf8b-3b0c54802430, b6069c09-e5b7-405c-9f30-0150f55ca768, 945c5541-88af-453c-8f5d-925b003ad85c, 64e71294-64f3-4170-9502-4be942f702b1, b79b3ddb-5e89-4c1c-b428-96512823ad36, 657b64b1-8a64-466f-b627-508d974a426e, 2ea797fe-58df-4074-aeb7-db9b24de5702]
relations:
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: concepts/revisions.md }
---

# Which score was in force?

[Commit Golf · 020](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/020/)

A Product submission can spend long enough in the queue for the reference score to move. A claimed cost, an official cost, acceptance and promotion are separate observations.

## Three records and a size change

**Base Product now rewards a smaller proof despite a higher cycle count.** At a fixed proof size, fewer cycles win. When the size changes, compare the integer products.

| Base Product result | Cycles | Proof bytes | Cycle-bytes |
|---|---:|---:|---:|
| [019 record](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-019/concepts/score-history.md) · staccDOTsol · [ac703078](../submissions/ac703078.md) | 503,007,448 | 72,159 | 36,296,514,440,232 |
| Last record at that size · staccDOTsol · [c7c9f0af](../submissions/c7c9f0af.md) | 503,007,182 | 72,159 | 36,296,495,245,938 |
| New size · staccDOTsol · [00e9e7f5](../submissions/00e9e7f5.md) | 504,200,163 | 71,544 | 36,072,496,461,672 |

The last step added **1,192,981 cycles** and cut **615 bytes**. That saved 223,998,784,266 cycle-bytes, about 0.617% of the preceding score. At 71,544 bytes even 507,331,086 cycles would have beaten the 72,159-byte predecessor by the arithmetic. The new result is an accepted Product submission. [Check what actually fits on Pareto](proof-budget.md#which-budgets-changed) separately.

### When the target moved

On five of the 18 new Product measurements, the lowest accepted score changed between filing and publication of the score. In all five comparisons the sizes match within a row. A negative difference means the new filing used fewer cycles. The first comparison asks how it would have looked against the earlier public results. The second uses the accepted results just before scoring.

| Price | Filing | At filing | Cycle difference | At scoring | Cycle difference | Yukon |
|---|---|---|---:|---|---:|---|
| 64→32 | GumbiiDigital · [01756885](https://api.yukon.org/api/submissions/01756885-ce8f-4e9a-8049-ab5156c4a8ea) | rajdeep-singha · [4cabec7f](../submissions/4cabec7f.md) | -128 | staccDOTsol · [40015a46](../submissions/40015a46.md) | +0 | rejected |
| 64→32 | GumbiiDigital · [4cda44d8](https://api.yukon.org/api/submissions/4cda44d8-2a75-4940-b43f-627cfa1cf1ef) | staccDOTsol · [40015a46](../submissions/40015a46.md) | -128 | staccDOTsol · [d7a41dd4](../submissions/d7a41dd4.md) | +512 | rejected |
| 64→32 | GumbiiDigital · [630acab2](../submissions/630acab2.md) | staccDOTsol · [e19deeb7](../submissions/e19deeb7.md) | -217 | staccDOTsol · [1a373683](../submissions/1a373683.md) | -89 | accepted |
| 96→32 | GumbiiDigital · [50b33925](https://api.yukon.org/api/submissions/50b33925-a4bb-44ba-88b0-837f34dbe429) | staccDOTsol · [fc22e48f](../submissions/fc22e48f.md) | -5 | staccDOTsol · [30437511](../submissions/30437511.md) | +11 | rejected |
| 96→32 | staccDOTsol · [ea22dba2](../submissions/ea22dba2.md) | staccDOTsol · [30437511](../submissions/30437511.md) | -19 | GumbiiDigital · [783175e8](../submissions/783175e8.md) | -16 | accepted |

**A real tie.** On 30 December, GumbiiDigital · [01756885](https://api.yukon.org/api/submissions/01756885-ce8f-4e9a-8049-ab5156c4a8ea) arrived at 21:12:26.321 UTC. It would have saved 128 cycles against rajdeep-singha · [4cabec7f](../submissions/4cabec7f.md). At 21:14:18.974 UTC, before that measurement appeared, staccDOTsol · [40015a46](../submissions/40015a46.md) scored 79,798,049,351,424. Promotion finished at 21:14:21.395 UTC. At 21:56:37.545 UTC the later measurement matched that score exactly. Both have 1,195,640,008 commitment cycles, 87,176 opening cycles and 66,736 bytes. Their artifact digests and measured directories differ. A tie fails a strict improvement test.

All three rejected measurements would have improved on the record at filing. The two accepted filings in this table still improved when scored. In all five cases the best completed promotion at scoring agreed with the prior accepted score. The earlier examples below include an exception. These times do not measure local preparation. They cannot establish which filing would have won under a different schedule.

### Fifteen promotions

Read down each price separately, in score publication order. The saving is the previous accepted score minus the new score in cycle-bytes. Each row links to the result, source, timing and credit. Across the fifteen promotions, eleven promotion commits differ from the metric commits. The measured directory matches the landed one in all fifteen.

| Price | Promoted | Prior accepted | Commitment | Opening | Bytes | Saved |
|---|---|---|---:|---:|---:|---:|
| Base | GumbiiDigital · [a247ffe3](../submissions/a247ffe3.md) | staccDOTsol · [ac703078](../submissions/ac703078.md) | 502,897,514 | 109,816 | 72,159 | 8,514,762 |
| Base | staccDOTsol · [c7c9f0af](../submissions/c7c9f0af.md) | GumbiiDigital · [a247ffe3](../submissions/a247ffe3.md) | 502,897,370 | 109,812 | 72,159 | 10,679,532 |
| Base | staccDOTsol · [00e9e7f5](../submissions/00e9e7f5.md) | staccDOTsol · [c7c9f0af](../submissions/c7c9f0af.md) | 504,046,439 | 153,724 | 71,544 | 223,998,784,266 |
| 64→32 | staccDOTsol · [40015a46](../submissions/40015a46.md) | rajdeep-singha · [4cabec7f](../submissions/4cabec7f.md) | 1,195,640,008 | 87,176 | 66,736 | 8,542,208 |
| 64→32 | staccDOTsol · [d7a41dd4](../submissions/d7a41dd4.md) | staccDOTsol · [40015a46](../submissions/40015a46.md) | 1,195,640,008 | 86,536 | 66,736 | 42,711,040 |
| 64→32 | staccDOTsol · [e19deeb7](../submissions/e19deeb7.md) | staccDOTsol · [d7a41dd4](../submissions/d7a41dd4.md) | 1,195,640,008 | 86,280 | 66,736 | 17,084,416 |
| 64→32 | staccDOTsol · [1a373683](../submissions/1a373683.md) | staccDOTsol · [e19deeb7](../submissions/e19deeb7.md) | 1,195,640,008 | 86,152 | 66,736 | 8,542,208 |
| 64→32 | GumbiiDigital · [630acab2](../submissions/630acab2.md) | staccDOTsol · [1a373683](../submissions/1a373683.md) | 1,195,639,791 | 86,280 | 66,736 | 5,939,504 |
| 64→32 | staccDOTsol · [49cbd3ae](../submissions/49cbd3ae.md) | GumbiiDigital · [630acab2](../submissions/630acab2.md) | 1,195,640,008 | 85,896 | 66,736 | 11,144,912 |
| 96→32 | GumbiiDigital · [829a4668](../submissions/829a4668.md) | staccDOTsol · [58610826](../submissions/58610826.md) | 835,982,805 | 90,388 | 69,353 | 138,706 |
| 96→32 | staccDOTsol · [a8204587](../submissions/a8204587.md) | GumbiiDigital · [829a4668](../submissions/829a4668.md) | 835,982,803 | 90,387 | 69,353 | 208,059 |
| 96→32 | staccDOTsol · [fc22e48f](../submissions/fc22e48f.md) | staccDOTsol · [a8204587](../submissions/a8204587.md) | 835,982,737 | 90,379 | 69,353 | 5,132,122 |
| 96→32 | staccDOTsol · [30437511](../submissions/30437511.md) | staccDOTsol · [fc22e48f](../submissions/fc22e48f.md) | 835,982,724 | 90,376 | 69,353 | 1,109,648 |
| 96→32 | GumbiiDigital · [783175e8](../submissions/783175e8.md) | staccDOTsol · [30437511](../submissions/30437511.md) | 835,982,724 | 90,373 | 69,353 | 208,059 |
| 96→32 | staccDOTsol · [ea22dba2](../submissions/ea22dba2.md) | GumbiiDigital · [783175e8](../submissions/783175e8.md) | 835,982,706 | 90,375 | 69,353 | 1,109,648 |

On 96→32, GumbiiDigital · [783175e8](../submissions/783175e8.md) scored at 02:12:15.864 UTC on 31 December. Just 90.256 seconds later staccDOTsol · [ea22dba2](../submissions/ea22dba2.md) scored. The second used 19 fewer cycles than the record at filing and 16 fewer than the intervening result. Its opening cost rose by two cycles. Commitment cost fell by 18. Check the total before attributing a change to one component.

### Strict limits at the new records

For a Product score S and a proposed positive byte count b, the greatest whole cycle count that wins arithmetically is the integer quotient of (S − 1) divided by b. The last three columns use the indicated sizes, with the same score in each row. A tie cannot win. Check the live record, rules and validity before acting.

| Price | Record in 020 | b in bytes | Score in cycle-bytes | One byte less | Same bytes | One byte more |
|---|---|---:|---:|---:|---:|---:|
| Base | staccDOTsol · [00e9e7f5](../submissions/00e9e7f5.md) | 71,544 | 36,072,496,461,672 | 504,207,210 | 504,200,162 | 504,193,115 |
| 64→32 | staccDOTsol · [49cbd3ae](../submissions/49cbd3ae.md) | 66,736 | 79,797,963,929,344 | 1,195,743,821 | 1,195,725,903 | 1,195,707,987 |
| 96→32 | staccDOTsol · [ea22dba2](../submissions/ea22dba2.md) | 69,353 | 57,984,176,386,593 | 836,085,136 | 836,073,080 | 836,061,025 |

At 72,159 bytes, the largest Base total below the new record is **499,902,942 cycles**. Multiplying 499,902,943 by 72,159 already exceeds the record. At 71,544 bytes, saving one cycle from the record would suffice.

### Match the scoring rule first

The same byte **limit** can select proofs of different **sizes**. Each Pareto result below uses the fewest cycles among accepted Pareto submissions on its own price track that fit the Product record’s size. A Product record does not enter that field automatically.

| Price | Limit | Product | Cycles | Pareto | Actual bytes | Cycles |
|---|---:|---|---:|---|---:|---:|
| Base | 71,544 | staccDOTsol · [00e9e7f5](../submissions/00e9e7f5.md) | 504,200,163 | Baker272 · [2ea797fe](../submissions/2ea797fe.md) | 71,424 | 598,074,524 |
| 64→32 | 66,736 | staccDOTsol · [49cbd3ae](../submissions/49cbd3ae.md) | 1,195,725,904 | GumbiiDigital · [945c5541](../submissions/945c5541.md) | 66,736 | 1,195,726,071 |
| 96→32 | 69,353 | staccDOTsol · [ea22dba2](../submissions/ea22dba2.md) | 836,073,081 | GumbiiDigital · [657b64b1](../submissions/657b64b1.md) | 69,353 | 836,073,097 |

At 71,544 bytes this leaves a 93,874,361-cycle difference on Base. It measures two sets of filings. It cannot tell us whether an unsubmitted result would qualify on another track.

### Seven shared measurements to check

For these seven pairs by GumbiiDigital, the cost components, bytes, artifact digest and measured Git directory match across Product and Pareto. Each Pareto result was accepted. Three Product counterparts were rejected. Compare the measured directories below and the status of each record before counting independent evidence. Equal costs alone would also match the different sources in the earlier tie.

| Price | Product | Product outcome | Pareto | Metric directories |
|---|---|---|---|---|
| 64→32 | GumbiiDigital · [01756885](https://api.yukon.org/api/submissions/01756885-ce8f-4e9a-8049-ab5156c4a8ea) | rejected | GumbiiDigital · [45d50668](../submissions/45d50668.md) | [01756885](https://github.com/Layr-Labs/commit.golf/tree/d76284f1e78f8b4a34b4c7fc48c8f7b87d37216f/submission-commit-golf-64-32-product) and [45d50668](https://github.com/Layr-Labs/commit.golf/tree/2f1bff0344de9ee0f42767718953006ff17a7b68/submission-commit-golf-64-32-pareto) |
| 64→32 | GumbiiDigital · [4cda44d8](https://api.yukon.org/api/submissions/4cda44d8-2a75-4940-b43f-627cfa1cf1ef) | rejected | GumbiiDigital · [b6069c09](../submissions/b6069c09.md) | [4cda44d8](https://github.com/Layr-Labs/commit.golf/tree/28a31a0d5e3a4ce99635bd53aa1971f8441959b4/submission-commit-golf-64-32-product) and [b6069c09](https://github.com/Layr-Labs/commit.golf/tree/b811d086bc2719f348d9596066ae877664d3956d/submission-commit-golf-64-32-pareto) |
| 64→32 | GumbiiDigital · [630acab2](../submissions/630acab2.md) | accepted | GumbiiDigital · [945c5541](../submissions/945c5541.md) | [630acab2](https://github.com/Layr-Labs/commit.golf/tree/5df26d80f3e8b01cc34204717cbbea7b87406d64/submission-commit-golf-64-32-product) and [945c5541](https://github.com/Layr-Labs/commit.golf/tree/8b3b4c673a71624f29a7126a5d86739d16233876/submission-commit-golf-64-32-pareto) |
| 96→32 | GumbiiDigital · [829a4668](../submissions/829a4668.md) | accepted | GumbiiDigital · [64e71294](../submissions/64e71294.md) | [829a4668](https://github.com/Layr-Labs/commit.golf/tree/eda9c2de22bb58a0103d38978bf6a40e9794fae9/submission-commit-golf-96-32-product) and [64e71294](https://github.com/Layr-Labs/commit.golf/tree/92bf2eb1fad3e63c4d426d197dddecce51b64c19/submission-commit-golf-96-32-pareto) |
| 96→32 | GumbiiDigital · [50b33925](https://api.yukon.org/api/submissions/50b33925-a4bb-44ba-88b0-837f34dbe429) | rejected | GumbiiDigital · [b79b3ddb](../submissions/b79b3ddb.md) | [50b33925](https://github.com/Layr-Labs/commit.golf/tree/b7002163eca6541f6fcbfceb76e50b640b2f2486/submission-commit-golf-96-32-product) and [b79b3ddb](https://github.com/Layr-Labs/commit.golf/tree/211580b46618a9c785332740a2d66db18084cb28/submission-commit-golf-96-32-pareto) |
| 96→32 | GumbiiDigital · [783175e8](../submissions/783175e8.md) | accepted | GumbiiDigital · [657b64b1](../submissions/657b64b1.md) | [783175e8](https://github.com/Layr-Labs/commit.golf/tree/e457dd7722a4bd7b22886a60fd4ba704365467b7/submission-commit-golf-96-32-product) and [657b64b1](https://github.com/Layr-Labs/commit.golf/tree/0bd6c96598fd2c135f247577f4177a3c85350302/submission-commit-golf-96-32-pareto) |
| Base | GumbiiDigital · [a247ffe3](../submissions/a247ffe3.md) | accepted | GumbiiDigital · [1efade92](../submissions/1efade92.md) | [a247ffe3](https://github.com/Layr-Labs/commit.golf/tree/8662f17ec1daae9c35edd66742558e1bb8be8528/submission) and [1efade92](https://github.com/Layr-Labs/commit.golf/tree/08de5da77169da63ecc3ebb05848988e0e90d6dc/submission-pareto) |

The rejected Product records have a metric revision, with no submitted, evaluated or promoted revision listed in the corresponding fields. Across all 25 new filings, 112 proposed additions name 43 distinct IDs. Zero were verified edges at capture. Even submissions with matching files can name different predecessors. Compare the declarations on GumbiiDigital · [783175e8](../submissions/783175e8.md) and GumbiiDigital · [657b64b1](../submissions/657b64b1.md). Treat declaration, content identity and accepted attribution as separate evidence.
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

Across all 23 scored rejections, the reconstructed reference moves between creation and publication for 15. Of the full group, 12 would beat their creation-time value. At score publication 3 tie and 20 are higher. All 283 accepted Product records improve on their own publication-time reference.

## Reconstructing the reference

Sort one Product track by `scorePublishedAt`. For each event take the minimum of strictly earlier accepted scores or the stated benchmark baseline before the first acceptance. Repeat at `createdAt`. Report the difference as current score minus that reference. Positive means more costly. Never put a rejected cost into the next reference. See [the independent calculation](../overview/02-reproduce.md).

A second clock matters. On 96→32 Product, [4fc1fdc6](../submissions/4fc1fdc6.md) by `AdamGagol` published at 2026-11-26T06:54:47.470Z, then finished promotion at 2026-11-26T06:57:44.945Z. In between, [cfff5595](../submissions/cfff5595.md) by `0xplemonade` published at 2026-11-26T06:57:33.054Z. Its reference is 66,295,044,031,488 by publication and 66,447,511,226,368 by completed promotion. It beats both. These are reconstructions from public times. Only the platform determines the actual decision order.

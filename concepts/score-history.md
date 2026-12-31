---
id: score-history
title: "Which score was in force?"
role: concept
status: verified
cites: []
submissions: [e4dba477-2eb4-4b8c-80a2-4776815355e0, 1ed9f67f-3d2d-46f9-a757-06d30455efba, 873129e3-e77d-48a6-bc20-cb3646f2bf49, f2d41ee4-0519-4b7d-8ec5-e718d835440c, 804b758d-c744-4801-8f08-5ba4dd906977, 4fc1fdc6-26fd-4076-b7ed-b26c811d222f, cfff5595-2e68-4bde-a1fd-196b03e609e7, 00e9e7f5-cb4c-4da3-9508-c481cdba1364, cd446e88-49cf-4898-a53f-14bf4bfff65d, 49cbd3ae-7abd-4a67-8e11-af5c0557b45f, 2e434e40-5821-4341-8dad-c8ecacc5cef6, 172ea7eb-08ff-44c7-b76b-54d2d693bc22, 945a0978-fbfa-48c6-bf91-d092735c9c62, 1e39d0aa-9ff1-46a7-a47c-b8a012a075d2, ea22dba2-1fa6-4691-b76d-ef92c547e5c4, d256fb03-d372-4f4f-9556-0dd165b5412c, 0ba2c780-462d-48c1-81ac-bf01f615b2f6, 77cdc3dc-65ef-4435-855b-bb145fc5c401, b3bc41bb-8a95-4c16-a1e5-c211df94f9ee, a0a823e6-257c-4bf4-b418-968c868d351b, 3fbc420c-9a74-4cc1-ade4-32e7eb052485, fdddd45d-2b41-431d-889f-28e9f4faa050, 82b74ce3-2a30-4685-8f3e-ce0b2eec35cf, 0555348f-0a25-4e5e-a70a-a785a3288521]
relations:
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: concepts/revisions.md }
---

# Which score was in force?

[Commit Golf · 021](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/021/)

A Product submission can spend long enough in the queue for the reference score to move. A claimed cost, an official cost, acceptance and promotion are separate observations.

## Five promotions at unchanged sizes

All five improved the previous Product score at the same proof size. In each case the best accepted score already public at filing was still the previous score when the result appeared. Compare this with the [three rejections in 020](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-020/concepts/score-history.md#when-the-target-moved). Filing time alone cannot settle a close call.

| Price | Previous result | Promoted result | Bytes | Commit cycles saved | Opening cycles saved | Cycle-bytes saved |
|---|---|---|---:|---:|---:|---:|
| Base | staccDOTsol · [00e9e7f5](../submissions/00e9e7f5.md) | GumbiiDigital · [cd446e88](../submissions/cd446e88.md) | 71,544 | 64,992 | 0 | 4,649,787,648 |
| 64→32 | staccDOTsol · [49cbd3ae](../submissions/49cbd3ae.md) | GumbiiDigital · [2e434e40](../submissions/2e434e40.md) | 66,736 | 281 | 0 | 18,752,816 |
| 64→32 | GumbiiDigital · [2e434e40](../submissions/2e434e40.md) | rajdeep-singha · [172ea7eb](../submissions/172ea7eb.md) | 66,736 | 0 | 256 | 17,084,416 |
| 64→32 | rajdeep-singha · [172ea7eb](../submissions/172ea7eb.md) | rajdeep-singha · [945a0978](../submissions/945a0978.md) | 66,736 | 0 | 128 | 8,542,208 |
| 96→32 | staccDOTsol · [ea22dba2](../submissions/ea22dba2.md) | GumbiiDigital · [d256fb03](../submissions/d256fb03.md) | 69,353 | 0 | 3 | 208,059 |

The first 64→32 step took 281 cycles off commitment. The next two took 256 and 128 off opening. The combined saving against 020 is 665 cycles. At the same 66,736-byte limit the **Pareto** saving is 832, because the previous choices there and on Product differed by 167 cycles. [Check the Pareto comparison](proof-budget.md#which-budgets-changed).

### Strict limits at the new records

For score S and positive proof size b, the last whole cycle count below the record is `(S − 1) // b`. The last three columns give that ceiling at the record size minus one byte, at the same size and at one byte more. A tie falls short. Check the live score and eligibility before relying on a ceiling.

| Price | Record in 021 | b in bytes | Score in cycle-bytes | One byte less | Same bytes | One byte more |
|---|---|---:|---:|---:|---:|---:|
| Base | GumbiiDigital · [cd446e88](../submissions/cd446e88.md) | 71,544 | 36,067,846,674,024 | 504,142,217 | 504,135,170 | 504,128,124 |
| 64→32 | rajdeep-singha · [945a0978](../submissions/945a0978.md) | 66,736 | 79,797,919,549,904 | 1,195,743,156 | 1,195,725,238 | 1,195,707,322 |
| 96→32 | GumbiiDigital · [d256fb03](../submissions/d256fb03.md) | 69,353 | 57,984,176,178,534 | 836,085,133 | 836,073,077 | 836,061,022 |

At 72,159 bytes the strict Base ceiling is **499,838,504 cycles**. At 71,544 bytes it is **504,135,170 cycles**. These are arithmetic limits only.

### Five pairs

Each row compares two separately scored entries with the same submitter, artifact digest, commit cycles, opening cycles and proof size. Inspect the directories at the **metric commits** under the two paths. All five pairs have distinct commits. Two have identical Git trees and three differ only in README.md. Count each entry on its own track. Matching measurements alone give little evidence of independent replication.

| Price | Product | Pareto | Cycles | Directories | File difference |
|---|---|---|---:|---|---|
| 64→32 | GumbiiDigital · [2e434e40](../submissions/2e434e40.md) | GumbiiDigital · [77cdc3dc](../submissions/77cdc3dc.md) | 1,195,725,623 | [2e434e40](https://github.com/Layr-Labs/commit.golf/tree/668b412372d9ab3933243de1380f2ff6d0379637/submission-commit-golf-64-32-product) and [77cdc3dc](https://github.com/Layr-Labs/commit.golf/tree/4d94333a4b657e8d89a1b14b80fe4d05543c51a0/submission-commit-golf-64-32-pareto) | README.md only |
| 96→32 | GumbiiDigital · [d256fb03](../submissions/d256fb03.md) | GumbiiDigital · [82b74ce3](../submissions/82b74ce3.md) | 836,073,078 | [d256fb03](https://github.com/Layr-Labs/commit.golf/tree/ca88a5bde9636a40cf6200bce61cd5b78746da4a/submission-commit-golf-96-32-product) and [82b74ce3](https://github.com/Layr-Labs/commit.golf/tree/9d841b2e29f9803ae5d0c7c2d0c1f6319480dc74/submission-commit-golf-96-32-pareto) | README.md only |
| Base | GumbiiDigital · [cd446e88](../submissions/cd446e88.md) | GumbiiDigital · [0ba2c780](../submissions/0ba2c780.md) | 504,135,171 | [cd446e88](https://github.com/Layr-Labs/commit.golf/tree/4d191cc751e46d7ac085887f19c3a796d70a91ba/submission) and [0ba2c780](https://github.com/Layr-Labs/commit.golf/tree/fa607870b7d932940579c30c78a723cc4d7712a6/submission-pareto) | README.md only |
| 64→32 | rajdeep-singha · [172ea7eb](../submissions/172ea7eb.md) | rajdeep-singha · [b3bc41bb](../submissions/b3bc41bb.md) | 1,195,725,367 | [172ea7eb](https://github.com/Layr-Labs/commit.golf/tree/ece4b91a7340599bd739db42d92a20dddf6cd157/submission-commit-golf-64-32-product) and [b3bc41bb](https://github.com/Layr-Labs/commit.golf/tree/e4a4606cc9dc5dac5f839f008e2faad3d09017d9/submission-commit-golf-64-32-pareto) | Identical |
| 64→32 | rajdeep-singha · [945a0978](../submissions/945a0978.md) | rajdeep-singha · [a0a823e6](../submissions/a0a823e6.md) | 1,195,725,239 | [945a0978](https://github.com/Layr-Labs/commit.golf/tree/8a72c3fa504fab932de129b877968b142d0738d9/submission-commit-golf-64-32-product) and [a0a823e6](https://github.com/Layr-Labs/commit.golf/tree/552d0c70193c07e527eaf5313184fb70680fb110/submission-commit-golf-64-32-pareto) | Identical |

Attribution was available for all ten measured results. Across the fourteen new filings, eleven attribution responses reported 49 proposed links to 21 distinct earlier submissions, with no verified parents recorded. Three failed entries returned HTTP 404 for attribution. [Check declarations by full ID](../data/records.json). A declaration and a file match answer different questions.

### Four runs without a score

Yukon names setup-verifier on each of GumbiiDigital · [1e39d0aa](https://api.yukon.org/api/submissions/1e39d0aa-9ff1-46a7-a47c-b8a012a075d2) ([run](https://github.com/Layr-Labs/commit.golf/actions/runs/52886364801)), GumbiiDigital · [3fbc420c](https://api.yukon.org/api/submissions/3fbc420c-9a74-4cc1-ade4-32e7eb052485) ([run](https://github.com/Layr-Labs/commit.golf/actions/runs/52886371988)), GumbiiDigital · [0555348f](https://api.yukon.org/api/submissions/0555348f-0a25-4e5e-a70a-a785a3288521) ([run](https://github.com/Layr-Labs/commit.golf/actions/runs/52889366216)), GumbiiDigital · [fdddd45d](https://api.yukon.org/api/submissions/fdddd45d-2b41-431d-889f-28e9f4faa050) ([run](https://github.com/Layr-Labs/commit.golf/actions/runs/52895396460)). The job histories also mark Collect results as failed. Two runner exits on each job leave the setup excerpt unresolved under the single-exit rule. These [four failures](../negatives/outcome-failed-unresolved.md) supply no official cost comparison or conclusion about what would have passed. Revisit the classification if a unique setup exit can be established.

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

Across all 23 scored rejections, the reconstructed reference moves between creation and publication for 15. Of the full group, 12 would beat their creation-time value. At score publication 3 tie and 20 are higher. All 288 accepted Product records improve on their own publication-time reference.

## Reconstructing the reference

Sort one Product track by `scorePublishedAt`. For each event take the minimum of strictly earlier accepted scores or the stated benchmark baseline before the first acceptance. Repeat at `createdAt`. Report the difference as current score minus that reference. Positive means more costly. Never put a rejected cost into the next reference. See [the independent calculation](../overview/02-reproduce.md).

A second clock matters. On 96→32 Product, [4fc1fdc6](../submissions/4fc1fdc6.md) by `AdamGagol` published at 2026-11-26T06:54:47.470Z, then finished promotion at 2026-11-26T06:57:44.945Z. In between, [cfff5595](../submissions/cfff5595.md) by `0xplemonade` published at 2026-11-26T06:57:33.054Z. Its reference is 66,295,044,031,488 by publication and 66,447,511,226,368 by completed promotion. It beats both. These are reconstructions from public times. Only the platform determines the actual decision order.

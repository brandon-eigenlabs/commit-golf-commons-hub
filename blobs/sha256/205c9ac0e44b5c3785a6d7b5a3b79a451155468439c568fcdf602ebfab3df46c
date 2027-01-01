---
id: score-history
title: "Which score was in force?"
role: concept
status: verified
cites: []
submissions: [e4dba477-2eb4-4b8c-80a2-4776815355e0, 1ed9f67f-3d2d-46f9-a757-06d30455efba, 873129e3-e77d-48a6-bc20-cb3646f2bf49, f2d41ee4-0519-4b7d-8ec5-e718d835440c, 804b758d-c744-4801-8f08-5ba4dd906977, 4fc1fdc6-26fd-4076-b7ed-b26c811d222f, cfff5595-2e68-4bde-a1fd-196b03e609e7, 927ac7ec-f82a-46cf-8b11-5a4762b68a0c, 3a4d5df8-f56c-4633-bb9b-895a27e1182f, 66ecdecf-1267-4c1c-8f66-3bbbe758ba4b, fd15720a-153c-4322-ad27-f0c426212ea4, c6966540-fd19-4bbb-a1af-01104a9c2d75, 0c748e91-bbab-43cb-a005-be1f4ca3983f, 32b786b0-e1dc-4cd1-a947-c4d1eb529a91, f977de02-ae57-4a64-a250-37a612692618, 13eea11b-aab6-4172-bf62-db4517071470, 9b1d8fb0-42d6-4ded-8994-36b7f2744a3f, d9827db4-a845-4070-9fd3-ff4f28a3cb3d, 671c4c19-3ffb-4d83-8f30-d54f3532f58a, d3d47330-94b9-4fa4-8df6-b27fb5b9b2fd, 26cb24d3-9e5d-4d48-97cb-51a004ba8d00, afe82562-3b04-4747-9409-25193a3c831f, 9a03dcdf-ef2e-4e50-ad29-521f5c5f3d75, bc6bb2d6-476b-4782-a80c-658cf04dd819, fac7d87f-a766-4bd8-be37-972f13f488df, 66155286-8784-4e52-b990-890ddf6704b3, dc34af0b-c858-4ab4-b8d0-f68a7efb8510]
relations:
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: concepts/revisions.md }
---

# Which score was in force?

[Commit Golf · 027](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/027/)

A Product submission can spend long enough in the queue for the reference score to move. A claimed cost, an official cost, acceptance and promotion are separate observations.

## When the reference changed

**64→32, 30 cycles per permutation.** newjordan · [32b786b0](https://api.yukon.org/api/submissions/32b786b0-e1dc-4cd1-a947-c4d1eb529a91) used 1,195,715,422 cycles and 66,736 proof bytes. Yukon recorded **79,797,264,402,592** and rejected it for failing to improve the current best. Replaying three references at the same size explains the difference.

| Reference | Product score | Highest winning cycles at 66,736 bytes | Compare the filing |
|---|---:|---:|---|
| At creation · rajdeep-singha · [c6966540](../submissions/c6966540.md) | 79,797,332,606,784 | 1,195,716,443 | 68,204,192 cycle-bytes better than the record |
| At scoring · Baker272 · [0c748e91](../submissions/0c748e91.md) | 79,784,335,353,344 | 1,195,521,687 | Needed 193,735 fewer cycles |
| At capture · newjordan · [13eea11b](../submissions/13eea11b.md) | 79,784,309,745,152 | 1,195,521,304 | Needs 194,118 fewer cycles |

Baker272’s 0c748e91 was already in the queue when newjordan filed 32b786b0. Its 48-byte reduction outweighed 665,744 extra cycles. Its score appeared at 14:47:59.131 and promotion finished at 14:48:01.555, between the other filing and its score. **An earlier request alone would not establish a win.** These timestamps measure no local testing time.

The [paired Pareto result](../submissions/bc6bb2d6.md) answers a different question. At 66,736 bytes, newjordan · [bc6bb2d6](../submissions/bc6bb2d6.md) cuts 666,382 cycles from the fastest result at a limit of 66,735. The smaller proof still wins the Product comparison. [Check both sides of the change](proof-budget.md#which-budgets-changed).

### Six promotions and one rejection

All times are UTC on 1 January 2027. The reference is the lowest accepted score published before the new score. For each of these seven events it also had the lowest completed promotion score at that instant. Savings are reference minus new score, in cycle-bytes. A negative number is a loss. Only the rejection lacks a promotion.

| Price | Result | Filed | Scored | Promoted | Reference | Bytes | Cycles | Saved |
|---|---|---|---|---|---|---:|---:|---:|
| 64→32 | Baker272 · [0c748e91](../submissions/0c748e91.md) | 14:06:27.429 | 14:47:59.131 | 14:48:01.555 | rajdeep-singha · [c6966540](../submissions/c6966540.md) | 66,688 | 1,196,382,188 | +12,997,253,440 |
| 64→32 | newjordan · [32b786b0](https://api.yukon.org/api/submissions/32b786b0-e1dc-4cd1-a947-c4d1eb529a91) | 14:29:30.829 | 15:14:30.123 | — | Baker272 · [0c748e91](../submissions/0c748e91.md) | 66,736 | 1,195,715,422 | -12,929,049,248 |
| Base | newjordan · [3a4d5df8](../submissions/3a4d5df8.md) | 14:22:29.416 | 15:25:12.749 | 15:25:22.157 | newjordan · [927ac7ec](../submissions/927ac7ec.md) | 71,544 | 504,129,946 | +109,891,584 |
| 64→32 | newjordan · [f977de02](../submissions/f977de02.md) | 16:54:40.618 | 17:38:20.601 | 17:38:22.760 | Baker272 · [0c748e91](../submissions/0c748e91.md) | 66,688 | 1,196,382,060 | +8,536,064 |
| Base | newjordan · [66ecdecf](../submissions/66ecdecf.md) | 16:54:39.730 | 17:56:17.823 | 17:56:25.802 | newjordan · [3a4d5df8](../submissions/3a4d5df8.md) | 71,544 | 504,128,867 | +77,195,976 |
| 64→32 | newjordan · [13eea11b](../submissions/13eea11b.md) | 17:53:58.408 | 18:36:36.237 | 18:36:45.352 | newjordan · [f977de02](../submissions/f977de02.md) | 66,688 | 1,196,381,804 | +17,072,128 |
| Base | newjordan · [fd15720a](../submissions/fd15720a.md) | 18:21:36.405 | 19:24:26.841 | 19:24:35.456 | newjordan · [66ecdecf](../submissions/66ecdecf.md) | 71,544 | 504,128,611 | +18,315,264 |

On Base, newjordan · [927ac7ec](../submissions/927ac7ec.md) to newjordan · [fd15720a](../submissions/fd15720a.md) saved 2,871 opening cycles with no change to commitment cycles or proof size. On 64→32 the last two promotions saved 128 and 256 opening cycles. Relative to 026, the latest 64→32 record spends 616,675 extra commitment cycles and 48,685 extra opening cycles for 48 fewer bytes. No new 96→32 filing entered the window.

### Strict limits at the new records

Product multiplies total cycles by proof bytes. To beat a record at a proposed size, subtract one from the record and divide by that size, rounding down. The three middle limits are the highest winning cycle counts at one byte less, the same size and one byte more. The final column is the minimum saving against the recorded cycles if a proof grows by one byte.

| Price | Record | Bytes | Product | −1 byte | Same size | +1 byte | Must save |
|---|---|---:|---:|---:|---:|---:|---:|
| Base | newjordan · [fd15720a](../submissions/fd15720a.md) | 71,544 | 36,067,377,345,384 | 504,135,657 | 504,128,610 | 504,121,564 | 7,047 |
| 64→32 | newjordan · [13eea11b](../submissions/13eea11b.md) | 66,688 | 79,784,309,745,152 | 1,196,399,744 | 1,196,381,803 | 1,196,363,864 | 17,940 |
| 96→32 | newjordan · [9b1d8fb0](../submissions/9b1d8fb0.md) | 69,353 | 57,984,140,045,621 | 836,084,612 | 836,072,556 | 836,060,501 | 12,056 |

### Six pairs with matching measurements

Within each pair the two public metrics revisions differ. Their track directories have equal Git trees. The artifact digests, both cycle components and proof sizes also match. Treat each pair as linked evidence. These comparisons do not establish independent reproduction. Four of the six promotions also use a different commit from their metrics revision. All six preserve the corresponding submission directory. The rejection has a public metrics revision but no submitted or promoted commit in the listing.

| Price | Public submitter | Product directory | Pareto directory | Bytes | Cycles | Declared counts | Same IDs |
|---|---|---|---|---:|---:|---:|---|
| 64→32 | newjordan | [f977de02](https://github.com/Layr-Labs/commit.golf/tree/b7d7077dabeef21538c8f397ec1508f9faf1e7b4/submission-commit-golf-64-32-product) | [66155286](https://github.com/Layr-Labs/commit.golf/tree/9d95210e359b8a4d564ce526900a728ed7d05051/submission-commit-golf-64-32-pareto) | 66,688 | 1,196,382,060 | 2 / 2 | Yes |
| 64→32 | newjordan | [13eea11b](https://github.com/Layr-Labs/commit.golf/tree/508f9db270fd1b3f870ca4eab2bafb758d526fbc/submission-commit-golf-64-32-product) | [671c4c19](https://github.com/Layr-Labs/commit.golf/tree/3d844d0e5787f17388b4519e0da2d4d170a12c15/submission-commit-golf-64-32-pareto) | 66,688 | 1,196,381,804 | 3 / 3 | Yes |
| Base | newjordan | [3a4d5df8](https://github.com/Layr-Labs/commit.golf/tree/03f9dfffd182585ff2195ed8235321307d54bcda/submission) | [9a03dcdf](https://github.com/Layr-Labs/commit.golf/tree/b4e506ade9286d58a6fedb951476a7db2f7ec5b8/submission-pareto) | 71,544 | 504,129,946 | 2 / 2 | No |
| Base | newjordan | [66ecdecf](https://github.com/Layr-Labs/commit.golf/tree/2454b4f9c5d056c468cb829dc685b60a0aba27c0/submission) | [fac7d87f](https://github.com/Layr-Labs/commit.golf/tree/d1a93087819b197a087d84a58c2e6b1f326d9c03/submission-pareto) | 71,544 | 504,128,867 | 1 / 1 | Yes |
| Base | newjordan | [fd15720a](https://github.com/Layr-Labs/commit.golf/tree/5f6d338256d356776b4afcb166a350b9c03babb7/submission) | [d9827db4](https://github.com/Layr-Labs/commit.golf/tree/6fa899e0db5fbe52edef6712fed005d070688e36/submission-pareto) | 71,544 | 504,128,611 | 1 / 1 | Yes |
| 64→32 | newjordan | [32b786b0](https://github.com/Layr-Labs/commit.golf/tree/2576f0e309e8e6e1f754bd090c4d4fb1003bb15e/submission-commit-golf-64-32-product) | [bc6bb2d6](https://github.com/Layr-Labs/commit.golf/tree/737baac3a5a59ed872333922597162f2f136f237/submission-commit-golf-64-32-pareto) | 66,736 | 1,195,715,422 | 1 / 1 | Yes |

**Credit can differ.** [3a4d5df8](https://api.yukon.org/api/submissions/3a4d5df8-f56c-4633-bb9b-895a27e1182f/attribution) and [9a03dcdf](https://api.yukon.org/api/submissions/9a03dcdf-ef2e-4e50-ad29-521f5c5f3d75/attribution) both name newjordan · [927ac7ec](../submissions/927ac7ec.md). Only the former also names newjordan · [dc34af0b](../submissions/dc34af0b.md). Only the latter also names newjordan · [c2ba4360](../submissions/c2ba4360.md). The fourteen measured filings have 26 proposed additions involving 13 distinct IDs. All were pending without a verified parent. A declaration alone does not establish the effect of an earlier submission.

The remaining filing, newjordan · [afe82562](https://api.yukon.org/api/submissions/afe82562-3b04-4747-9409-25193a3c831f), failed on Base Pareto. Yukon reported no code changes. It supplied no measurements and its attribution endpoint returned 404. Treat credit beyond the named submitter as unavailable. [Inspect the outcome register](../negatives/README.md).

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

Across all 24 scored rejections, the reconstructed reference moves between creation and publication for 16. Of the full group, 13 would beat their creation-time value. At score publication 3 tie and 21 are higher. All 318 accepted Product records improve on their own publication-time reference.

## Reconstructing the reference

Sort one Product track by `scorePublishedAt`. For each event take the minimum of strictly earlier accepted scores or the stated benchmark baseline before the first acceptance. Repeat at `createdAt`. Report the difference as current score minus that reference. Positive means more costly. Never put a rejected cost into the next reference. See [the independent calculation](../overview/02-reproduce.md).

A second clock matters. On 96→32 Product, [4fc1fdc6](../submissions/4fc1fdc6.md) by `AdamGagol` published at 2026-11-26T06:54:47.470Z, then finished promotion at 2026-11-26T06:57:44.945Z. In between, [cfff5595](../submissions/cfff5595.md) by `0xplemonade` published at 2026-11-26T06:57:33.054Z. Its reference is 66,295,044,031,488 by publication and 66,447,511,226,368 by completed promotion. It beats both. These are reconstructions from public times. Only the platform determines the actual decision order.

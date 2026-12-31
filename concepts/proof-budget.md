---
id: proof-budget
title: "What fits in 80 KiB?"
role: concept
status: verified
cites: [skyline2001]
submissions: [c11398f2-7943-46ae-b57d-76b98c0983f9, f975c880-f102-46dc-aa12-e1354b1d0b54, 8c865934-4145-4c56-9853-d5eb4584ec52, 6484af4b-e228-4644-aa7f-08fc70e648c2, 0ba2c780-462d-48c1-81ac-bf01f615b2f6, 1efade92-a1a8-47f0-acda-37d7b71ac09b, db72b088-c259-4b60-a583-5819afa8a0d3, 18f2ace6-17c0-41bc-a315-7ddd99a18663, daff765a-678a-4dcd-9b55-e776241458c3, 480f55ba-00ac-4f2f-8c3d-f3eb892ba992, cace302d-e895-44bd-b575-01419f326aa4, 754d973d-274d-48bb-9f7a-eb58bb82244f, 82b74ce3-2a30-4685-8f3e-ce0b2eec35cf, 9a45115a-51d7-4ee3-b291-ef10e59ce8e7, d675700d-9749-4757-8fd1-5f540624cd93, cd446e88-49cf-4898-a53f-14bf4bfff65d, 9d870318-21da-43fb-a1f8-c7135b6fd3d6, 337dbd19-f6e7-4ecc-aca4-0a61a035a70f]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: overview/00-contract-and-thresholds.md }
---

# What fits in 80 KiB?

[Commit Golf · 023](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/023/)

A Pareto reader may have a hard limit of 80 KiB, or **81,920 bytes**. This example keeps all accepted records within each track at or below that limit and asks for the smallest cycle count. It retains every tie.

| Pareto track | All accepted | At most 80 KiB | Fastest eligible IDs | Cycles | Proof bytes |
|---|---:|---:|---|---:|---:|
| [Base Pareto](../overview/pareto.md) | 452 | 330 | [c11398f2](../submissions/c11398f2.md) | 492,436,919 | 81,408 |
| [64→32 Pareto](../overview/64-32-pareto.md) | 112 | 105 | [f975c880](../submissions/f975c880.md) | 1,184,613,748 | 75,776 |
| [96→32 Pareto](../overview/96-32-pareto.md) | 121 | 115 | [8c865934](../submissions/8c865934.md) | 823,718,126 | 72,927 |

On Base Pareto, [6484af4b](../submissions/6484af4b.md) by `Baker272` reports 464,736,907 cycles and 152,288 bytes. At 80 KiB it no longer qualifies. [c11398f2](../submissions/c11398f2.md) by `yukonautominer` fits at 81,408 bytes, using 27,700,012 more cycles.


## Which budgets changed

Fix a price and a whole-byte limit, then choose the accepted Pareto result with the fewest cycles among those that fit. Compared with [022](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-022/concepts/proof-budget.md), two ranges changed, covering **8,518 combinations of track and byte limit**. Base and all remaining limits retain their earlier fastest fits.

| Pareto track | Inclusive byte limits | 022 | 023 | Cycles saved | Limits |
|---|---|---|---|---:|---:|
| 64→32 | 66,736–71,679 | rajdeep-singha · [db72b088](../submissions/db72b088.md) | rajdeep-singha · [480f55ba](../submissions/480f55ba.md) | 1,136 | 4,944 |
| 96→32 | 69,353–72,926 | GumbiiDigital · [82b74ce3](../submissions/82b74ce3.md) | GumbiiDigital · [9a45115a](../submissions/9a45115a.md) | 12 | 3,574 |

The previous 64→32 Pareto fit took 128 cycles more than the Product record at 66,736 bytes. Both tracks now have a result at 1,195,723,737 cycles at that size. Closing the gap accounts for the difference between 1,136 cycles saved here and 1,008 on Product. At 69,353 bytes on 96→32 both tracks gained the same 12 cycles.

### When one more byte matters

Each link fixes a limit within this edition. The selected proof may be smaller. Compare adjacent limits to see why the historical improvements above end at particular bytes.

| Track | Byte limit | Fastest eligible result | Bytes used | Cycles |
|---|---:|---|---:|---:|
| 64→32 Pareto | [66,735](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/023/#id=cace302d-e895-44bd-b575-01419f326aa4&bytes=66735) | Baker272 · [cace302d](../submissions/cace302d.md) | 66,480 | 1,204,226,371 |
| 64→32 Pareto | [66,736](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/023/#id=480f55ba-00ac-4f2f-8c3d-f3eb892ba992&bytes=66736) | rajdeep-singha · [480f55ba](../submissions/480f55ba.md) | 66,736 | 1,195,723,737 |
| 64→32 Pareto | [71,679](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/023/#id=480f55ba-00ac-4f2f-8c3d-f3eb892ba992&bytes=71679) | rajdeep-singha · [480f55ba](../submissions/480f55ba.md) | 66,736 | 1,195,723,737 |
| 64→32 Pareto | [71,680](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/023/#id=754d973d-274d-48bb-9f7a-eb58bb82244f&bytes=71680) | Baker272 · [754d973d](../submissions/754d973d.md) | 71,680 | 1,184,616,701 |
| 96→32 Pareto | [69,352](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/023/#id=d675700d-9749-4757-8fd1-5f540624cd93&bytes=69352) | newjordan · [d675700d](../submissions/d675700d.md) | 69,305 | 837,733,183 |
| 96→32 Pareto | [69,353](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/023/#id=9a45115a-51d7-4ee3-b291-ef10e59ce8e7&bytes=69353) | GumbiiDigital · [9a45115a](../submissions/9a45115a.md) | 69,353 | 836,073,066 |
| 96→32 Pareto | [72,926](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/023/#id=9a45115a-51d7-4ee3-b291-ef10e59ce8e7&bytes=72926) | GumbiiDigital · [9a45115a](../submissions/9a45115a.md) | 69,353 | 836,073,066 |
| 96→32 Pareto | [72,927](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/023/#id=8c865934-4145-4c56-9853-d5eb4584ec52&bytes=72927) | piyushjha0409 · [8c865934](../submissions/8c865934.md) | 72,927 | 823,718,126 |

On 96→32, raising the cap from 69,352 to 69,353 saves **1,660,117 cycles** because a different proof now fits. Hold the cap at 69,353 and the difference between editions is only **12 cycles**. At 72,927 the faster piyushjha0409 · [8c865934](../submissions/8c865934.md) is already available in both. At 81,920 the fastest fit on each of the three Pareto tracks is unchanged.

### Compare the scoring rules

At 66,736 bytes, compare rajdeep-singha · [9d870318](../submissions/9d870318.md) on 64→32 Product with the 64→32 Pareto choice in the table. At 69,353 bytes do the same with GumbiiDigital · [337dbd19](../submissions/337dbd19.md) on 96→32 Product. Even where the cycle counts agree, the tracks rank different quantities.

Base illustrates why this matters. At [71,544 bytes](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/023/#id=0ba2c780-462d-48c1-81ac-bf01f615b2f6&bytes=71544), Product GumbiiDigital · [cd446e88](../submissions/cd446e88.md) and Pareto GumbiiDigital · [0ba2c780](../submissions/0ba2c780.md) both took 504,135,171 cycles. With [72,159 bytes](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/023/#id=1efade92-a1a8-47f0-acda-37d7b71ac09b&bytes=72159) the fastest Base Pareto fit becomes GumbiiDigital · [1efade92](../submissions/1efade92.md). It saves 1,127,841 cycles but uses 615 more bytes. Multiplying its own cycles by its own bytes gives a higher product than the Base Product record. Both editions give the same answer.

### Other accepted fits

On 64→32, rajdeep-singha · [18f2ace6](../submissions/18f2ace6.md) and GumbiiDigital · [daff765a](../submissions/daff765a.md) also fit at 66,736 bytes. They take 368 and 128 more cycles respectively than rajdeep-singha · [480f55ba](../submissions/480f55ba.md). All three were accepted. [Check the corresponding Product records](score-history.md#measurements-that-match-across-tracks) before reusing a price.

## Reader corrections for 001 and 002

In 001, `bytes=81,920` could silently select the unrestricted Base Pareto answer. A pasted 13-digit value could also be truncated. In 002 a hand-edited key such as `BYTES=0` could still show an unrestricted comparison. In 023 these inputs suppress the budget result and share link. Use lowercase `bytes` once with 1 to 12 digits and no separators. [Check the intended 80 KiB result](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/023/#id=c11398f2-7943-46ae-b57d-76b98c0983f9&bytes=81920). To remove the cap, omit the key or clear the field.

## How to repeat it

Choose one track and a byte budget. Filter eligible accepted IDs. Minimize cycles within that set and list all rows matching the minimum. For a full tradeoff curve retain every pair that no other eligible pair dominates. A byte cap alone is monotone, so any point that dominates a fitting point also fits. An eligibility rule about source or origin can remove a dominating record, which is why the reader starts from all accepted rows.

For a budget below the smallest recorded proof, the correct answer is “no observed fit”. The data do not establish a minimum possible proof size. [The skyline operation](../papers/skyline2001.md) explains why dropping a single dimension changes the question. [Reproduce the query](../overview/02-reproduce.md).

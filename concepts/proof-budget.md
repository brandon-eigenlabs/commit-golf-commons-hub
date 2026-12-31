---
id: proof-budget
title: "What fits in 80 KiB?"
role: concept
status: verified
cites: [skyline2001]
submissions: [c11398f2-7943-46ae-b57d-76b98c0983f9, f975c880-f102-46dc-aa12-e1354b1d0b54, 8c865934-4145-4c56-9853-d5eb4584ec52, 6484af4b-e228-4644-aa7f-08fc70e648c2, 0ba2c780-462d-48c1-81ac-bf01f615b2f6, 1efade92-a1a8-47f0-acda-37d7b71ac09b, a0a823e6-257c-4bf4-b418-968c868d351b, 906c97a3-c097-4d53-a7cd-63ea75f05d3b, 3ebd386a-b8b6-4b33-b322-41ea18032ce8, db72b088-c259-4b60-a583-5819afa8a0d3, cace302d-e895-44bd-b575-01419f326aa4, 754d973d-274d-48bb-9f7a-eb58bb82244f, 82b74ce3-2a30-4685-8f3e-ce0b2eec35cf, d675700d-9749-4757-8fd1-5f540624cd93, cd446e88-49cf-4898-a53f-14bf4bfff65d, 54d9f462-5e9c-4a7e-8d8a-df533ccbee6b, d256fb03-d372-4f4f-9556-0dd165b5412c]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: overview/00-contract-and-thresholds.md }
---

# What fits in 80 KiB?

[Commit Golf · 022](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/022/)

A Pareto reader may have a hard limit of 80 KiB, or **81,920 bytes**. This example keeps all accepted records within each track at or below that limit and asks for the smallest cycle count. It retains every tie.

| Pareto track | All accepted | At most 80 KiB | Fastest eligible IDs | Cycles | Proof bytes |
|---|---:|---:|---|---:|---:|
| [Base Pareto](../overview/pareto.md) | 452 | 330 | [c11398f2](../submissions/c11398f2.md) | 492,436,919 | 81,408 |
| [64→32 Pareto](../overview/64-32-pareto.md) | 109 | 102 | [f975c880](../submissions/f975c880.md) | 1,184,613,748 | 75,776 |
| [96→32 Pareto](../overview/96-32-pareto.md) | 120 | 114 | [8c865934](../submissions/8c865934.md) | 823,718,126 | 72,927 |

On Base Pareto, [6484af4b](../submissions/6484af4b.md) by `Baker272` reports 464,736,907 cycles and 152,288 bytes. At 80 KiB it no longer qualifies. [c11398f2](../submissions/c11398f2.md) by `yukonautominer` fits at 81,408 bytes, using 27,700,012 more cycles.


## Which budgets changed

Only **64→32 Pareto** changed its fastest eligible result. For every integer limit from **66,736 through 71,679 bytes** the choice moved from rajdeep-singha · [a0a823e6](../submissions/a0a823e6.md) at 1,195,725,239 cycles in 021 to rajdeep-singha · [db72b088](../submissions/db72b088.md) at 1,195,724,873 in 022. That saves 366 cycles at a fixed limit, across 4,944 possible limits. Neither Base nor 96→32 Pareto changed any fastest fit.

### When one more byte matters

Read the table within 022. A limit can exceed the selected result’s proof size. Open the four limits and compare the selected case with the fastest fit.

| Byte limit | Fastest eligible result | Bytes used | Cycles |
|---:|---|---:|---:|
| [66,735](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/022/#id=cace302d-e895-44bd-b575-01419f326aa4&bytes=66735) | Baker272 · [cace302d](../submissions/cace302d.md) | 66,480 | 1,204,226,371 |
| [66,736](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/022/#id=db72b088-c259-4b60-a583-5819afa8a0d3&bytes=66736) | rajdeep-singha · [db72b088](../submissions/db72b088.md) | 66,736 | 1,195,724,873 |
| [71,679](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/022/#id=db72b088-c259-4b60-a583-5819afa8a0d3&bytes=71679) | rajdeep-singha · [db72b088](../submissions/db72b088.md) | 66,736 | 1,195,724,873 |
| [71,680](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/022/#id=754d973d-274d-48bb-9f7a-eb58bb82244f&bytes=71680) | Baker272 · [754d973d](../submissions/754d973d.md) | 71,680 | 1,184,616,701 |

Going from 66,735 to 66,736 bytes saves **8,501,498 cycles**. Going from 71,679 to 71,680 saves **11,108,172 cycles**. These are changes in what fits. The 366-cycle saving above holds the budget fixed and changes the edition. At 81,920 bytes the same earlier result Baker272 · [f975c880](../submissions/f975c880.md) still wins on 64→32.

### Two other accepted results

At 66,736 bytes rajdeep-singha · [906c97a3](../submissions/906c97a3.md) used 238 more cycles than the fastest fit and GumbiiDigital · [3ebd386a](../submissions/3ebd386a.md) used 128 more. Both were accepted. None of the three Pareto additions is a Product promotion. The last Product record at this size uses 128 fewer cycles than the fastest accepted Pareto fit. [See which three measurements match](score-history.md#measurements-that-match-across-tracks).

## Reader corrections for 001 and 002

In 001, `bytes=81,920` could silently select the unrestricted Base Pareto answer. A pasted 13-digit value could also be truncated. In 002 a hand-edited key such as `BYTES=0` could still show an unrestricted comparison. In 021 these inputs suppress the budget result and the share link. Use lowercase `bytes` once with 1 to 12 digits and no separators. [Check the intended 80 KiB result](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/022/#id=c11398f2-7943-46ae-b57d-76b98c0983f9&bytes=81920). To remove the cap, omit the key or clear the field.

## How to repeat it

Choose one track and a byte budget. Filter eligible accepted IDs. Minimize cycles within that set and list all rows matching the minimum. For a full tradeoff curve retain every pair that no other eligible pair dominates. A byte cap alone is monotone, so any point that dominates a fitting point also fits. An eligibility rule about source or origin can remove a dominating record, which is why the reader starts from all accepted rows.

For a budget below the smallest recorded proof, the correct answer is “no observed fit”. The data do not establish a minimum possible proof size. [The skyline operation](../papers/skyline2001.md) explains why dropping a single dimension changes the question. [Reproduce the query](../overview/02-reproduce.md).

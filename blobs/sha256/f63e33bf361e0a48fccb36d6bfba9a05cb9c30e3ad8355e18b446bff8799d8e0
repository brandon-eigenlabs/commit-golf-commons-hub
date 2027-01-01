---
id: proof-budget
title: "What fits in 80 KiB?"
role: concept
status: verified
cites: [skyline2001]
submissions: [c11398f2-7943-46ae-b57d-76b98c0983f9, f975c880-f102-46dc-aa12-e1354b1d0b54, 8c865934-4145-4c56-9853-d5eb4584ec52, 6484af4b-e228-4644-aa7f-08fc70e648c2, 0ba2c780-462d-48c1-81ac-bf01f615b2f6, 2ea797fe-58df-4074-aeb7-db9b24de5702, 480f55ba-00ac-4f2f-8c3d-f3eb892ba992, 65e2f90b-e1f8-4b6c-acab-7d2040334a33, cace302d-e895-44bd-b575-01419f326aa4, 754d973d-274d-48bb-9f7a-eb58bb82244f, 9a45115a-51d7-4ee3-b291-ef10e59ce8e7, d675700d-9749-4757-8fd1-5f540624cd93, cd446e88-49cf-4898-a53f-14bf4bfff65d, 9358f3d0-4fa0-4c47-ba7f-9fd385354c1b, b90a1424-3a81-476a-828e-f466e8c0a0b6]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: overview/00-contract-and-thresholds.md }
---

# What fits in 80 KiB?

[Commit Golf · 024](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/024/)

A Pareto reader may have a hard limit of 80 KiB, or **81,920 bytes**. This example keeps all accepted records within each track at or below that limit and asks for the smallest cycle count. It retains every tie.

| Pareto track | All accepted | At most 80 KiB | Fastest eligible IDs | Cycles | Proof bytes |
|---|---:|---:|---|---:|---:|
| [Base Pareto](../overview/pareto.md) | 452 | 330 | [c11398f2](../submissions/c11398f2.md) | 492,436,919 | 81,408 |
| [64→32 Pareto](../overview/64-32-pareto.md) | 113 | 106 | [f975c880](../submissions/f975c880.md) | 1,184,613,748 | 75,776 |
| [96→32 Pareto](../overview/96-32-pareto.md) | 121 | 115 | [8c865934](../submissions/8c865934.md) | 823,718,126 | 72,927 |

On Base Pareto, [6484af4b](../submissions/6484af4b.md) by `Baker272` reports 464,736,907 cycles and 152,288 bytes. At 80 KiB it no longer qualifies. [c11398f2](../submissions/c11398f2.md) by `yukonautominer` fits at 81,408 bytes, using 27,700,012 more cycles.


## Which budgets changed

Fix one Pareto track and a whole-byte limit. Among accepted submissions whose proof size fits, take the fewest cycles. Keep every tied ID. A particular cutoff can have one fastest fit even where the full boundary includes ties at other sizes.

Only the 64→32 track at the 30-cycle price changed. At limits from **66,736 through 71,679 bytes**, rajdeep-singha · [65e2f90b](../submissions/65e2f90b.md) displaces rajdeep-singha · [480f55ba](../submissions/480f55ba.md) with 1,195,723,481 cycles instead of 1,195,723,737. That saves **256 cycles** at each of **4,944** limits. At 66,735 neither fits. At 71,680 the faster Baker272 · [754d973d](../submissions/754d973d.md) fits. Base and 96→32 Pareto choices are unchanged from [023](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-023/concepts/proof-budget.md).

| Pareto track | Try this byte limit | Fastest eligible filing | Proof bytes | Cycles |
|---|---:|---|---:|---:|
| Base Pareto | [71,543](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/024/#id=2ea797fe-58df-4074-aeb7-db9b24de5702&bytes=71543) | Baker272 · [2ea797fe](../submissions/2ea797fe.md) | 71,424 | 598,074,524 |
| Base Pareto | [71,544](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/024/#id=0ba2c780-462d-48c1-81ac-bf01f615b2f6&bytes=71544) | GumbiiDigital · [0ba2c780](../submissions/0ba2c780.md) | 71,544 | 504,135,171 |
| 64→32 Pareto | [66,735](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/024/#id=cace302d-e895-44bd-b575-01419f326aa4&bytes=66735) | Baker272 · [cace302d](../submissions/cace302d.md) | 66,480 | 1,204,226,371 |
| 64→32 Pareto | [66,736](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/024/#id=65e2f90b-e1f8-4b6c-acab-7d2040334a33&bytes=66736) | rajdeep-singha · [65e2f90b](../submissions/65e2f90b.md) | 66,736 | 1,195,723,481 |
| 64→32 Pareto | [71,679](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/024/#id=65e2f90b-e1f8-4b6c-acab-7d2040334a33&bytes=71679) | rajdeep-singha · [65e2f90b](../submissions/65e2f90b.md) | 66,736 | 1,195,723,481 |
| 64→32 Pareto | [71,680](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/024/#id=754d973d-274d-48bb-9f7a-eb58bb82244f&bytes=71680) | Baker272 · [754d973d](../submissions/754d973d.md) | 71,680 | 1,184,616,701 |
| 96→32 Pareto | [69,352](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/024/#id=d675700d-9749-4757-8fd1-5f540624cd93&bytes=69352) | newjordan · [d675700d](../submissions/d675700d.md) | 69,305 | 837,733,183 |
| 96→32 Pareto | [69,353](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/024/#id=9a45115a-51d7-4ee3-b291-ef10e59ce8e7&bytes=69353) | GumbiiDigital · [9a45115a](../submissions/9a45115a.md) | 69,353 | 836,073,066 |
| 96→32 Pareto | [72,926](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/024/#id=9a45115a-51d7-4ee3-b291-ef10e59ce8e7&bytes=72926) | GumbiiDigital · [9a45115a](../submissions/9a45115a.md) | 69,353 | 836,073,066 |
| 96→32 Pareto | [72,927](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/024/#id=8c865934-4145-4c56-9853-d5eb4584ec52&bytes=72927) | piyushjha0409 · [8c865934](../submissions/8c865934.md) | 72,927 | 823,718,126 |

At the **96→32** limit of 69,353 bytes compare Rhossss · [b90a1424](../submissions/b90a1424.md) on Product with GumbiiDigital · [9a45115a](../submissions/9a45115a.md) on Pareto. Both fit exactly, but only the second belongs to the Pareto track. Using the Product filing as a Pareto reference would understate the accepted minimum by **508 cycles**. At 72,927 bytes piyushjha0409 · [8c865934](../submissions/8c865934.md) becomes the faster Pareto choice.

At the **64→32** limit of 66,736 bytes, rajdeep-singha · [9358f3d0](../submissions/9358f3d0.md) on Product and rajdeep-singha · [65e2f90b](../submissions/65e2f90b.md) on Pareto agree. [Check why they share evidence](score-history.md#two-filings-from-one-measured-directory).

### Repeat the comparison

Use the accepted rows of [the records](../data/records.json) and [the previous records](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-023/data/records.json). For each Pareto track, sort the union of proof sizes. At each size take the set of fastest fitting IDs in each edition. That set stays fixed until the next distinct size. Check the first eligible size and the final interval too. Merge adjacent changes with identical old and new sets. This comparison counts limits, not additional submissions.

## Reader corrections for 001 and 002

In 001, `bytes=81,920` could silently select the unrestricted Base Pareto answer. A pasted 13-digit value could also be truncated. In 002 a hand-edited key such as `BYTES=0` could still show an unrestricted comparison. In 024 these inputs suppress the budget result and share link. Use lowercase `bytes` once with 1 to 12 digits and no separators. [Check the intended 80 KiB result](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/024/#id=c11398f2-7943-46ae-b57d-76b98c0983f9&bytes=81920). To remove the cap, omit the key or clear the field.

## How to repeat it

Choose one track and a byte budget. Filter eligible accepted IDs. Minimize cycles within that set and list all rows matching the minimum. For a full tradeoff curve retain every pair that no other eligible pair dominates. A byte cap alone is monotone, so any point that dominates a fitting point also fits. An eligibility rule about source or origin can remove a dominating record, which is why the reader starts from all accepted rows.

For a budget below the smallest recorded proof, the correct answer is “no observed fit”. The data do not establish a minimum possible proof size. [The skyline operation](../papers/skyline2001.md) explains why dropping a single dimension changes the question. [Reproduce the query](../overview/02-reproduce.md).

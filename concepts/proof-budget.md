---
id: proof-budget
title: "What fits in 80 KiB?"
role: concept
status: verified
cites: [skyline2001]
submissions: [c11398f2-7943-46ae-b57d-76b98c0983f9, f975c880-f102-46dc-aa12-e1354b1d0b54, 8c865934-4145-4c56-9853-d5eb4584ec52, 6484af4b-e228-4644-aa7f-08fc70e648c2, 2ea797fe-58df-4074-aeb7-db9b24de5702, d9827db4-a845-4070-9fd3-ff4f28a3cb3d, cace302d-e895-44bd-b575-01419f326aa4, 9464bc10-844e-4400-80ad-38c65760e4a5, bc6bb2d6-476b-4782-a80c-658cf04dd819, 754d973d-274d-48bb-9f7a-eb58bb82244f, 671c4c19-3ffb-4d83-8f30-d54f3532f58a, d675700d-9749-4757-8fd1-5f540624cd93, d3d47330-94b9-4fa4-8df6-b27fb5b9b2fd, fd15720a-153c-4322-ad27-f0c426212ea4, 0a3d78c9-09a2-4ce3-bdc6-a1a6299b3790, 9b1d8fb0-42d6-4ded-8994-36b7f2744a3f]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: overview/00-contract-and-thresholds.md }
---

# What fits in 80 KiB?

[Commit Golf · 028](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/028/)

A Pareto reader may have a hard limit of 80 KiB, or **81,920 bytes**. This example keeps all accepted records within each track at or below that limit and asks for the smallest cycle count. It retains every tie.

| Pareto track | All accepted | At most 80 KiB | Fastest eligible IDs | Cycles | Proof bytes |
|---|---:|---:|---|---:|---:|
| [Base Pareto](../overview/pareto.md) | 461 | 339 | [c11398f2](../submissions/c11398f2.md) | 492,436,919 | 81,408 |
| [64→32 Pareto](../overview/64-32-pareto.md) | 124 | 117 | [f975c880](../submissions/f975c880.md) | 1,184,613,748 | 75,776 |
| [96→32 Pareto](../overview/96-32-pareto.md) | 122 | 116 | [8c865934](../submissions/8c865934.md) | 823,718,126 | 72,927 |

On Base Pareto, [6484af4b](../submissions/6484af4b.md) by `Baker272` reports 464,736,907 cycles and 152,288 bytes. At 80 KiB it no longer qualifies. [c11398f2](../submissions/c11398f2.md) by `yukonautominer` fits at 81,408 bytes, using 27,700,012 more cycles.

## Which budgets changed

**At 64→32 and 30 cycles per permutation, exactly 48 limits changed.** Between 66,688 and 66,735 bytes inclusive, GumbiiDigital · [9464bc10](../submissions/9464bc10.md) takes over from newjordan · [671c4c19](../submissions/671c4c19.md). Both proofs use 66,688 bytes. The newer one uses **256 fewer cycles**. One Pareto entry replaced another, so the count of 11 boundary IDs stayed the same. No fastest choice changed at the Base or 96→32 price.

| Limit in bytes | Fastest fit at 64→32, 30 cycles | Proof bytes | Cycles |
|---:|---|---:|---:|
| [66,687](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/028/#id=cace302d-e895-44bd-b575-01419f326aa4&bytes=66687) | Baker272 · [cace302d](../submissions/cace302d.md) | 66,480 | 1,204,226,371 |
| [66,688](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/028/#id=9464bc10-844e-4400-80ad-38c65760e4a5&bytes=66688) | GumbiiDigital · [9464bc10](../submissions/9464bc10.md) | 66,688 | 1,196,381,548 |
| [66,735](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/028/#id=9464bc10-844e-4400-80ad-38c65760e4a5&bytes=66735) | GumbiiDigital · [9464bc10](../submissions/9464bc10.md) | 66,688 | 1,196,381,548 |
| [66,736](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/028/#id=bc6bb2d6-476b-4782-a80c-658cf04dd819&bytes=66736) | newjordan · [bc6bb2d6](../submissions/bc6bb2d6.md) | 66,736 | 1,195,715,422 |
| [71,679](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/028/#id=bc6bb2d6-476b-4782-a80c-658cf04dd819&bytes=71679) | newjordan · [bc6bb2d6](../submissions/bc6bb2d6.md) | 66,736 | 1,195,715,422 |
| [71,680](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/028/#id=754d973d-274d-48bb-9f7a-eb58bb82244f&bytes=71680) | Baker272 · [754d973d](../submissions/754d973d.md) | 71,680 | 1,184,616,701 |

**Why the size of the saving depends on the question.** Comparing the same budget across editions gives 256 cycles. Increasing this edition’s budget from 66,687 to 66,688 saves 7,844,823 cycles. Increasing from 66,735 to 66,736 saves 666,126 more. Pareto permits every smaller proof that still fits. [Product charges the bytes actually used](score-history.md#strict-limits-at-the-new-records).

### Repeat the comparison

Compare accepted entries in [028 records](../data/records.json) with [027 records](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-027/data/records.json). For each Pareto track take the union of proof sizes in both editions and sort them. At each size, keep every ID tied for the fewest cycles among eligible proofs, then compare those sets between editions. The answer stays fixed until the next distinct size. Include the final open interval and the region below the first fit.

**Correction to 027.** The [027 replay instructions](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-027/concepts/proof-budget.md#repeat-the-comparison) pointed to 025 for the previous records. To reproduce the table in 027 use [026 records](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-026/data/records.json) and [027 records](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-027/data/records.json). That comparison gives 1,719 changed limits on Base and 4,992 at 64→32, with no change at 96→32. The table stands.

## Reader corrections for 001 and 002

In 001, `bytes=81,920` could silently select the unrestricted Base Pareto answer. A pasted 13-digit value could also be truncated. In 002 a hand-edited key such as `BYTES=0` could still show an unrestricted comparison. In 028 these inputs suppress the budget result and share link. Use lowercase `bytes` once with 1 to 12 digits and no separators. [Check the intended 80 KiB result](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/028/#id=c11398f2-7943-46ae-b57d-76b98c0983f9&bytes=81920). To remove the cap, omit the key or clear the field.

## How to repeat it

Choose one track and a byte budget. Filter eligible accepted IDs. Minimize cycles within that set and list all rows matching the minimum. For a full tradeoff curve retain every pair that no other eligible pair dominates. A byte cap alone is monotone, so any point that dominates a fitting point also fits. An eligibility rule about source or origin can remove a dominating record, which is why the reader starts from all accepted rows.

For a budget below the smallest recorded proof, the correct answer is “no observed fit”. The data do not establish a minimum possible proof size. [The skyline operation](../papers/skyline2001.md) explains why dropping a single dimension changes the question. [Reproduce the query](../overview/02-reproduce.md).

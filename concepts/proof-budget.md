---
id: proof-budget
title: "What fits in 80 KiB?"
role: concept
status: verified
cites: [skyline2001]
submissions: [c11398f2-7943-46ae-b57d-76b98c0983f9, f975c880-f102-46dc-aa12-e1354b1d0b54, 8c865934-4145-4c56-9853-d5eb4584ec52, 6484af4b-e228-4644-aa7f-08fc70e648c2, 9d291a73-1283-4810-8e0b-2ae3d244b5d9, 723bb509-4ee4-4f2c-af9b-7ed1a00b1475, 25fcfe3b-18e2-47f5-af24-d96cd79bf144, c2ba4360-1a49-4527-a9d6-5f6b172dc4cf, 1f55ed9c-9731-4cf4-9aa9-f4115045a384, 2ea797fe-58df-4074-aeb7-db9b24de5702, 1efade92-a1a8-47f0-acda-37d7b71ac09b, 8f7cf56e-e5c2-4974-860f-79b6125b4496, 51c7e5f5-fb38-4500-bab3-b4ecc0fcc269, c7bd8776-60ed-43a6-bee0-70b3a8aaea19, cace302d-e895-44bd-b575-01419f326aa4, 754d973d-274d-48bb-9f7a-eb58bb82244f, d675700d-9749-4757-8fd1-5f540624cd93, d3d47330-94b9-4fa4-8df6-b27fb5b9b2fd, 927ac7ec-f82a-46cf-8b11-5a4762b68a0c, c6966540-fd19-4bbb-a1af-01104a9c2d75, 9b1d8fb0-42d6-4ded-8994-36b7f2744a3f]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: overview/00-contract-and-thresholds.md }
---

# What fits in 80 KiB?

[Commit Golf · 026](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/026/)

A Pareto reader may have a hard limit of 80 KiB, or **81,920 bytes**. This example keeps all accepted records within each track at or below that limit and asks for the smallest cycle count. It retains every tie.

| Pareto track | All accepted | At most 80 KiB | Fastest eligible IDs | Cycles | Proof bytes |
|---|---:|---:|---|---:|---:|
| [Base Pareto](../overview/pareto.md) | 457 | 335 | [c11398f2](../submissions/c11398f2.md) | 492,436,919 | 81,408 |
| [64→32 Pareto](../overview/64-32-pareto.md) | 120 | 113 | [f975c880](../submissions/f975c880.md) | 1,184,613,748 | 75,776 |
| [96→32 Pareto](../overview/96-32-pareto.md) | 122 | 116 | [8c865934](../submissions/8c865934.md) | 823,718,126 | 72,927 |

On Base Pareto, [6484af4b](../submissions/6484af4b.md) by `Baker272` reports 464,736,907 cycles and 152,288 bytes. At 80 KiB it no longer qualifies. [c11398f2](../submissions/c11398f2.md) by `yukonautominer` fits at 81,408 bytes, using 27,700,012 more cycles.


## Which budgets changed

On each Pareto track, compare accepted proofs no larger than your byte limit. Choose the fewest cycles and keep every tied ID. Two ranges changed since 025. Every 96→32 choice held. All three tracks kept the same answer at 81,920 bytes.

| Pareto track | Inclusive limits in bytes | Number of limits | Fastest in 025 | Fastest in 026 | Cycles saved |
|---|---:|---:|---|---|---:|
| Base Pareto | 71,544–72,158 | 615 | newjordan · [1f55ed9c](../submissions/1f55ed9c.md) | newjordan · [c2ba4360](../submissions/c2ba4360.md) | 3,436 |
| 64→32 Pareto | 66,736–71,679 | 4,944 | newjordan · [c7bd8776](../submissions/c7bd8776.md) | rajdeep-singha · [51c7e5f5](../submissions/51c7e5f5.md) | 4,988 |

**Which comparisons survive an extra byte?** On Base, newjordan · [c2ba4360](../submissions/c2ba4360.md) still wins at 71,545 even though the [Product limit](score-history.md#strict-limits-at-the-new-records) gets stricter for a candidate that actually grows by one byte. A larger Pareto allowance leaves a smaller proof eligible. The Base choice changes at 72,159 bytes, when GumbiiDigital · [1efade92](../submissions/1efade92.md) fits. On 64→32, Baker272 · [754d973d](../submissions/754d973d.md) takes over at 71,680.

### Check the endpoints

Follow a limit to test the reader. Each row gives the size actually used by the selected filing. For the two changed ranges, check the limits just outside them as well as the first and last byte inside.

| Track | Limit in bytes | Fastest fit | Proof bytes | Cycles |
|---|---:|---|---:|---:|
| Base Pareto | [71,543](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/026/#id=2ea797fe-58df-4074-aeb7-db9b24de5702&bytes=71543) | Baker272 · [2ea797fe](../submissions/2ea797fe.md) | 71,424 | 598,074,524 |
| Base Pareto | [71,544](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/026/#id=c2ba4360-1a49-4527-a9d6-5f6b172dc4cf&bytes=71544) | newjordan · [c2ba4360](../submissions/c2ba4360.md) | 71,544 | 504,131,482 |
| Base Pareto | [71,545](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/026/#id=c2ba4360-1a49-4527-a9d6-5f6b172dc4cf&bytes=71545) | newjordan · [c2ba4360](../submissions/c2ba4360.md) | 71,544 | 504,131,482 |
| Base Pareto | [72,158](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/026/#id=c2ba4360-1a49-4527-a9d6-5f6b172dc4cf&bytes=72158) | newjordan · [c2ba4360](../submissions/c2ba4360.md) | 71,544 | 504,131,482 |
| Base Pareto | [72,159](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/026/#id=1efade92-a1a8-47f0-acda-37d7b71ac09b&bytes=72159) | GumbiiDigital · [1efade92](../submissions/1efade92.md) | 72,159 | 503,007,330 |
| Base Pareto | [81,920](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/026/#id=c11398f2-7943-46ae-b57d-76b98c0983f9&bytes=81920) | yukonautominer · [c11398f2](../submissions/c11398f2.md) | 81,408 | 492,436,919 |
| 64→32 Pareto | [66,735](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/026/#id=cace302d-e895-44bd-b575-01419f326aa4&bytes=66735) | Baker272 · [cace302d](../submissions/cace302d.md) | 66,480 | 1,204,226,371 |
| 64→32 Pareto | [66,736](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/026/#id=51c7e5f5-fb38-4500-bab3-b4ecc0fcc269&bytes=66736) | rajdeep-singha · [51c7e5f5](../submissions/51c7e5f5.md) | 66,736 | 1,195,716,444 |
| 64→32 Pareto | [66,737](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/026/#id=51c7e5f5-fb38-4500-bab3-b4ecc0fcc269&bytes=66737) | rajdeep-singha · [51c7e5f5](../submissions/51c7e5f5.md) | 66,736 | 1,195,716,444 |
| 64→32 Pareto | [71,679](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/026/#id=51c7e5f5-fb38-4500-bab3-b4ecc0fcc269&bytes=71679) | rajdeep-singha · [51c7e5f5](../submissions/51c7e5f5.md) | 66,736 | 1,195,716,444 |
| 64→32 Pareto | [71,680](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/026/#id=754d973d-274d-48bb-9f7a-eb58bb82244f&bytes=71680) | Baker272 · [754d973d](../submissions/754d973d.md) | 71,680 | 1,184,616,701 |
| 64→32 Pareto | [81,920](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/026/#id=f975c880-f102-46dc-aa12-e1354b1d0b54&bytes=81920) | Baker272 · [f975c880](../submissions/f975c880.md) | 75,776 | 1,184,613,748 |
| 96→32 Pareto | [69,352](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/026/#id=d675700d-9749-4757-8fd1-5f540624cd93&bytes=69352) | newjordan · [d675700d](../submissions/d675700d.md) | 69,305 | 837,733,183 |
| 96→32 Pareto | [69,353](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/026/#id=d3d47330-94b9-4fa4-8df6-b27fb5b9b2fd&bytes=69353) | newjordan · [d3d47330](../submissions/d3d47330.md) | 69,353 | 836,072,557 |
| 96→32 Pareto | [69,354](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/026/#id=d3d47330-94b9-4fa4-8df6-b27fb5b9b2fd&bytes=69354) | newjordan · [d3d47330](../submissions/d3d47330.md) | 69,353 | 836,072,557 |
| 96→32 Pareto | [81,920](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/026/#id=8c865934-4145-4c56-9853-d5eb4584ec52&bytes=81920) | piyushjha0409 · [8c865934](../submissions/8c865934.md) | 72,927 | 823,718,126 |

### Repeat the comparison

Use the accepted rows of [the records](../data/records.json) and [the previous records](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-025/data/records.json). For each Pareto track, sort the union of proof sizes. At each size take the set of fastest fitting IDs in each edition. That set stays fixed until the next distinct size. Check the first eligible size and the final interval too. Merge adjacent changes with identical old and new sets. The counts refer to distinct byte limits.

## Reader corrections for 001 and 002

In 001, `bytes=81,920` could silently select the unrestricted Base Pareto answer. A pasted 13-digit value could also be truncated. In 002 a hand-edited key such as `BYTES=0` could still show an unrestricted comparison. In 026 these inputs suppress the budget result and share link. Use lowercase `bytes` once with 1 to 12 digits and no separators. [Check the intended 80 KiB result](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/026/#id=c11398f2-7943-46ae-b57d-76b98c0983f9&bytes=81920). To remove the cap, omit the key or clear the field.

## How to repeat it

Choose one track and a byte budget. Filter eligible accepted IDs. Minimize cycles within that set and list all rows matching the minimum. For a full tradeoff curve retain every pair that no other eligible pair dominates. A byte cap alone is monotone, so any point that dominates a fitting point also fits. An eligibility rule about source or origin can remove a dominating record, which is why the reader starts from all accepted rows.

For a budget below the smallest recorded proof, the correct answer is “no observed fit”. The data do not establish a minimum possible proof size. [The skyline operation](../papers/skyline2001.md) explains why dropping a single dimension changes the question. [Reproduce the query](../overview/02-reproduce.md).

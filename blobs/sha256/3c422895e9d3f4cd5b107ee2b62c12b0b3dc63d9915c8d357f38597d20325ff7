---
id: proof-budget
title: "What fits in 80 KiB?"
role: concept
status: verified
cites: [skyline2001]
submissions: [c11398f2-7943-46ae-b57d-76b98c0983f9, f975c880-f102-46dc-aa12-e1354b1d0b54, 8c865934-4145-4c56-9853-d5eb4584ec52, 6484af4b-e228-4644-aa7f-08fc70e648c2, 1f55ed9c-9731-4cf4-9aa9-f4115045a384, 0ba2c780-462d-48c1-81ac-bf01f615b2f6, 2ea797fe-58df-4074-aeb7-db9b24de5702, 1efade92-a1a8-47f0-acda-37d7b71ac09b, b5c70067-78c5-4937-9856-ea1910740b25, 704696b5-d2c1-426f-ae40-07748f970ae2, 4bc404bf-e7ea-4020-99bd-54d62cb2e696, 6e3fa603-97e7-41a4-90e3-984592422312, c7bd8776-60ed-43a6-bee0-70b3a8aaea19, 65e2f90b-e1f8-4b6c-acab-7d2040334a33, cace302d-e895-44bd-b575-01419f326aa4, 754d973d-274d-48bb-9f7a-eb58bb82244f, d3d47330-94b9-4fa4-8df6-b27fb5b9b2fd, 9a45115a-51d7-4ee3-b291-ef10e59ce8e7, d675700d-9749-4757-8fd1-5f540624cd93, 343898e8-518d-44a0-b2a4-80b73b12e058, af2d34b2-1d51-4c57-934f-0307e08d02ef, 9b1d8fb0-42d6-4ded-8994-36b7f2744a3f]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: overview/00-contract-and-thresholds.md }
---

# What fits in 80 KiB?

[Commit Golf · 025](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/025/)

A Pareto reader may have a hard limit of 80 KiB, or **81,920 bytes**. This example keeps all accepted records within each track at or below that limit and asks for the smallest cycle count. It retains every tie.

| Pareto track | All accepted | At most 80 KiB | Fastest eligible IDs | Cycles | Proof bytes |
|---|---:|---:|---|---:|---:|
| [Base Pareto](../overview/pareto.md) | 453 | 331 | [c11398f2](../submissions/c11398f2.md) | 492,436,919 | 81,408 |
| [64→32 Pareto](../overview/64-32-pareto.md) | 118 | 111 | [f975c880](../submissions/f975c880.md) | 1,184,613,748 | 75,776 |
| [96→32 Pareto](../overview/96-32-pareto.md) | 122 | 116 | [8c865934](../submissions/8c865934.md) | 823,718,126 | 72,927 |

On Base Pareto, [6484af4b](../submissions/6484af4b.md) by `Baker272` reports 464,736,907 cycles and 152,288 bytes. At 80 KiB it no longer qualifies. [c11398f2](../submissions/c11398f2.md) by `yukonautominer` fits at 81,408 bytes, using 27,700,012 more cycles.


## Which budgets changed

On a single Pareto track, compare accepted proofs at or below your whole-byte limit. Select the lowest cycle count. Keep every tied ID. Each track has one contiguous range with a different fastest fit from 024. The choices at 81,920 bytes held on all three tracks.

| Pareto track | Inclusive limits in bytes | Number of limits | Fastest in 024 | Fastest in 025 | Cycles saved |
|---|---:|---:|---|---|---:|
| Base Pareto | 71,544–72,158 | 615 | GumbiiDigital · [0ba2c780](../submissions/0ba2c780.md) | newjordan · [1f55ed9c](../submissions/1f55ed9c.md) | 253 |
| 64→32 Pareto | 66,736–71,679 | 4,944 | rajdeep-singha · [65e2f90b](../submissions/65e2f90b.md) | newjordan · [c7bd8776](../submissions/c7bd8776.md) | 2,049 |
| 96→32 Pareto | 69,353–72,926 | 3,574 | GumbiiDigital · [9a45115a](../submissions/9a45115a.md) | newjordan · [d3d47330](../submissions/d3d47330.md) | 509 |

At **69,353 bytes on 96→32**, newjordan · [d3d47330](../submissions/d3d47330.md) used 836,072,557 cycles. That improves on GumbiiDigital · [9a45115a](../submissions/9a45115a.md) by **509 cycles**. On Product, newjordan · [9b1d8fb0](../submissions/9b1d8fb0.md) improves by just one cycle because its predecessor Rhossss · [b90a1424](../submissions/b90a1424.md) was already 508 cycles faster than the previous Pareto choice. [Compare the measured pairs](score-history.md#seven-pairs-and-fourteen-records).

### Check the endpoints

The first four rows per track bracket the changed range. The fifth is the 80 KiB control. Each link selects the recorded submission and sets the limit in the reader.

| Pareto track | Try this byte limit | Fastest eligible filing | Proof bytes | Cycles |
|---|---:|---|---:|---:|
| Base Pareto | [71,543](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/025/#id=2ea797fe-58df-4074-aeb7-db9b24de5702&bytes=71543) | Baker272 · [2ea797fe](../submissions/2ea797fe.md) | 71,424 | 598,074,524 |
| Base Pareto | [71,544](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/025/#id=1f55ed9c-9731-4cf4-9aa9-f4115045a384&bytes=71544) | newjordan · [1f55ed9c](../submissions/1f55ed9c.md) | 71,544 | 504,134,918 |
| Base Pareto | [72,158](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/025/#id=1f55ed9c-9731-4cf4-9aa9-f4115045a384&bytes=72158) | newjordan · [1f55ed9c](../submissions/1f55ed9c.md) | 71,544 | 504,134,918 |
| Base Pareto | [72,159](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/025/#id=1efade92-a1a8-47f0-acda-37d7b71ac09b&bytes=72159) | GumbiiDigital · [1efade92](../submissions/1efade92.md) | 72,159 | 503,007,330 |
| Base Pareto | [81,920](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/025/#id=c11398f2-7943-46ae-b57d-76b98c0983f9&bytes=81920) | yukonautominer · [c11398f2](../submissions/c11398f2.md) | 81,408 | 492,436,919 |
| 64→32 Pareto | [66,735](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/025/#id=cace302d-e895-44bd-b575-01419f326aa4&bytes=66735) | Baker272 · [cace302d](../submissions/cace302d.md) | 66,480 | 1,204,226,371 |
| 64→32 Pareto | [66,736](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/025/#id=c7bd8776-60ed-43a6-bee0-70b3a8aaea19&bytes=66736) | newjordan · [c7bd8776](../submissions/c7bd8776.md) | 66,736 | 1,195,721,432 |
| 64→32 Pareto | [71,679](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/025/#id=c7bd8776-60ed-43a6-bee0-70b3a8aaea19&bytes=71679) | newjordan · [c7bd8776](../submissions/c7bd8776.md) | 66,736 | 1,195,721,432 |
| 64→32 Pareto | [71,680](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/025/#id=754d973d-274d-48bb-9f7a-eb58bb82244f&bytes=71680) | Baker272 · [754d973d](../submissions/754d973d.md) | 71,680 | 1,184,616,701 |
| 64→32 Pareto | [81,920](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/025/#id=f975c880-f102-46dc-aa12-e1354b1d0b54&bytes=81920) | Baker272 · [f975c880](../submissions/f975c880.md) | 75,776 | 1,184,613,748 |
| 96→32 Pareto | [69,352](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/025/#id=d675700d-9749-4757-8fd1-5f540624cd93&bytes=69352) | newjordan · [d675700d](../submissions/d675700d.md) | 69,305 | 837,733,183 |
| 96→32 Pareto | [69,353](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/025/#id=d3d47330-94b9-4fa4-8df6-b27fb5b9b2fd&bytes=69353) | newjordan · [d3d47330](../submissions/d3d47330.md) | 69,353 | 836,072,557 |
| 96→32 Pareto | [72,926](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/025/#id=d3d47330-94b9-4fa4-8df6-b27fb5b9b2fd&bytes=72926) | newjordan · [d3d47330](../submissions/d3d47330.md) | 69,353 | 836,072,557 |
| 96→32 Pareto | [72,927](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/025/#id=8c865934-4145-4c56-9853-d5eb4584ec52&bytes=72927) | piyushjha0409 · [8c865934](../submissions/8c865934.md) | 72,927 | 823,718,126 |
| 96→32 Pareto | [81,920](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/025/#id=8c865934-4145-4c56-9853-d5eb4584ec52&bytes=81920) | piyushjha0409 · [8c865934](../submissions/8c865934.md) | 72,927 | 823,718,126 |


### Repeat the comparison

Use the accepted rows of [the records](../data/records.json) and [the previous records](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-024/data/records.json). For each Pareto track, sort the union of proof sizes. At each size take the set of fastest fitting IDs in each edition. That set stays fixed until the next distinct size. Check the first eligible size and the final interval too. Merge adjacent changes with identical old and new sets. The counts refer to distinct byte limits.

## Reader corrections for 001 and 002

In 001, `bytes=81,920` could silently select the unrestricted Base Pareto answer. A pasted 13-digit value could also be truncated. In 002 a hand-edited key such as `BYTES=0` could still show an unrestricted comparison. In 025 these inputs suppress the budget result and share link. Use lowercase `bytes` once with 1 to 12 digits and no separators. [Check the intended 80 KiB result](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/025/#id=c11398f2-7943-46ae-b57d-76b98c0983f9&bytes=81920). To remove the cap, omit the key or clear the field.

## How to repeat it

Choose one track and a byte budget. Filter eligible accepted IDs. Minimize cycles within that set and list all rows matching the minimum. For a full tradeoff curve retain every pair that no other eligible pair dominates. A byte cap alone is monotone, so any point that dominates a fitting point also fits. An eligibility rule about source or origin can remove a dominating record, which is why the reader starts from all accepted rows.

For a budget below the smallest recorded proof, the correct answer is “no observed fit”. The data do not establish a minimum possible proof size. [The skyline operation](../papers/skyline2001.md) explains why dropping a single dimension changes the question. [Reproduce the query](../overview/02-reproduce.md).

---
id: proof-budget
title: "What fits in 80 KiB?"
role: concept
status: verified
cites: [skyline2001]
submissions: [c11398f2-7943-46ae-b57d-76b98c0983f9, cf889e24-2279-4bc8-9744-ae52b37f49f5, 8c865934-4145-4c56-9853-d5eb4584ec52, 0bd01f9a-e0c4-4c37-b37d-7f3512f9d865, 306d9934-0bde-4a74-851b-120f3da518c0, 09a38554-3324-4024-b686-a750c3e95313, 718261f2-ec44-4c27-b854-6b7489393f91]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: overview/00-contract-and-thresholds.md }
---

# What fits in 80 KiB?

[Commit Golf · 006](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/006/)

A Pareto reader may have a hard limit of 80 KiB, or **81,920 bytes**. This example keeps all accepted records within each track at or below that limit and asks for the smallest cycle count. It retains every tie.

| Pareto track | All accepted | At most 80 KiB | Fastest eligible IDs | Cycles | Proof bytes |
|---|---:|---:|---|---:|---:|
| [Base Pareto](../overview/pareto.md) | 434 | 313 | [c11398f2](../submissions/c11398f2.md) | 492,436,919 | 81,408 |
| [64→32 Pareto](../overview/64-32-pareto.md) | 72 | 66 | [cf889e24](../submissions/cf889e24.md) | 1,184,658,798 | 75,776 |
| [96→32 Pareto](../overview/96-32-pareto.md) | 88 | 83 | [8c865934](../submissions/8c865934.md) | 823,718,126 | 72,927 |

On Base Pareto, [0bd01f9a](../submissions/0bd01f9a.md) by `yukonautominer` reports 464,736,910 cycles and 152,288 bytes. At 80 KiB it no longer qualifies. [c11398f2](../submissions/c11398f2.md) by `yukonautominer` fits at 81,408 bytes, using 27,700,009 more cycles.


## Which budgets changed

**None on Pareto.** All three Pareto tracks kept the same records as [005](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-005/data/records.json). Even where both tracks price a permutation at eight cycles, the new [718261f2](../submissions/718261f2.md) from Michalux666 on Base Product cannot enter the Base Pareto table. Filter accepted entries by track before applying the byte limit.

| Maximum proof bytes | Base Pareto entry | Actual bytes | Recorded cycles |
|---|---|---:|---:|
| [72,158](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/006/#id=306d9934-0bde-4a74-851b-120f3da518c0&bytes=72158) | yukonautominer · [306d9934](../submissions/306d9934.md) | 71,904 | 505,217,919 |
| [72,159](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/006/#id=09a38554-3324-4024-b686-a750c3e95313&bytes=72159) | newjordan · [09a38554](../submissions/09a38554.md) | 72,159 | 503,049,842 |
| [72,160](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/006/#id=09a38554-3324-4024-b686-a750c3e95313&bytes=72160) | newjordan · [09a38554](../submissions/09a38554.md) | 72,159 | 503,049,842 |

Raising the budget by one byte at 72,158 changes the fastest fit. The proofs themselves differ by 255 bytes. The change saves 2,168,077 recorded cycles. The next byte changes nothing here. Compare the [strict Product test](score-history.md#one-fewer-commit-cycle) at those same sizes.


## Reader corrections for 001 and 002

In 001, `bytes=81,920` could silently select the unrestricted Base Pareto answer. A pasted 13-digit value could also be truncated. In 002 a hand-edited key such as `BYTES=0` could still show an unrestricted comparison. In 006 these inputs suppress the budget result and the share link. Use lowercase `bytes` once with 1 to 12 digits and no separators. [Check the intended 80 KiB result](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/006/#id=c11398f2-7943-46ae-b57d-76b98c0983f9&bytes=81920). To remove the cap, omit the key or clear the field.

## How to repeat it

Choose one track and a byte budget. Filter eligible accepted IDs. Minimize cycles within that set and list all rows matching the minimum. For a full tradeoff curve retain every pair that no other eligible pair dominates. A byte cap alone is monotone, so any point that dominates a fitting point also fits. An eligibility rule about source or origin can remove a dominating record, which is why the reader starts from all accepted rows.

For a budget below the smallest recorded proof, the correct answer is “no observed fit”. The data do not establish a minimum possible proof size. [The skyline operation](../papers/skyline2001.md) explains why dropping a single dimension changes the question. [Reproduce the query](../overview/02-reproduce.md).

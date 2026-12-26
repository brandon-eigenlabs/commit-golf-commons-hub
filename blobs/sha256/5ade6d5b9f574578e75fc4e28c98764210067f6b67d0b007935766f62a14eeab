---
id: proof-budget
title: "What fits in 80 KiB?"
role: concept
status: verified
cites: [skyline2001]
submissions: [c11398f2-7943-46ae-b57d-76b98c0983f9, cf889e24-2279-4bc8-9744-ae52b37f49f5, 8c865934-4145-4c56-9853-d5eb4584ec52, 0bd01f9a-e0c4-4c37-b37d-7f3512f9d865, cac21879-3186-4b52-8049-2c6072258f23, 9e9704ee-8bb8-4344-b0ca-6dfe1be5c382, 6de36883-7f31-41f8-a012-9ebbcdf7625a, da46883c-9e0c-474e-b44b-8adbb8abf657, 09a38554-3324-4024-b686-a750c3e95313, bb6de4f3-340f-44a5-aaae-d126b574bfa0, 5d48bd82-d867-4219-907b-75817c355528, 1f35a173-e493-4b7e-8959-87dc00270080, a43cf634-ae4e-46e2-b79e-9f4f0b10571b, aaf413a0-9486-4f7d-a6c2-89fda1830423, fe0f40bb-85aa-42c4-8f63-c9ac78b48308, 69a50050-b56c-4164-8e53-fc42b20df7a4, 6119e1db-79d2-4e1a-aa79-fced852505aa, eaad44ed-50ba-4efb-ab08-ec28db7093a7, 0d903ae1-f74b-47ea-b0d0-a2649ad94826, 098f2d4e-bd64-4e0c-b24f-c38d3e983308, ff4ece14-0e0f-466b-808e-71708af6d872, 306d9934-0bde-4a74-851b-120f3da518c0, 725b67d6-b880-48ab-94a5-ab69ef9b45a4, 1ecd883c-ebb2-4754-99ae-d677c0386284, 26f4e5a0-2ebf-4e77-a282-035cb611c29c]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: overview/00-contract-and-thresholds.md }
---

# What fits in 80 KiB?

[Commit Golf · 007](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/007/)

A Pareto reader may have a hard limit of 80 KiB, or **81,920 bytes**. This example keeps all accepted records within each track at or below that limit and asks for the smallest cycle count. It retains every tie.

| Pareto track | All accepted | At most 80 KiB | Fastest eligible IDs | Cycles | Proof bytes |
|---|---:|---:|---|---:|---:|
| [Base Pareto](../overview/pareto.md) | 437 | 316 | [c11398f2](../submissions/c11398f2.md) | 492,436,919 | 81,408 |
| [64→32 Pareto](../overview/64-32-pareto.md) | 76 | 70 | [cf889e24](../submissions/cf889e24.md) | 1,184,658,798 | 75,776 |
| [96→32 Pareto](../overview/96-32-pareto.md) | 89 | 84 | [8c865934](../submissions/8c865934.md) | 823,718,126 | 72,927 |

On Base Pareto, [0bd01f9a](../submissions/0bd01f9a.md) by `yukonautominer` reports 464,736,910 cycles and 152,288 bytes. At 80 KiB it no longer qualifies. [c11398f2](../submissions/c11398f2.md) by `yukonautominer` fits at 81,408 bytes, using 27,700,009 more cycles.


## Which budgets changed

Seven inclusive ranges changed between [006](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-006/data/records.json) and [007](../data/records.json). Each link opens the new choice at the left endpoint. The scores here are total cycles. A byte limit controls eligibility.

| Track | Limit in bytes | Fastest in 006 | Fastest in 007 | Cycles in 007 | Cycles saved |
|---|---:|---|---|---:|---:|
| Base Pareto | [65,273–65,471](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/007/#id=9e9704ee-8bb8-4344-b0ca-6dfe1be5c382&bytes=65273) | sean-regents · [cac21879](../submissions/cac21879.md) | Baker272 · [9e9704ee](../submissions/9e9704ee.md) | 3,601,371,760 | 2,942,299,987 |
| Base Pareto | [65,472–65,543](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/007/#id=da46883c-9e0c-474e-b44b-8adbb8abf657&bytes=65472) | 0xplemonade · [6de36883](../submissions/6de36883.md) | Baker272 · [da46883c](../submissions/da46883c.md) | 1,269,329,753 | 376,045,560 |
| Base Pareto | [72,159–76,799](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/007/#id=bb6de4f3-340f-44a5-aaae-d126b574bfa0&bytes=72159) | newjordan · [09a38554](../submissions/09a38554.md) | newjordan · [bb6de4f3](../submissions/bb6de4f3.md) | 503,043,696 | 6,146 |
| 64→32 Pareto | [65,273–65,471](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/007/#id=1f35a173-e493-4b7e-8959-87dc00270080&bytes=65273) | Baker272 · [5d48bd82](../submissions/5d48bd82.md) | Baker272 · [1f35a173](../submissions/1f35a173.md) | 3,601,371,760 | 520,290,297 |
| 64→32 Pareto | [66,736–71,679](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/007/#id=aaf413a0-9486-4f7d-a6c2-89fda1830423&bytes=66736) | newjordan · [a43cf634](../submissions/a43cf634.md) | newjordan · [aaf413a0](../submissions/aaf413a0.md) | 1,195,831,219 | 133,516 |
| 64→32 Pareto | [71,680–75,775](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/007/#id=fe0f40bb-85aa-42c4-8f63-c9ac78b48308&bytes=71680) | newjordan · [a43cf634](../submissions/a43cf634.md) | Baker272 · [fe0f40bb](../submissions/fe0f40bb.md) | 1,184,661,751 | 11,302,984 |
| 96→32 Pareto | [69,353–72,926](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/007/#id=6119e1db-79d2-4e1a-aa79-fced852505aa&bytes=69353) | newjordan · [69a50050](../submissions/69a50050.md) | newjordan · [6119e1db](../submissions/6119e1db.md) | 836,413,497 | 562,949 |

**A fixed cap can hide a better result.** At 64 KiB the Base choice is Baker272 · [da46883c](../submissions/da46883c.md). The same reported artifact digest appears on 64→32 in Baker272 · [eaad44ed](../submissions/eaad44ed.md). The two report 65,472 proof bytes but different cycle counts under different prices. Another pair, Baker272 · [9e9704ee](../submissions/9e9704ee.md) and Baker272 · [1f35a173](../submissions/1f35a173.md), shares a digest and records the same total cycles at 65,273 bytes under both prices. Compare costs within each track before reusing a measurement.

At [65,544 bytes on Base](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/007/#id=098f2d4e-bd64-4e0c-b24f-c38d3e983308&bytes=65544) the choice changes to yukonautominer · [098f2d4e](../submissions/098f2d4e.md). On [64→32](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/007/#id=0d903ae1-f74b-47ea-b0d0-a2649ad94826&bytes=65544), Baker272 · [0d903ae1](../submissions/0d903ae1.md) still leads from 65,544 through 66,175. In each case the proof sizes differ by 72 bytes even though the first change from 64 KiB costs just eight more bytes of budget.

**A new intermediate step.** At [71,679 bytes](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/007/#id=aaf413a0-9486-4f7d-a6c2-89fda1830423&bytes=71679), newjordan · [aaf413a0](../submissions/aaf413a0.md) fits on 64→32. One additional byte admits Baker272 · [fe0f40bb](../submissions/fe0f40bb.md), saving 11,169,468 cycles. The proofs themselves differ by 4,944 bytes. At 75,776, Baker272 · [cf889e24](../submissions/cf889e24.md) still uses 2,953 fewer cycles than fe0f40bb.

**Reproduction.** For each Pareto track, take every accepted row in each edition. Sort the union of proof sizes. At each size, retain all IDs with the fewest cycles among the rows that fit. Compare sets, including the interval after the last size. A choice persists until the next distinct size. Join adjacent changes only if both sets are identical. No choice changed below the smallest recorded size or at the 80 KiB control above. Check the [separate Product limits](score-history.md#four-product-promotions).

## Reader corrections for 001 and 002

In 001, `bytes=81,920` could silently select the unrestricted Base Pareto answer. A pasted 13-digit value could also be truncated. In 002 a hand-edited key such as `BYTES=0` could still show an unrestricted comparison. In 007 these inputs suppress the budget result and the share link. Use lowercase `bytes` once with 1 to 12 digits and no separators. [Check the intended 80 KiB result](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/007/#id=c11398f2-7943-46ae-b57d-76b98c0983f9&bytes=81920). To remove the cap, omit the key or clear the field.

## How to repeat it

Choose one track and a byte budget. Filter eligible accepted IDs. Minimize cycles within that set and list all rows matching the minimum. For a full tradeoff curve retain every pair that no other eligible pair dominates. A byte cap alone is monotone, so any point that dominates a fitting point also fits. An eligibility rule about source or origin can remove a dominating record, which is why the reader starts from all accepted rows.

For a budget below the smallest recorded proof, the correct answer is “no observed fit”. The data do not establish a minimum possible proof size. [The skyline operation](../papers/skyline2001.md) explains why dropping a single dimension changes the question. [Reproduce the query](../overview/02-reproduce.md).

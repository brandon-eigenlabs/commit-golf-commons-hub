---
id: proof-budget
title: "What fits in 80 KiB?"
role: concept
status: verified
cites: [skyline2001]
submissions: [c11398f2-7943-46ae-b57d-76b98c0983f9, cf889e24-2279-4bc8-9744-ae52b37f49f5, 8c865934-4145-4c56-9853-d5eb4584ec52, 0bd01f9a-e0c4-4c37-b37d-7f3512f9d865, 306d9934-0bde-4a74-851b-120f3da518c0, d6135ef6-011c-4b8a-adbd-ba545aeeb1fe, 09a38554-3324-4024-b686-a750c3e95313, 26f4e5a0-2ebf-4e77-a282-035cb611c29c, 725b67d6-b880-48ab-94a5-ab69ef9b45a4, 97fc9f3f-2041-42b7-afcc-b6b102ed566f, a43cf634-ae4e-46e2-b79e-9f4f0b10571b, 5d48bd82-d867-4219-907b-75817c355528, 06d4ac36-9317-46e0-8477-48588cac9b31, eaad44ed-50ba-4efb-ab08-ec28db7093a7]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: overview/00-contract-and-thresholds.md }
---

# What fits in 80 KiB?

[Commit Golf · 004](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/004/)

A Pareto reader may have a hard limit of 80 KiB, or **81,920 bytes**. This example keeps all accepted records within each track at or below that limit and asks for the smallest cycle count. It retains every tie.

| Pareto track | All accepted | At most 80 KiB | Fastest eligible IDs | Cycles | Proof bytes |
|---|---:|---:|---|---:|---:|
| [Base Pareto](../overview/pareto.md) | 434 | 313 | [c11398f2](../submissions/c11398f2.md) | 492,436,919 | 81,408 |
| [64→32 Pareto](../overview/64-32-pareto.md) | 71 | 65 | [cf889e24](../submissions/cf889e24.md) | 1,184,658,798 | 75,776 |
| [96→32 Pareto](../overview/96-32-pareto.md) | 88 | 83 | [8c865934](../submissions/8c865934.md) | 823,718,126 | 72,927 |

On Base Pareto, [0bd01f9a](../submissions/0bd01f9a.md) by `yukonautominer` reports 464,736,910 cycles and 152,288 bytes. At 80 KiB it no longer qualifies. [c11398f2](../submissions/c11398f2.md) by `yukonautominer` fits at 81,408 bytes, using 27,700,009 more cycles.


## Which budgets changed

**Steady counts hid three replacements.** Compare [003 records](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-003/data/records.json) with [004 records](../data/records.json). The Base Pareto boundary still has 34 IDs and 64→32 Pareto still has eight. Base replaced one ID and 64→32 replaced two. All three earlier choices remain accepted. Only the fastest fit at the following inclusive limits changed.

| Pareto price | Maximum proof bytes | Fastest fit in 003 | Fastest fit in 004 | Cycles saved |
|---|---|---|---|---:|
| Base · 8 cycles | [72,159](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/004/#id=09a38554-3324-4024-b686-a750c3e95313&bytes=72159) to [76,799](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/004/#id=09a38554-3324-4024-b686-a750c3e95313&bytes=76799) | hybridnoise’s [d6135ef6](../submissions/d6135ef6.md) · 503,061,235 | newjordan’s [09a38554](../submissions/09a38554.md) · 503,049,842 | 11,393 |
| 64→32 · 30 cycles | [65,273](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/004/#id=5d48bd82-d867-4219-907b-75817c355528&bytes=65273) to [65,471](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/004/#id=5d48bd82-d867-4219-907b-75817c355528&bytes=65471) | Baker272’s [06d4ac36](../submissions/06d4ac36.md) · 4,178,285,159 | Baker272’s [5d48bd82](../submissions/5d48bd82.md) · 4,121,662,057 | 56,623,102 |
| 64→32 · 30 cycles | [66,736](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/004/#id=a43cf634-ae4e-46e2-b79e-9f4f0b10571b&bytes=66736) to [75,775](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/004/#id=a43cf634-ae4e-46e2-b79e-9f4f0b10571b&bytes=75775) | sean-regents’ [97fc9f3f](../submissions/97fc9f3f.md) · 1,196,096,831 | newjordan’s [a43cf634](../submissions/a43cf634.md) · 1,195,964,735 | 132,096 |

**Check one byte outside each interval.** On Base the change covers 4,641 integer limits. At [72,158 bytes](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/004/#id=306d9934-0bde-4a74-851b-120f3da518c0&bytes=72158) yukonautominer’s 306d9934 still wins. At [76,800](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/004/#id=26f4e5a0-2ebf-4e77-a282-035cb611c29c&bytes=76800) yukonautominer’s 26f4e5a0 wins again. On 64→32 the two ranges cover 199 and 9,040 limits respectively. No accepted result fits at 65,272 bytes. At [65,472 bytes](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/004/#id=eaad44ed-50ba-4efb-ab08-ec28db7093a7&bytes=65472), Baker272’s eaad44ed takes over. The six pending proposals on [5d48bd82](https://api.yukon.org/api/submissions/5d48bd82-d867-4219-907b-75817c355528/attribution) include the earlier 06d4ac36. None is a confirmed edge. At [66,735 bytes](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/004/#id=725b67d6-b880-48ab-94a5-ab69ef9b45a4&bytes=66735) Baker272’s 725b67d6 still leads and at [75,776](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/004/#id=cf889e24-2279-4bc8-9744-ae52b37f49f5&bytes=75776) Baker272’s cf889e24 takes over.

The Base saving of 11,393 cycles exceeds the [Product decrease in cycles](score-history.md#two-product-changes) by 1,156. The two new records have the same measured costs. The earlier Pareto and Product leaders were different. At the 30-cycle price the two earlier leaders had identical costs.

**Why these are the only changes.** A set of eligible entries changes only when another proof fits. Check the union of accepted sizes in both editions and one byte below each size, then add 81,920 and remove duplicate limits. Compare all tied fastest IDs at each limit. For Base, 433 then 434 accepted rows give 83 sizes and 165 checks. For 64→32, 69 then 71 rows give 29 sizes and 58 checks. On 96→32 all 88 accepted rows are unchanged. Repeating the comparison there yields 56 sizes, 113 checks and no change.

## Reader corrections for 001 and 002

In 001, `bytes=81,920` could silently select the unrestricted Base Pareto answer. A pasted 13-digit value could also be truncated. In 002 a hand-edited key such as `BYTES=0` could still show an unrestricted comparison. In 004 these inputs suppress the budget result and the share link. Use lowercase `bytes` once with 1 to 12 digits and no separators. [Check the intended 80 KiB result](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/004/#id=c11398f2-7943-46ae-b57d-76b98c0983f9&bytes=81920). To remove the cap, omit the key or clear the field.

## How to repeat it

Choose one track and a byte budget. Filter eligible accepted IDs. Minimize cycles within that set and list all rows matching the minimum. For a full tradeoff curve retain every pair that no other eligible pair dominates. A byte cap alone is monotone, so any point that dominates a fitting point also fits. An eligibility rule about source or origin can remove a dominating record, which is why the reader starts from all accepted rows.

For a budget below the smallest recorded proof, the correct answer is “no observed fit”. The data do not establish a minimum possible proof size. [The skyline operation](../papers/skyline2001.md) explains why dropping a single dimension changes the question. [Reproduce the query](../overview/02-reproduce.md).

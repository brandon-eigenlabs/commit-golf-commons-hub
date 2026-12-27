---
id: proof-budget
title: "What fits in 80 KiB?"
role: concept
status: verified
cites: [skyline2001]
submissions: [c11398f2-7943-46ae-b57d-76b98c0983f9, cf889e24-2279-4bc8-9744-ae52b37f49f5, 8c865934-4145-4c56-9853-d5eb4584ec52, 0bd01f9a-e0c4-4c37-b37d-7f3512f9d865, 980a684d-4747-4ead-84ce-6d9b5e00cc92, 9e9704ee-8bb8-4344-b0ca-6dfe1be5c382, 3dcb2e50-7873-4a72-964a-505cbf7d1ea2, 538580d0-2640-49c6-a771-866357a23312, 306d9934-0bde-4a74-851b-120f3da518c0, bb6de4f3-340f-44a5-aaae-d126b574bfa0, 86f3faa5-83a5-4c2d-a863-1de466a23f6c, 4a71bd4e-7f16-4fd1-9098-6d5d74120419, 1f35a173-e493-4b7e-8959-87dc00270080, bed51ca1-04b2-485a-b89e-ed4a638f8873, b6a76920-849c-4270-851e-83d859d18797, d2eb2d8e-817c-4f2f-98d9-5217002c8299, 61bd57ed-910d-436f-adf6-3a6b39111c63, dd7420b9-ce4b-4934-9bde-b5354da5ee81, 725b67d6-b880-48ab-94a5-ab69ef9b45a4, aaf413a0-9486-4f7d-a6c2-89fda1830423, 4a812501-577e-49de-89ee-9212440ecf06, 605fdbb5-4b52-453c-adbf-3749451ba48c, 5f0b740f-1103-47ff-92e0-22830d284d6c, 1ecd883c-ebb2-4754-99ae-d677c0386284, fc2cdaf7-3ffb-4b8e-8f21-3440d4dbab4e, d675700d-9749-4757-8fd1-5f540624cd93, 6119e1db-79d2-4e1a-aa79-fced852505aa, c6e0dd66-faf9-4e62-8a6a-e821085c914e, da46883c-9e0c-474e-b44b-8adbb8abf657, eaad44ed-50ba-4efb-ab08-ec28db7093a7, 26f4e5a0-2ebf-4e77-a282-035cb611c29c, fe0f40bb-85aa-42c4-8f63-c9ac78b48308, fea7fd8f-7c79-422d-9529-d3fb4bbe1b4c]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: overview/00-contract-and-thresholds.md }
---

# What fits in 80 KiB?

[Commit Golf · 008](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/008/)

A Pareto reader may have a hard limit of 80 KiB, or **81,920 bytes**. This example keeps all accepted records within each track at or below that limit and asks for the smallest cycle count. It retains every tie.

| Pareto track | All accepted | At most 80 KiB | Fastest eligible IDs | Cycles | Proof bytes |
|---|---:|---:|---|---:|---:|
| [Base Pareto](../overview/pareto.md) | 441 | 320 | [c11398f2](../submissions/c11398f2.md) | 492,436,919 | 81,408 |
| [64→32 Pareto](../overview/64-32-pareto.md) | 82 | 76 | [cf889e24](../submissions/cf889e24.md) | 1,184,658,798 | 75,776 |
| [96→32 Pareto](../overview/96-32-pareto.md) | 95 | 90 | [8c865934](../submissions/8c865934.md) | 823,718,126 | 72,927 |

On Base Pareto, [0bd01f9a](../submissions/0bd01f9a.md) by `yukonautominer` reports 464,736,910 cycles and 152,288 bytes. At 80 KiB it no longer qualifies. [c11398f2](../submissions/c11398f2.md) by `yukonautominer` fits at 81,408 bytes, using 27,700,009 more cycles.


## Which budgets changed

These 18 inclusive ranges compare [007](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-007/data/records.json) with [008](../data/records.json). Filter by proof size first and keep **every** eligible ID with the fewest cycles. The table splits a range whenever either edition’s winning set changes. Each link opens the new choice at the left endpoint, showing the smaller proof first if cycle counts tie.

| Track | Limit in bytes | Fastest in 007 | Fastest in 008 | Cycles in 008 | Cycles saved |
|---|---:|---|---|---:|---:|
| Base Pareto | [65,267–65,272](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/008/#id=980a684d-4747-4ead-84ce-6d9b5e00cc92&bytes=65267) | No fit | Baker272 · [980a684d](../submissions/980a684d.md) | 3,601,371,760 | — |
| Base Pareto | [65,273–65,471](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/008/#id=980a684d-4747-4ead-84ce-6d9b5e00cc92&bytes=65273) | Baker272 · [9e9704ee](../submissions/9e9704ee.md) | Baker272 · [980a684d](../submissions/980a684d.md) and Baker272 · [9e9704ee](../submissions/9e9704ee.md) | 3,601,371,760 | 0 |
| Base Pareto | [71,903](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/008/#id=538580d0-2640-49c6-a771-866357a23312&bytes=71903) | yukonautominer · [3dcb2e50](../submissions/3dcb2e50.md) | newjordan · [538580d0](../submissions/538580d0.md) | 505,151,677 | 92,923,103 |
| Base Pareto | [71,904–72,158](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/008/#id=538580d0-2640-49c6-a771-866357a23312&bytes=71904) | yukonautominer · [306d9934](../submissions/306d9934.md) | newjordan · [538580d0](../submissions/538580d0.md) | 505,151,677 | 66,242 |
| Base Pareto | [72,159–76,799](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/008/#id=86f3faa5-83a5-4c2d-a863-1de466a23f6c&bytes=72159) | newjordan · [bb6de4f3](../submissions/bb6de4f3.md) | newjordan · [86f3faa5](../submissions/86f3faa5.md) | 503,034,869 | 8,827 |
| 64→32 Pareto | [65,267–65,272](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/008/#id=4a71bd4e-7f16-4fd1-9098-6d5d74120419&bytes=65267) | No fit | Baker272 · [4a71bd4e](../submissions/4a71bd4e.md) | 3,601,371,760 | — |
| 64→32 Pareto | [65,273–65,471](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/008/#id=4a71bd4e-7f16-4fd1-9098-6d5d74120419&bytes=65273) | Baker272 · [1f35a173](../submissions/1f35a173.md) | Baker272 · [1f35a173](../submissions/1f35a173.md) and Baker272 · [4a71bd4e](../submissions/4a71bd4e.md) | 3,601,371,760 | 0 |
| 64→32 Pareto | [66,288–66,383](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/008/#id=b6a76920-849c-4270-851e-83d859d18797&bytes=66288) | Baker272 · [bed51ca1](../submissions/bed51ca1.md) | newjordan · [b6a76920](../submissions/b6a76920.md) | 1,221,470,539 | 16,448,029 |
| 64→32 Pareto | [66,384–66,479](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/008/#id=d2eb2d8e-817c-4f2f-98d9-5217002c8299&bytes=66384) | Baker272 · [bed51ca1](../submissions/bed51ca1.md) | newjordan · [d2eb2d8e](../submissions/d2eb2d8e.md) | 1,211,573,511 | 26,345,057 |
| 64→32 Pareto | [66,480–66,559](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/008/#id=61bd57ed-910d-436f-adf6-3a6b39111c63&bytes=66480) | Baker272 · [bed51ca1](../submissions/bed51ca1.md) | newjordan · [61bd57ed](../submissions/61bd57ed.md) | 1,204,227,395 | 33,691,173 |
| 64→32 Pareto | [66,560–66,623](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/008/#id=61bd57ed-910d-436f-adf6-3a6b39111c63&bytes=66560) | Baker272 · [dd7420b9](../submissions/dd7420b9.md) | newjordan · [61bd57ed](../submissions/61bd57ed.md) | 1,204,227,395 | 9,559,189 |
| 64→32 Pareto | [66,624–66,735](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/008/#id=61bd57ed-910d-436f-adf6-3a6b39111c63&bytes=66624) | Baker272 · [725b67d6](../submissions/725b67d6.md) | newjordan · [61bd57ed](../submissions/61bd57ed.md) | 1,204,227,395 | 8,784,658 |
| 64→32 Pareto | [66,736–71,679](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/008/#id=4a812501-577e-49de-89ee-9212440ecf06&bytes=66736) | newjordan · [aaf413a0](../submissions/aaf413a0.md) | newjordan · [4a812501](../submissions/4a812501.md) | 1,195,731,902 | 99,317 |
| 96→32 Pareto | [69,065–69,119](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/008/#id=5f0b740f-1103-47ff-92e0-22830d284d6c&bytes=69065) | yukonautominer · [605fdbb5](../submissions/605fdbb5.md) | newjordan · [5f0b740f](../submissions/5f0b740f.md) | 853,785,709 | 49,344,340 |
| 96→32 Pareto | [69,120–69,192](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/008/#id=5f0b740f-1103-47ff-92e0-22830d284d6c&bytes=69120) | yukonautominer · [1ecd883c](../submissions/1ecd883c.md) | newjordan · [5f0b740f](../submissions/5f0b740f.md) | 853,785,709 | 49,082,292 |
| 96→32 Pareto | [69,193–69,304](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/008/#id=fc2cdaf7-3ffb-4b8e-8f21-3440d4dbab4e&bytes=69193) | yukonautominer · [1ecd883c](../submissions/1ecd883c.md) | newjordan · [fc2cdaf7](../submissions/fc2cdaf7.md) | 843,294,327 | 59,573,674 |
| 96→32 Pareto | [69,305–69,352](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/008/#id=d675700d-9749-4757-8fd1-5f540624cd93&bytes=69305) | yukonautominer · [1ecd883c](../submissions/1ecd883c.md) | newjordan · [d675700d](../submissions/d675700d.md) | 837,733,183 | 65,134,818 |
| 96→32 Pareto | [69,353–72,926](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/008/#id=c6e0dd66-faf9-4e62-8a6a-e821085c914e&bytes=69353) | newjordan · [6119e1db](../submissions/6119e1db.md) | newjordan · [c6e0dd66](../submissions/c6e0dd66.md) | 836,118,802 | 294,695 |

**A tie under a cap can include a dominated result.** Baker272’s Baker272 · [980a684d](../submissions/980a684d.md) on Base and Baker272 · [4a71bd4e](../submissions/4a71bd4e.md) on 64→32 each use 65,267 bytes and 3,601,371,760 cycles. They share a reported digest. On each track a prior result uses six more bytes at equal cycles. It leaves the Pareto boundary, yet still ties for fewest cycles from 65,273 through 65,471. At 65,472, Baker272 · [da46883c](../submissions/da46883c.md) takes over on [Base](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/008/#id=da46883c-9e0c-474e-b44b-8adbb8abf657&bytes=65472) and Baker272 · [eaad44ed](../submissions/eaad44ed.md) on [64→32](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/008/#id=eaad44ed-50ba-4efb-ab08-ec28db7093a7&bytes=65472). The minimum on 96→32 remains 65,273 bytes, with sean-regents · [fea7fd8f](../submissions/fea7fd8f.md).

**One byte and a different comparison.** At 71,903 on Base, newjordan · [538580d0](../submissions/538580d0.md) saves 92,923,103 cycles against the old choice. At 71,904 the same new result saves only 66,242 cycles. The previous choice changed at that byte.

At the top of the changed ranges the previous winners still take over. Check yukonautominer · [26f4e5a0](../submissions/26f4e5a0.md) at 76,800 bytes on Base, Baker272 · [fe0f40bb](../submissions/fe0f40bb.md) at 71,680 on 64→32 and piyushjha0409 · [8c865934](../submissions/8c865934.md) at 72,927 on 96→32. All three choices at 81,920 bytes stayed the same.


## Reader corrections for 001 and 002

In 001, `bytes=81,920` could silently select the unrestricted Base Pareto answer. A pasted 13-digit value could also be truncated. In 002 a hand-edited key such as `BYTES=0` could still show an unrestricted comparison. In 008 these inputs suppress the budget result and the share link. Use lowercase `bytes` once with 1 to 12 digits and no separators. [Check the intended 80 KiB result](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/008/#id=c11398f2-7943-46ae-b57d-76b98c0983f9&bytes=81920). To remove the cap, omit the key or clear the field.

## How to repeat it

Choose one track and a byte budget. Filter eligible accepted IDs. Minimize cycles within that set and list all rows matching the minimum. For a full tradeoff curve retain every pair that no other eligible pair dominates. A byte cap alone is monotone, so any point that dominates a fitting point also fits. An eligibility rule about source or origin can remove a dominating record, which is why the reader starts from all accepted rows.

For a budget below the smallest recorded proof, the correct answer is “no observed fit”. The data do not establish a minimum possible proof size. [The skyline operation](../papers/skyline2001.md) explains why dropping a single dimension changes the question. [Reproduce the query](../overview/02-reproduce.md).

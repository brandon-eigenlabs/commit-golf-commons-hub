---
id: proof-budget
title: "What fits in 80 KiB?"
role: concept
status: verified
cites: [skyline2001]
submissions: [c11398f2-7943-46ae-b57d-76b98c0983f9, cf889e24-2279-4bc8-9744-ae52b37f49f5, 8c865934-4145-4c56-9853-d5eb4584ec52, 0bd01f9a-e0c4-4c37-b37d-7f3512f9d865, eaad44ed-50ba-4efb-ab08-ec28db7093a7, 3ce6328a-4c24-4d34-b859-885ddf5a3a6a, 0d903ae1-f74b-47ea-b0d0-a2649ad94826, bed51ca1-04b2-485a-b89e-ed4a638f8873]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: overview/00-contract-and-thresholds.md }
---

# What fits in 80 KiB?

[Commit Golf · 005](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/005/)

A Pareto reader may have a hard limit of 80 KiB, or **81,920 bytes**. This example keeps all accepted records within each track at or below that limit and asks for the smallest cycle count. It retains every tie.

| Pareto track | All accepted | At most 80 KiB | Fastest eligible IDs | Cycles | Proof bytes |
|---|---:|---:|---|---:|---:|
| [Base Pareto](../overview/pareto.md) | 434 | 313 | [c11398f2](../submissions/c11398f2.md) | 492,436,919 | 81,408 |
| [64→32 Pareto](../overview/64-32-pareto.md) | 72 | 66 | [cf889e24](../submissions/cf889e24.md) | 1,184,658,798 | 75,776 |
| [96→32 Pareto](../overview/96-32-pareto.md) | 88 | 83 | [8c865934](../submissions/8c865934.md) | 823,718,126 | 72,927 |

On Base Pareto, [0bd01f9a](../submissions/0bd01f9a.md) by `yukonautominer` reports 464,736,910 cycles and 152,288 bytes. At 80 KiB it no longer qualifies. [c11398f2](../submissions/c11398f2.md) by `yukonautominer` fits at 81,408 bytes, using 27,700,009 more cycles.


## Which budgets changed

**Eight boundary IDs in each edition, one replacement.** On 64→32 Pareto at 30 cycles per permutation, compare [004](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-004/data/records.json) with [005](../data/records.json). Baker272’s [0d903ae1](../submissions/0d903ae1.md) improves on 0xplemonade’s [3ce6328a](../submissions/3ce6328a.md) at the same size of **65,544 bytes**. Opening cycles stayed at 205,844. Commit cycles fell from 1,489,523,308 to 1,387,102,824. That also lowers the total by 102,420,484 cycles. Both remain accepted.

| Maximum proof bytes | Fastest in 004 | Fastest in 005 | Prover cycles in 005 |
|---|---|---|---:|
| [65,536](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/005/#id=eaad44ed-50ba-4efb-ab08-ec28db7093a7&bytes=65536) and [65,543](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/005/#id=eaad44ed-50ba-4efb-ab08-ec28db7093a7&bytes=65543) | Baker272 · eaad44ed | Baker272 · eaad44ed | 2,041,082,713 |
| [65,544](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/005/#id=0d903ae1-f74b-47ea-b0d0-a2649ad94826&bytes=65544) through [66,175](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/005/#id=0d903ae1-f74b-47ea-b0d0-a2649ad94826&bytes=66175) | 0xplemonade · 3ce6328a | Baker272 · 0d903ae1 | 1,387,308,668 |
| [66,176](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/005/#id=bed51ca1-04b2-485a-b89e-ed4a638f8873&bytes=66176) | Baker272 · bed51ca1 | Baker272 · bed51ca1 | 1,237,918,568 |

A 64 KiB cap is 65,536 bytes. An extra seven bytes still buys no improvement. At eight extra bytes, compare the two **005** choices across that boundary. The saving is **653,774,045** cycles. That is different from the **102,420,484** saved at a fixed limit between editions. Baker272 submitted both [eaad44ed](../submissions/eaad44ed.md) and [bed51ca1](../submissions/bed51ca1.md). The [eight pending additions on 0d903ae1](https://api.yukon.org/api/submissions/0d903ae1-f74b-47ea-b0d0-a2649ad94826/attribution) include 3ce6328a. The two public artifact digests differ. No dependency was confirmed and there is no promotion on this Pareto record.

**Why only 632 limits changed.** Check the union of accepted byte sizes in each Pareto track, one byte below each, and 81,920. Retain ties and compare all fastest IDs. Between breakpoints the eligible set is constant. The new 64→32 point replaces the old one for 66,175 − 65,544 + 1 integer limits. No other range differs. Base and 96→32 Pareto have no additions. [Compare with the separate Product result](score-history.md#two-promotions-at-the-same-size).


## Reader corrections for 001 and 002

In 001, `bytes=81,920` could silently select the unrestricted Base Pareto answer. A pasted 13-digit value could also be truncated. In 002 a hand-edited key such as `BYTES=0` could still show an unrestricted comparison. In 005 these inputs suppress the budget result and the share link. Use lowercase `bytes` once with 1 to 12 digits and no separators. [Check the intended 80 KiB result](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/005/#id=c11398f2-7943-46ae-b57d-76b98c0983f9&bytes=81920). To remove the cap, omit the key or clear the field.

## How to repeat it

Choose one track and a byte budget. Filter eligible accepted IDs. Minimize cycles within that set and list all rows matching the minimum. For a full tradeoff curve retain every pair that no other eligible pair dominates. A byte cap alone is monotone, so any point that dominates a fitting point also fits. An eligibility rule about source or origin can remove a dominating record, which is why the reader starts from all accepted rows.

For a budget below the smallest recorded proof, the correct answer is “no observed fit”. The data do not establish a minimum possible proof size. [The skyline operation](../papers/skyline2001.md) explains why dropping a single dimension changes the question. [Reproduce the query](../overview/02-reproduce.md).

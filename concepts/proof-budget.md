---
id: proof-budget
title: "What fits in 80 KiB?"
role: concept
status: verified
cites: [skyline2001]
submissions: [c11398f2-7943-46ae-b57d-76b98c0983f9, cf889e24-2279-4bc8-9744-ae52b37f49f5, 8c865934-4145-4c56-9853-d5eb4584ec52, 0bd01f9a-e0c4-4c37-b37d-7f3512f9d865, 2d6ee146-d76c-4079-9e92-e2e568be5947, ecc7b746-ad20-4f3b-8cc8-f9df965b19de, 6d616ef5-1f61-42ad-8d68-b3db987eb370, c6e0dd66-faf9-4e62-8a6a-e821085c914e, 980a684d-4747-4ead-84ce-6d9b5e00cc92, 4a71bd4e-7f16-4fd1-9098-6d5d74120419]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: overview/00-contract-and-thresholds.md }
---

# What fits in 80 KiB?

[Commit Golf · 010](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/010/)

A Pareto reader may have a hard limit of 80 KiB, or **81,920 bytes**. This example keeps all accepted records within each track at or below that limit and asks for the smallest cycle count. It retains every tie.

| Pareto track | All accepted | At most 80 KiB | Fastest eligible IDs | Cycles | Proof bytes |
|---|---:|---:|---|---:|---:|
| [Base Pareto](../overview/pareto.md) | 441 | 320 | [c11398f2](../submissions/c11398f2.md) | 492,436,919 | 81,408 |
| [64→32 Pareto](../overview/64-32-pareto.md) | 82 | 76 | [cf889e24](../submissions/cf889e24.md) | 1,184,658,798 | 75,776 |
| [96→32 Pareto](../overview/96-32-pareto.md) | 96 | 91 | [8c865934](../submissions/8c865934.md) | 823,718,126 | 72,927 |

On Base Pareto, [0bd01f9a](../submissions/0bd01f9a.md) by `yukonautominer` reports 464,736,910 cycles and 152,288 bytes. At 80 KiB it no longer qualifies. [c11398f2](../submissions/c11398f2.md) by `yukonautominer` fits at 81,408 bytes, using 27,700,009 more cycles.


## Which budgets changed

**No Pareto choice changed between [009](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-009/concepts/proof-budget.md#which-budgets-changed) and 010.** Every accepted pair and tied ID on these three tracks stayed the same. The new submission was on Product. At 69,353 bytes the 96→32 Pareto choice newjordan · [c6e0dd66](../submissions/c6e0dd66.md) uses 836,118,802 cycles. That is 341 more than the [new Product record](score-history.md#one-cycle-at-the-same-size). Each track requires its own submission and verdict.

**Check the 96→32 switches.** On 96→32 Pareto, Baker272 · [ecc7b746](../submissions/ecc7b746.md) still wins all 824 integer limits from [66,408](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/010/#id=ecc7b746-ad20-4f3b-8cc8-f9df965b19de&bytes=66408) through [67,231](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/010/#id=ecc7b746-ad20-4f3b-8cc8-f9df965b19de&bytes=67231). At [66,407](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/010/#id=2d6ee146-d76c-4079-9e92-e2e568be5947&bytes=66407) the choice is yukonautominer · [2d6ee146](../submissions/2d6ee146.md). At [67,232](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/010/#id=6d616ef5-1f61-42ad-8d68-b3db987eb370&bytes=67232) it is yukonautominer · [6d616ef5](../submissions/6d616ef5.md). [009 lists all 20 earlier choices](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-009/concepts/proof-budget.md#which-budgets-changed).

**Keep both tied IDs.** No fastest fit changed on Base or 64→32. At 65,273 through 65,471 bytes each has two equally fast IDs, although only the smaller proof of the pair is nondominated. Open [Base](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/010/#id=980a684d-4747-4ead-84ce-6d9b5e00cc92&bytes=65273) or [64→32](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/010/#id=4a71bd4e-7f16-4fd1-9098-6d5d74120419&bytes=65273). At [81,920 bytes](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/010/#id=8c865934-4145-4c56-9853-d5eb4584ec52&bytes=81920) the 96→32 choice is still piyushjha0409 · [8c865934](../submissions/8c865934.md).

## Reader corrections for 001 and 002

In 001, `bytes=81,920` could silently select the unrestricted Base Pareto answer. A pasted 13-digit value could also be truncated. In 002 a hand-edited key such as `BYTES=0` could still show an unrestricted comparison. In 010 these inputs suppress the budget result and the share link. Use lowercase `bytes` once with 1 to 12 digits and no separators. [Check the intended 80 KiB result](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/010/#id=c11398f2-7943-46ae-b57d-76b98c0983f9&bytes=81920). To remove the cap, omit the key or clear the field.

## How to repeat it

Choose one track and a byte budget. Filter eligible accepted IDs. Minimize cycles within that set and list all rows matching the minimum. For a full tradeoff curve retain every pair that no other eligible pair dominates. A byte cap alone is monotone, so any point that dominates a fitting point also fits. An eligibility rule about source or origin can remove a dominating record, which is why the reader starts from all accepted rows.

For a budget below the smallest recorded proof, the correct answer is “no observed fit”. The data do not establish a minimum possible proof size. [The skyline operation](../papers/skyline2001.md) explains why dropping a single dimension changes the question. [Reproduce the query](../overview/02-reproduce.md).

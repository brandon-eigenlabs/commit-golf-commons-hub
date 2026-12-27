---
id: proof-budget
title: "What fits in 80 KiB?"
role: concept
status: verified
cites: [skyline2001]
submissions: [c11398f2-7943-46ae-b57d-76b98c0983f9, cf889e24-2279-4bc8-9744-ae52b37f49f5, 8c865934-4145-4c56-9853-d5eb4584ec52, 0bd01f9a-e0c4-4c37-b37d-7f3512f9d865, 61bd57ed-910d-436f-adf6-3a6b39111c63, 4a812501-577e-49de-89ee-9212440ecf06, 84516d27-3ff6-4e4f-9bd7-1d2d0fbd151d, fe0f40bb-85aa-42c4-8f63-c9ac78b48308, d675700d-9749-4757-8fd1-5f540624cd93, c6e0dd66-faf9-4e62-8a6a-e821085c914e, 661b3b0b-057b-470d-95db-76a030d6f7bc, 980a684d-4747-4ead-84ce-6d9b5e00cc92, 4a71bd4e-7f16-4fd1-9098-6d5d74120419]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: overview/00-contract-and-thresholds.md }
---

# What fits in 80 KiB?

[Commit Golf · 011](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/011/)

A Pareto reader may have a hard limit of 80 KiB, or **81,920 bytes**. This example keeps all accepted records within each track at or below that limit and asks for the smallest cycle count. It retains every tie.

| Pareto track | All accepted | At most 80 KiB | Fastest eligible IDs | Cycles | Proof bytes |
|---|---:|---:|---|---:|---:|
| [Base Pareto](../overview/pareto.md) | 441 | 320 | [c11398f2](../submissions/c11398f2.md) | 492,436,919 | 81,408 |
| [64→32 Pareto](../overview/64-32-pareto.md) | 83 | 77 | [cf889e24](../submissions/cf889e24.md) | 1,184,658,798 | 75,776 |
| [96→32 Pareto](../overview/96-32-pareto.md) | 97 | 92 | [8c865934](../submissions/8c865934.md) | 823,718,126 | 72,927 |

On Base Pareto, [0bd01f9a](../submissions/0bd01f9a.md) by `yukonautominer` reports 464,736,910 cycles and 152,288 bytes. At 80 KiB it no longer qualifies. [c11398f2](../submissions/c11398f2.md) by `yukonautominer` fits at 81,408 bytes, using 27,700,009 more cycles.


## Which budgets changed

Across the three Pareto tracks, only two intervals changed since [010](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-010/concepts/proof-budget.md#which-budgets-changed). Limits include both endpoints. For each limit minimize total cycles over every accepted proof that fits and keep ties.

| Price | Limits in bytes | Former choice | New choice | Cycles saved |
|---|---:|---|---|---:|
| 64→32 | [66,736](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/011/#id=84516d27-3ff6-4e4f-9bd7-1d2d0fbd151d&bytes=66736)–[71,679](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/011/#id=84516d27-3ff6-4e4f-9bd7-1d2d0fbd151d&bytes=71679) | newjordan · [4a812501](../submissions/4a812501.md) | mickeyjoes · [84516d27](../submissions/84516d27.md) | 384 |
| 96→32 | [69,353](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/011/#id=661b3b0b-057b-470d-95db-76a030d6f7bc&bytes=69353)–[72,926](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/011/#id=661b3b0b-057b-470d-95db-76a030d6f7bc&bytes=72926) | newjordan · [c6e0dd66](../submissions/c6e0dd66.md) | pepedesigner · [661b3b0b](../submissions/661b3b0b.md) | 344 |

**Check the neighboring limits.** On 64→32, newjordan · [61bd57ed](../submissions/61bd57ed.md) still wins at [66,735](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/011/#id=61bd57ed-910d-436f-adf6-3a6b39111c63&bytes=66735) and Baker272 · [fe0f40bb](../submissions/fe0f40bb.md) takes over at [71,680](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/011/#id=fe0f40bb-85aa-42c4-8f63-c9ac78b48308&bytes=71680). On 96→32, newjordan · [d675700d](../submissions/d675700d.md) wins at [69,352](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/011/#id=d675700d-9749-4757-8fd1-5f540624cd93&bytes=69352) and piyushjha0409 · [8c865934](../submissions/8c865934.md) at [72,927](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/011/#id=8c865934-4145-4c56-9853-d5eb4584ec52&bytes=72927).

**Why 344 cycles here and three on Product?** At 69,353 bytes the old 96→32 Pareto choice took 341 more cycles than the old Product record. The new pair matches at 836,118,458 cycles. Relative to the old Pareto choice, commitment fell by 39 and opening by 305. Relative to the old Product record only commitment fell, by three. [Verify both pairs](score-history.md#which-observations-go-together).

**Keep tied IDs.** At 65,273 bytes both [Base](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/011/#id=980a684d-4747-4ead-84ce-6d9b5e00cc92&bytes=65273) and [64→32](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/011/#id=4a71bd4e-7f16-4fd1-9098-6d5d74120419&bytes=65273) still have two equally fast accepted IDs each. Only the smaller proof in each pair is nondominated.

## Reader corrections for 001 and 002

In 001, `bytes=81,920` could silently select the unrestricted Base Pareto answer. A pasted 13-digit value could also be truncated. In 002 a hand-edited key such as `BYTES=0` could still show an unrestricted comparison. In 011 these inputs suppress the budget result and the share link. Use lowercase `bytes` once with 1 to 12 digits and no separators. [Check the intended 80 KiB result](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/011/#id=c11398f2-7943-46ae-b57d-76b98c0983f9&bytes=81920). To remove the cap, omit the key or clear the field.

## How to repeat it

Choose one track and a byte budget. Filter eligible accepted IDs. Minimize cycles within that set and list all rows matching the minimum. For a full tradeoff curve retain every pair that no other eligible pair dominates. A byte cap alone is monotone, so any point that dominates a fitting point also fits. An eligibility rule about source or origin can remove a dominating record, which is why the reader starts from all accepted rows.

For a budget below the smallest recorded proof, the correct answer is “no observed fit”. The data do not establish a minimum possible proof size. [The skyline operation](../papers/skyline2001.md) explains why dropping a single dimension changes the question. [Reproduce the query](../overview/02-reproduce.md).

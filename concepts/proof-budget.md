---
id: proof-budget
title: "What fits in 80 KiB?"
role: concept
status: verified
cites: [skyline2001]
submissions: [c11398f2-7943-46ae-b57d-76b98c0983f9, f975c880-f102-46dc-aa12-e1354b1d0b54, 8c865934-4145-4c56-9853-d5eb4584ec52, 6484af4b-e228-4644-aa7f-08fc70e648c2, 65851e95-ff3c-44cf-b5ce-18a82d84b47a, 538580d0-2640-49c6-a771-866357a23312, 26f4e5a0-2ebf-4e77-a282-035cb611c29c, a11a3771-d080-4db9-8834-3034b8dc046d, 66f1706d-cd22-4378-9c9c-cef5a1fcc8c9, cace302d-e895-44bd-b575-01419f326aa4, 754d973d-274d-48bb-9f7a-eb58bb82244f, 259b16e9-8af8-4ad0-8479-33fe666da3ec, 876aef01-419d-4bf5-81dc-47c90a227688, ac703078-b48c-4c74-b8b3-34afe0a2bd84, 4cabec7f-d70c-4164-b2fe-7ff7cf780abe, 58610826-1c5f-4c1d-8016-66026eb9a008]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: overview/00-contract-and-thresholds.md }
---

# What fits in 80 KiB?

[Commit Golf · 019](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/019/)

A Pareto reader may have a hard limit of 80 KiB, or **81,920 bytes**. This example keeps all accepted records within each track at or below that limit and asks for the smallest cycle count. It retains every tie.

| Pareto track | All accepted | At most 80 KiB | Fastest eligible IDs | Cycles | Proof bytes |
|---|---:|---:|---|---:|---:|
| [Base Pareto](../overview/pareto.md) | 450 | 328 | [c11398f2](../submissions/c11398f2.md) | 492,436,919 | 81,408 |
| [64→32 Pareto](../overview/64-32-pareto.md) | 100 | 93 | [f975c880](../submissions/f975c880.md) | 1,184,613,748 | 75,776 |
| [96→32 Pareto](../overview/96-32-pareto.md) | 116 | 110 | [8c865934](../submissions/8c865934.md) | 823,718,126 | 72,927 |

On Base Pareto, [6484af4b](../submissions/6484af4b.md) by `Baker272` reports 464,736,907 cycles and 152,288 bytes. At 80 KiB it no longer qualifies. [c11398f2](../submissions/c11398f2.md) by `yukonautominer` fits at 81,408 bytes, using 27,700,012 more cycles.


## Which budgets changed

**Only 64→32 changed, at 30 cycles per permutation.** At a limit of [66,735](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/019/#id=cace302d-e895-44bd-b575-01419f326aa4&bytes=66735) bytes, the fastest fit is Baker272 · [cace302d](../submissions/cace302d.md). Its proof uses 66,480 bytes and 1,204,226,371 cycles. Increase the limit by one byte and rajdeep-singha · [66f1706d](../submissions/66f1706d.md) fits. The saving is **8,499,059 cycles**. The proofs themselves differ by 256 bytes.

| Price | Inclusive byte limits | Fastest in 018 | Fastest in 019 | Total cycles in 019 | Cycles saved |
|---|---|---|---|---:|---:|
| 64→32 | [66,736](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/019/#id=66f1706d-cd22-4378-9c9c-cef5a1fcc8c9&bytes=66736)–[71,679](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/019/#id=66f1706d-cd22-4378-9c9c-cef5a1fcc8c9&bytes=71679) | GumbiiDigital · [a11a3771](../submissions/a11a3771.md) | rajdeep-singha · [66f1706d](../submissions/66f1706d.md) | 1,195,727,312 | 512 |

Across those **4,944 integer limits**, the improvement over [018](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-018/concepts/proof-budget.md) is **512 cycles** at the same budget. At [71,680](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/019/#id=754d973d-274d-48bb-9f7a-eb58bb82244f&bytes=71680) bytes, Baker272 · [754d973d](../submissions/754d973d.md) takes over at 1,184,616,701 cycles in both editions. Compare [the 64→32 Product filing](score-history.md#match-the-scoring-rule-first) before treating these results as independent.

For Base at 8 cycles per permutation and 96→32 at 30, every Pareto choice held. At the Product record sizes the fastest Pareto choices still belong to GumbiiDigital · [65851e95](../submissions/65851e95.md) and GumbiiDigital · [259b16e9](../submissions/259b16e9.md), respectively.

The Base, 64→32 and 96→32 frontiers still contain 34, 10 and 23 accepted rows. Only the 64→32 frontier changed membership. At **80 KiB** the answers held at yukonautominer · [c11398f2](../submissions/c11398f2.md), Baker272 · [f975c880](../submissions/f975c880.md) and piyushjha0409 · [8c865934](../submissions/8c865934.md), respectively. Only the 30-cycle 64→32 track fits its unrestricted winner at this limit.

## Reader corrections for 001 and 002

In 001, `bytes=81,920` could silently select the unrestricted Base Pareto answer. A pasted 13-digit value could also be truncated. In 002 a hand-edited key such as `BYTES=0` could still show an unrestricted comparison. In 019 these inputs suppress the budget result and the share link. Use lowercase `bytes` once with 1 to 12 digits and no separators. [Check the intended 80 KiB result](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/019/#id=c11398f2-7943-46ae-b57d-76b98c0983f9&bytes=81920). To remove the cap, omit the key or clear the field.

## How to repeat it

Choose one track and a byte budget. Filter eligible accepted IDs. Minimize cycles within that set and list all rows matching the minimum. For a full tradeoff curve retain every pair that no other eligible pair dominates. A byte cap alone is monotone, so any point that dominates a fitting point also fits. An eligibility rule about source or origin can remove a dominating record, which is why the reader starts from all accepted rows.

For a budget below the smallest recorded proof, the correct answer is “no observed fit”. The data do not establish a minimum possible proof size. [The skyline operation](../papers/skyline2001.md) explains why dropping a single dimension changes the question. [Reproduce the query](../overview/02-reproduce.md).

---
id: proof-budget
title: "What fits in 80 KiB?"
role: concept
status: verified
cites: [skyline2001]
submissions: [c11398f2-7943-46ae-b57d-76b98c0983f9, f975c880-f102-46dc-aa12-e1354b1d0b54, 8c865934-4145-4c56-9853-d5eb4584ec52, 6484af4b-e228-4644-aa7f-08fc70e648c2, 65851e95-ff3c-44cf-b5ce-18a82d84b47a, 672cc0a6-d218-409c-95ea-97fd15b4eb75, 281c6de3-2256-46e2-a3a8-2d02ca216545, 26f4e5a0-2ebf-4e77-a282-035cb611c29c, 538580d0-2640-49c6-a771-866357a23312, a11a3771-d080-4db9-8834-3034b8dc046d, 259b16e9-8af8-4ad0-8479-33fe666da3ec, 28db920a-79f6-43ed-a8a9-f8b15fb14cc9, 685d0335-7974-44af-959d-64dfdb0853e3, d3ae78e2-bc07-4e53-b36d-c89bdc3cab46]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: overview/00-contract-and-thresholds.md }
---

# What fits in 80 KiB?

[Commit Golf · 018](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/018/)

A Pareto reader may have a hard limit of 80 KiB, or **81,920 bytes**. This example keeps all accepted records within each track at or below that limit and asks for the smallest cycle count. It retains every tie.

| Pareto track | All accepted | At most 80 KiB | Fastest eligible IDs | Cycles | Proof bytes |
|---|---:|---:|---|---:|---:|
| [Base Pareto](../overview/pareto.md) | 450 | 328 | [c11398f2](../submissions/c11398f2.md) | 492,436,919 | 81,408 |
| [64→32 Pareto](../overview/64-32-pareto.md) | 99 | 92 | [f975c880](../submissions/f975c880.md) | 1,184,613,748 | 75,776 |
| [96→32 Pareto](../overview/96-32-pareto.md) | 116 | 110 | [8c865934](../submissions/8c865934.md) | 823,718,126 | 72,927 |

On Base Pareto, [6484af4b](../submissions/6484af4b.md) by `Baker272` reports 464,736,907 cycles and 152,288 bytes. At 80 KiB it no longer qualifies. [c11398f2](../submissions/c11398f2.md) by `yukonautominer` fits at 81,408 bytes, using 27,700,012 more cycles.


## Which budgets changed

**Only Base changed, at 8 cycles per permutation.** With [72,158](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/018/#id=538580d0-2640-49c6-a771-866357a23312&bytes=72158) bytes available, newjordan · [538580d0](../submissions/538580d0.md) still leads using 71,903 bytes and 505,151,677 cycles. One more byte of budget admits GumbiiDigital · [65851e95](../submissions/65851e95.md). That step saves **2,144,226 cycles** relative to the smaller limit. At a fixed limit of 72,159 bytes the gain since 017 is **255 cycles**. These comparisons answer different questions.

The new filing changes the fastest choice at **4,641 integer limits**. At [76,800](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/018/#id=26f4e5a0-2ebf-4e77-a282-035cb611c29c&bytes=76800) bytes, yukonautominer · [26f4e5a0](../submissions/26f4e5a0.md) takes over at 498,462,471 cycles as it did in 017.

| Price | Inclusive byte limits | Fastest in 017 | Fastest in 018 | Total cycles in 018 | Cycles saved |
|---|---|---|---|---:|---:|
| Base | [72,159](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/018/#id=65851e95-ff3c-44cf-b5ce-18a82d84b47a&bytes=72159)–[76,799](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/018/#id=65851e95-ff3c-44cf-b5ce-18a82d84b47a&bytes=76799) | newjordan · [672cc0a6](../submissions/672cc0a6.md) | GumbiiDigital · [65851e95](../submissions/65851e95.md) | 503,007,451 | 255 |

The byte limit here is a ceiling. The winning proof uses 72,159 bytes throughout that interval. Compare [Product at the same size](score-history.md#match-the-scoring-rule-first) for the distinct scoring rule and the two declarations.

The Base, 64→32 and 96→32 frontiers still contain 34, 10 and 23 accepted rows. Only the Base frontier changed membership. At **80 KiB** the answers held at yukonautominer · [c11398f2](../submissions/c11398f2.md), Baker272 · [f975c880](../submissions/f975c880.md) and piyushjha0409 · [8c865934](../submissions/8c865934.md), respectively. Only the 30-cycle 64→32 track fits its unrestricted winner at this limit.

## Reader corrections for 001 and 002

In 001, `bytes=81,920` could silently select the unrestricted Base Pareto answer. A pasted 13-digit value could also be truncated. In 002 a hand-edited key such as `BYTES=0` could still show an unrestricted comparison. In 018 these inputs suppress the budget result and the share link. Use lowercase `bytes` once with 1 to 12 digits and no separators. [Check the intended 80 KiB result](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/018/#id=c11398f2-7943-46ae-b57d-76b98c0983f9&bytes=81920). To remove the cap, omit the key or clear the field.

## How to repeat it

Choose one track and a byte budget. Filter eligible accepted IDs. Minimize cycles within that set and list all rows matching the minimum. For a full tradeoff curve retain every pair that no other eligible pair dominates. A byte cap alone is monotone, so any point that dominates a fitting point also fits. An eligibility rule about source or origin can remove a dominating record, which is why the reader starts from all accepted rows.

For a budget below the smallest recorded proof, the correct answer is “no observed fit”. The data do not establish a minimum possible proof size. [The skyline operation](../papers/skyline2001.md) explains why dropping a single dimension changes the question. [Reproduce the query](../overview/02-reproduce.md).

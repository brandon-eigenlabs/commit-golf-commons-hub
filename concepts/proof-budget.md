---
id: proof-budget
title: "What fits in 80 KiB?"
role: concept
status: verified
cites: [skyline2001]
submissions: [c11398f2-7943-46ae-b57d-76b98c0983f9, f975c880-f102-46dc-aa12-e1354b1d0b54, 8c865934-4145-4c56-9853-d5eb4584ec52, 6484af4b-e228-4644-aa7f-08fc70e648c2, ad83d0f4-f87c-434b-be3a-06cb90f640d6, 672cc0a6-d218-409c-95ea-97fd15b4eb75, 281c6de3-2256-46e2-a3a8-2d02ca216545, 26f4e5a0-2ebf-4e77-a282-035cb611c29c, 538580d0-2640-49c6-a771-866357a23312, 86885787-f808-48d8-82d7-011e21a6c2a1, 8915e1fe-0826-447c-886b-9787109a8d8a, a11a3771-d080-4db9-8834-3034b8dc046d, f86a6fd4-ccf3-4ff7-b8ad-8a3236fbba7e, 754d973d-274d-48bb-9f7a-eb58bb82244f, cace302d-e895-44bd-b575-01419f326aa4, 121f372c-0221-45e9-a17a-7ba47afb343a, 3f115be4-0017-4f60-bda4-63f3d65c9ea3, a5df0963-51f9-4054-9fb7-d372ea6e89bc, 63de6654-58a8-473a-b9d9-de64f5d516c9, 24a52ce1-e55f-476b-9a72-b6af44d4ad0f, 259b16e9-8af8-4ad0-8479-33fe666da3ec, 049d426c-0295-429a-8721-7dc7dfb9b37a, 3f583f37-e0b0-4e72-98d9-893a6cfc868d, 61824226-015b-4eb4-92a2-55964c4ef058, 6af8ee0a-087d-48fd-8995-f328dfd026fe, 383e7562-55e5-439f-9796-14b6bd05197a, d675700d-9749-4757-8fd1-5f540624cd93, fc2cdaf7-3ffb-4b8e-8f21-3440d4dbab4e, cc9efaaa-219a-4598-b3fd-69917601f107, 9f617512-a6a5-4f28-89a8-c9fda852e439, 8a82be08-c700-4ae8-9395-205f2a29591a, ed6b7c15-fefa-4ce7-b660-9233f79f5037, 8c581cf4-8bd2-4ef7-8dfc-61f1dcc2c384, 701885d1-71e5-4f3f-897a-bcc8416d0a81, 685d0335-7974-44af-959d-64dfdb0853e3, d3ae78e2-bc07-4e53-b36d-c89bdc3cab46]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: overview/00-contract-and-thresholds.md }
---

# What fits in 80 KiB?

[Commit Golf · 017](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/017/)

A Pareto reader may have a hard limit of 80 KiB, or **81,920 bytes**. This example keeps all accepted records within each track at or below that limit and asks for the smallest cycle count. It retains every tie.

| Pareto track | All accepted | At most 80 KiB | Fastest eligible IDs | Cycles | Proof bytes |
|---|---:|---:|---|---:|---:|
| [Base Pareto](../overview/pareto.md) | 449 | 327 | [c11398f2](../submissions/c11398f2.md) | 492,436,919 | 81,408 |
| [64→32 Pareto](../overview/64-32-pareto.md) | 99 | 92 | [f975c880](../submissions/f975c880.md) | 1,184,613,748 | 75,776 |
| [96→32 Pareto](../overview/96-32-pareto.md) | 116 | 110 | [8c865934](../submissions/8c865934.md) | 823,718,126 | 72,927 |

On Base Pareto, [6484af4b](../submissions/6484af4b.md) by `Baker272` reports 464,736,907 cycles and 152,288 bytes. At 80 KiB it no longer qualifies. [c11398f2](../submissions/c11398f2.md) by `yukonautominer` fits at 81,408 bytes, using 27,700,012 more cycles.


## Which budgets changed

At **68,552 bytes** on 96→32 Pareto, Baker272 · [383e7562](../submissions/383e7562.md) was fastest in both editions. At [68,553](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/017/#id=24a52ce1-e55f-476b-9a72-b6af44d4ad0f&bytes=68553) bytes, newjordan · [24a52ce1](../submissions/24a52ce1.md) first fits and saves **34,589,103 cycles** over that choice. The two proofs differ by 201 bytes. The one-byte change is to the ceiling. It does not measure an effect of changing one byte of a proof.

Compare all accepted measurements with [016](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-016/data/records.json). Winners changed at **13,799 track and limit combinations**. That counts 4,641 on Base, 4,944 on 64→32 at 30 cycles and 4,214 on 96→32 at 30 cycles. Split the intervals whenever either edition’s winners change. Check adjacent rows before extrapolating. From [69,193](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/017/#id=fc2cdaf7-3ffb-4b8e-8f21-3440d4dbab4e&bytes=69193) through [69,352](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/017/#id=d675700d-9749-4757-8fd1-5f540624cd93&bytes=69352) bytes the 96→32 choices held.

| Price | Inclusive byte limits | Fastest in 016 | Fastest in 017 | Total cycles in 017 | Cycles saved |
|---|---|---|---|---:|---:|
| Base | [72,159](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/017/#id=672cc0a6-d218-409c-95ea-97fd15b4eb75&bytes=72159)–[76,799](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/017/#id=672cc0a6-d218-409c-95ea-97fd15b4eb75&bytes=76799) | GumbiiDigital · [281c6de3](../submissions/281c6de3.md) | newjordan · [672cc0a6](../submissions/672cc0a6.md) | 503,007,706 | 10,112 |
| 64→32 | [66,736](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/017/#id=a11a3771-d080-4db9-8834-3034b8dc046d&bytes=66736)–[71,679](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/017/#id=a11a3771-d080-4db9-8834-3034b8dc046d&bytes=71679) | GumbiiDigital · [f86a6fd4](../submissions/f86a6fd4.md) | GumbiiDigital · [a11a3771](../submissions/a11a3771.md) | 1,195,727,824 | 509 |
| 96→32 | [68,553](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/017/#id=24a52ce1-e55f-476b-9a72-b6af44d4ad0f&bytes=68553)–[68,607](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/017/#id=24a52ce1-e55f-476b-9a72-b6af44d4ad0f&bytes=68607) | Baker272 · [383e7562](../submissions/383e7562.md) | newjordan · [24a52ce1](../submissions/24a52ce1.md) | 869,982,546 | 34,589,103 |
| 96→32 | [68,608](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/017/#id=24a52ce1-e55f-476b-9a72-b6af44d4ad0f&bytes=68608)–[68,863](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/017/#id=24a52ce1-e55f-476b-9a72-b6af44d4ad0f&bytes=68863) | Baker272 · [3f583f37](../submissions/3f583f37.md) | newjordan · [24a52ce1](../submissions/24a52ce1.md) | 869,982,546 | 33,540,623 |
| 96→32 | [68,864](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/017/#id=24a52ce1-e55f-476b-9a72-b6af44d4ad0f&bytes=68864)–[69,064](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/017/#id=24a52ce1-e55f-476b-9a72-b6af44d4ad0f&bytes=69064) | Baker272 · [049d426c](../submissions/049d426c.md) | newjordan · [24a52ce1](../submissions/24a52ce1.md) | 869,982,546 | 33,016,431 |
| 96→32 | [69,065](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/017/#id=3f115be4-0017-4f60-bda4-63f3d65c9ea3&bytes=69065)–[69,192](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/017/#id=3f115be4-0017-4f60-bda4-63f3d65c9ea3&bytes=69192) | newjordan · [61824226](../submissions/61824226.md) | newjordan · [3f115be4](../submissions/3f115be4.md) | 853,205,458 | 86,702 |
| 96→32 | [69,353](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/017/#id=259b16e9-8af8-4ad0-8479-33fe666da3ec&bytes=69353)–[72,926](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/017/#id=259b16e9-8af8-4ad0-8479-33fe666da3ec&bytes=72926) | GumbiiDigital · [6af8ee0a](../submissions/6af8ee0a.md) | GumbiiDigital · [259b16e9](../submissions/259b16e9.md) | 836,073,196 | 6,733 |

At 72,159 bytes Base saves 10,112 cycles. At 76,800 bytes yukonautominer · [26f4e5a0](../submissions/26f4e5a0.md) still wins. On 30-cycle 64→32 the previous choice at 71,680 bytes, Baker272 · [754d973d](../submissions/754d973d.md), still wins too. [Compare Product at the same sizes](score-history.md#match-the-scoring-rule-first).

### Which accepted results missed the new frontier?

Eleven Pareto results arrived. Five entered the frontier, six earlier entries left and these six new measurements are dominated. For each, compare with the fastest accepted choice at its own byte limit. On 96→32, newjordan · [a5df0963](../submissions/a5df0963.md) and newjordan · [24a52ce1](../submissions/24a52ce1.md) spent the same 869,884,699 commitment cycles. The latter saved 64 opening cycles and used 256 fewer bytes. Acceptance alone cannot settle this comparison.

| Price | Accepted result | Byte limit | Fastest fit | Extra cycles |
|---|---|---:|---|---:|
| Base | newjordan · [ad83d0f4](../submissions/ad83d0f4.md) | 72,159 | newjordan · [672cc0a6](../submissions/672cc0a6.md) | 10,111 |
| 64→32 | newjordan · [86885787](../submissions/86885787.md) | 66,736 | GumbiiDigital · [a11a3771](../submissions/a11a3771.md) | 380 |
| 64→32 | newjordan · [8915e1fe](../submissions/8915e1fe.md) | 66,736 | GumbiiDigital · [a11a3771](../submissions/a11a3771.md) | 126 |
| 96→32 | newjordan · [121f372c](../submissions/121f372c.md) | 69,353 | GumbiiDigital · [259b16e9](../submissions/259b16e9.md) | 6,441 |
| 96→32 | newjordan · [a5df0963](../submissions/a5df0963.md) | 68,809 | newjordan · [24a52ce1](../submissions/24a52ce1.md) | 64 |
| 96→32 | newjordan · [63de6654](../submissions/63de6654.md) | 69,353 | GumbiiDigital · [259b16e9](../submissions/259b16e9.md) | 893 |

The Base, 64→32 and 96→32 frontiers now contain 34, 10 and 23 accepted IDs. At **80 KiB** the choices held at yukonautominer · [c11398f2](../submissions/c11398f2.md), Baker272 · [f975c880](../submissions/f975c880.md) and piyushjha0409 · [8c865934](../submissions/8c865934.md), respectively. Only the 30-cycle 64→32 track fits its unrestricted winner here.

## Reader corrections for 001 and 002

In 001, `bytes=81,920` could silently select the unrestricted Base Pareto answer. A pasted 13-digit value could also be truncated. In 002 a hand-edited key such as `BYTES=0` could still show an unrestricted comparison. In 017 these inputs suppress the budget result and the share link. Use lowercase `bytes` once with 1 to 12 digits and no separators. [Check the intended 80 KiB result](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/017/#id=c11398f2-7943-46ae-b57d-76b98c0983f9&bytes=81920). To remove the cap, omit the key or clear the field.

## How to repeat it

Choose one track and a byte budget. Filter eligible accepted IDs. Minimize cycles within that set and list all rows matching the minimum. For a full tradeoff curve retain every pair that no other eligible pair dominates. A byte cap alone is monotone, so any point that dominates a fitting point also fits. An eligibility rule about source or origin can remove a dominating record, which is why the reader starts from all accepted rows.

For a budget below the smallest recorded proof, the correct answer is “no observed fit”. The data do not establish a minimum possible proof size. [The skyline operation](../papers/skyline2001.md) explains why dropping a single dimension changes the question. [Reproduce the query](../overview/02-reproduce.md).

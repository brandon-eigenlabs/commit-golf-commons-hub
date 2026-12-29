---
id: proof-budget
title: "What fits in 80 KiB?"
role: concept
status: verified
cites: [skyline2001]
submissions: [c11398f2-7943-46ae-b57d-76b98c0983f9, f975c880-f102-46dc-aa12-e1354b1d0b54, 8c865934-4145-4c56-9853-d5eb4584ec52, 6484af4b-e228-4644-aa7f-08fc70e648c2, 4188f8e6-de24-400c-a078-50ddd9dc9ab5, 86f3faa5-83a5-4c2d-a863-1de466a23f6c, 26f4e5a0-2ebf-4e77-a282-035cb611c29c, 078a85bc-c34d-4fa7-962a-53ef33c4242e, a8cd3a5d-ebc7-4409-b672-01e9e81bbf4a, 754d973d-274d-48bb-9f7a-eb58bb82244f, d84b2b2b-0061-432f-b767-a255efa94801, d01a26a7-2a51-4737-85cb-fbb8f81bd8df, 61824226-015b-4eb4-92a2-55964c4ef058, 34308166-7b9c-4101-9698-4fa75c56be05, 5f0b740f-1103-47ff-92e0-22830d284d6c, 049d426c-0295-429a-8721-7dc7dfb9b37a, d675700d-9749-4757-8fd1-5f540624cd93, fc2cdaf7-3ffb-4b8e-8f21-3440d4dbab4e, 98b47203-ee48-4b1c-a511-ca40fd3856c9, 5011b019-811a-4b41-bebd-a08bbb4bc4b1, b103cf1e-34c8-4d9b-abb5-ed25d4e7633d, cf25be73-1b3f-4ef1-94ca-3fc4dab63cec]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: overview/00-contract-and-thresholds.md }
---

# What fits in 80 KiB?

[Commit Golf · 013](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/013/)

A Pareto reader may have a hard limit of 80 KiB, or **81,920 bytes**. This example keeps all accepted records within each track at or below that limit and asks for the smallest cycle count. It retains every tie.

| Pareto track | All accepted | At most 80 KiB | Fastest eligible IDs | Cycles | Proof bytes |
|---|---:|---:|---|---:|---:|
| [Base Pareto](../overview/pareto.md) | 446 | 324 | [c11398f2](../submissions/c11398f2.md) | 492,436,919 | 81,408 |
| [64→32 Pareto](../overview/64-32-pareto.md) | 95 | 88 | [f975c880](../submissions/f975c880.md) | 1,184,613,748 | 75,776 |
| [96→32 Pareto](../overview/96-32-pareto.md) | 109 | 103 | [8c865934](../submissions/8c865934.md) | 823,718,126 | 72,927 |

On Base Pareto, [6484af4b](../submissions/6484af4b.md) by `Baker272` reports 464,736,907 cycles and 152,288 bytes. At 80 KiB it no longer qualifies. [c11398f2](../submissions/c11398f2.md) by `yukonautominer` fits at 81,408 bytes, using 27,700,012 more cycles.


## Which budgets changed

**A short window on 96→32.** At [69,064](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/013/#id=049d426c-0295-429a-8721-7dc7dfb9b37a&bytes=69064), Baker272 · [049d426c](../submissions/049d426c.md) still wins. One more byte admits newjordan · [61824226](../submissions/61824226.md). It saves 493,549 cycles against the best fit at that same limit in 012. The improvement lasts for 128 integer limits. At [69,193](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/013/#id=fc2cdaf7-3ffb-4b8e-8f21-3440d4dbab4e&bytes=69193), newjordan · [fc2cdaf7](../submissions/fc2cdaf7.md) takes over as in 012. The next changed range starts at 69,353 bytes.

**Count the choices that changed.** The Base, 64→32 and 96→32 boundaries kept 34, 10 and 24 entries respectively. Four new choices displaced four older ones. These four inclusive ranges cover every change to the fastest accepted set since [012](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-012/concepts/proof-budget.md#which-budgets-changed). This compares the two snapshots, independently of what was available at filing.

| Price | Byte limit | Fastest in 012 | Fastest in 013 | Total cycles in 013 | Cycles saved |
|---|---:|---|---|---:|---:|
| Base | [72,159](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/013/#id=4188f8e6-de24-400c-a078-50ddd9dc9ab5&bytes=72159)–[76,799](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/013/#id=4188f8e6-de24-400c-a078-50ddd9dc9ab5&bytes=76799) | newjordan · [86f3faa5](../submissions/86f3faa5.md) | newjordan · [4188f8e6](../submissions/4188f8e6.md) | 503,019,266 | 15,603 |
| 64→32 | [66,736](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/013/#id=078a85bc-c34d-4fa7-962a-53ef33c4242e&bytes=66736)–[71,679](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/013/#id=078a85bc-c34d-4fa7-962a-53ef33c4242e&bytes=71679) | Baker272 · [a8cd3a5d](../submissions/a8cd3a5d.md) | newjordan · [078a85bc](../submissions/078a85bc.md) | 1,195,729,188 | 1,175 |
| 96→32 | [69,065](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/013/#id=61824226-015b-4eb4-92a2-55964c4ef058&bytes=69065)–[69,192](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/013/#id=61824226-015b-4eb4-92a2-55964c4ef058&bytes=69192) | newjordan · [5f0b740f](../submissions/5f0b740f.md) | newjordan · [61824226](../submissions/61824226.md) | 853,292,160 | 493,549 |
| 96→32 | [69,353](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/013/#id=d01a26a7-2a51-4737-85cb-fbb8f81bd8df&bytes=69353)–[72,926](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/013/#id=d01a26a7-2a51-4737-85cb-fbb8f81bd8df&bytes=72926) | GumbiiDigital · [34308166](../submissions/34308166.md) | newjordan · [d01a26a7](../submissions/d01a26a7.md) | 836,091,053 | 8,322 |

Check the first limit after each longer range. At [76,800](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/013/#id=26f4e5a0-2ebf-4e77-a282-035cb611c29c&bytes=76800) on Base, [71,680](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/013/#id=754d973d-274d-48bb-9f7a-eb58bb82244f&bytes=71680) on 64→32 and [72,927](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/013/#id=8c865934-4145-4c56-9853-d5eb4584ec52&bytes=72927) on 96→32 the fastest choice is unchanged from 012. At **80 KiB** the answers also held on all three prices, with yukonautominer · [c11398f2](../submissions/c11398f2.md), Baker272 · [f975c880](../submissions/f975c880.md) and piyushjha0409 · [8c865934](../submissions/8c865934.md), respectively. Only 64→32 can fit its unrestricted winner within this budget.

### One more accepted result

The other new Pareto filing was accepted. At its own size a later result now uses fewer cycles. The same sequence appears on [Product at that price](score-history.md#match-the-scoring-rule-first).

| Price | Result | Bytes | Fastest fit in 013 | Extra cycles for this result |
|---|---|---:|---|---:|
| 96→32 | newjordan · [d84b2b2b](../submissions/d84b2b2b.md) | 69,353 | newjordan · [d01a26a7](../submissions/d01a26a7.md) | 8,321 |

## Reader corrections for 001 and 002

In 001, `bytes=81,920` could silently select the unrestricted Base Pareto answer. A pasted 13-digit value could also be truncated. In 002 a hand-edited key such as `BYTES=0` could still show an unrestricted comparison. In 013 these inputs suppress the budget result and the share link. Use lowercase `bytes` once with 1 to 12 digits and no separators. [Check the intended 80 KiB result](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/013/#id=c11398f2-7943-46ae-b57d-76b98c0983f9&bytes=81920). To remove the cap, omit the key or clear the field.

## How to repeat it

Choose one track and a byte budget. Filter eligible accepted IDs. Minimize cycles within that set and list all rows matching the minimum. For a full tradeoff curve retain every pair that no other eligible pair dominates. A byte cap alone is monotone, so any point that dominates a fitting point also fits. An eligibility rule about source or origin can remove a dominating record, which is why the reader starts from all accepted rows.

For a budget below the smallest recorded proof, the correct answer is “no observed fit”. The data do not establish a minimum possible proof size. [The skyline operation](../papers/skyline2001.md) explains why dropping a single dimension changes the question. [Reproduce the query](../overview/02-reproduce.md).

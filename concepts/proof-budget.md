---
id: proof-budget
title: "What fits in 80 KiB?"
role: concept
status: verified
cites: [skyline2001]
submissions: [c11398f2-7943-46ae-b57d-76b98c0983f9, f975c880-f102-46dc-aa12-e1354b1d0b54, 8c865934-4145-4c56-9853-d5eb4584ec52, 6484af4b-e228-4644-aa7f-08fc70e648c2, 2ea797fe-58df-4074-aeb7-db9b24de5702, 538580d0-2640-49c6-a771-866357a23312, 0ba2c780-462d-48c1-81ac-bf01f615b2f6, 1efade92-a1a8-47f0-acda-37d7b71ac09b, 945c5541-88af-453c-8f5d-925b003ad85c, 77cdc3dc-65ef-4435-855b-bb145fc5c401, b3bc41bb-8a95-4c16-a1e5-c211df94f9ee, a0a823e6-257c-4bf4-b418-968c868d351b, cace302d-e895-44bd-b575-01419f326aa4, 754d973d-274d-48bb-9f7a-eb58bb82244f, 657b64b1-8a64-466f-b627-508d974a426e, 82b74ce3-2a30-4685-8f3e-ce0b2eec35cf, d675700d-9749-4757-8fd1-5f540624cd93, cd446e88-49cf-4898-a53f-14bf4bfff65d, 945a0978-fbfa-48c6-bf91-d092735c9c62, d256fb03-d372-4f4f-9556-0dd165b5412c]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: overview/00-contract-and-thresholds.md }
---

# What fits in 80 KiB?

[Commit Golf · 021](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/021/)

A Pareto reader may have a hard limit of 80 KiB, or **81,920 bytes**. This example keeps all accepted records within each track at or below that limit and asks for the smallest cycle count. It retains every tie.

| Pareto track | All accepted | At most 80 KiB | Fastest eligible IDs | Cycles | Proof bytes |
|---|---:|---:|---|---:|---:|
| [Base Pareto](../overview/pareto.md) | 452 | 330 | [c11398f2](../submissions/c11398f2.md) | 492,436,919 | 81,408 |
| [64→32 Pareto](../overview/64-32-pareto.md) | 106 | 99 | [f975c880](../submissions/f975c880.md) | 1,184,613,748 | 75,776 |
| [96→32 Pareto](../overview/96-32-pareto.md) | 120 | 114 | [8c865934](../submissions/8c865934.md) | 823,718,126 | 72,927 |

On Base Pareto, [6484af4b](../submissions/6484af4b.md) by `Baker272` reports 464,736,907 cycles and 152,288 bytes. At 80 KiB it no longer qualifies. [c11398f2](../submissions/c11398f2.md) by `yukonautominer` fits at 81,408 bytes, using 27,700,012 more cycles.


## Which budgets changed

**The largest saving over 020 starts at 71,544 bytes on Base Pareto.** Going from 71,543 to 71,544 bytes cuts the fastest available cost from 598,074,524 to 504,135,171 cycles. The table instead holds the limit fixed and compares the fastest accepted entries in [020](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-020/concepts/proof-budget.md) and 021. On Base, 020 already offered another choice at 71,903 bytes. That splits the saving into two amounts. Nothing changes at that threshold within 021.

| Price | Inclusive byte limits | Fastest in 020 | Fastest in 021 | Cycles in 021 | Saved |
|---|---|---|---|---:|---:|
| Base | [71,544](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/021/#id=0ba2c780-462d-48c1-81ac-bf01f615b2f6&bytes=71544)–[71,902](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/021/#id=0ba2c780-462d-48c1-81ac-bf01f615b2f6&bytes=71902) | Baker272 · [2ea797fe](../submissions/2ea797fe.md) | GumbiiDigital · [0ba2c780](../submissions/0ba2c780.md) | 504,135,171 | 93,939,353 |
| Base | [71,903](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/021/#id=0ba2c780-462d-48c1-81ac-bf01f615b2f6&bytes=71903)–[72,158](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/021/#id=0ba2c780-462d-48c1-81ac-bf01f615b2f6&bytes=72158) | newjordan · [538580d0](../submissions/538580d0.md) | GumbiiDigital · [0ba2c780](../submissions/0ba2c780.md) | 504,135,171 | 1,016,506 |
| 64→32 | [66,736](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/021/#id=a0a823e6-257c-4bf4-b418-968c868d351b&bytes=66736)–[71,679](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/021/#id=a0a823e6-257c-4bf4-b418-968c868d351b&bytes=71679) | GumbiiDigital · [945c5541](../submissions/945c5541.md) | rajdeep-singha · [a0a823e6](../submissions/a0a823e6.md) | 1,195,725,239 | 832 |
| 96→32 | [69,353](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/021/#id=82b74ce3-2a30-4685-8f3e-ce0b2eec35cf&bytes=69353)–[72,926](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/021/#id=82b74ce3-2a30-4685-8f3e-ce0b2eec35cf&bytes=72926) | GumbiiDigital · [657b64b1](../submissions/657b64b1.md) | GumbiiDigital · [82b74ce3](../submissions/82b74ce3.md) | 836,073,078 | 19 |

The three tracks changed at **9,133 track and byte-limit combinations**. The ranges can overlap across prices. Base charges 8 cycles per permutation and the two other prices charge 30. The 80 KiB choices above are unchanged.

### When one more byte matters

Read each line within 021. Test one byte below the new result’s range, then allow that extra byte. The last two columns repeat the test at the first byte above the range.

| Price | Last limit below | Cycles saved on entry | First limit above | Cycles saved on exit |
|---|---|---:|---|---:|
| Base | [71,543](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/021/#id=2ea797fe-58df-4074-aeb7-db9b24de5702&bytes=71543) · Baker272 · [2ea797fe](../submissions/2ea797fe.md) | 93,939,353 | [72,159](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/021/#id=1efade92-a1a8-47f0-acda-37d7b71ac09b&bytes=72159) · GumbiiDigital · [1efade92](../submissions/1efade92.md) | 1,127,841 |
| 64→32 | [66,735](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/021/#id=cace302d-e895-44bd-b575-01419f326aa4&bytes=66735) · Baker272 · [cace302d](../submissions/cace302d.md) | 8,501,132 | [71,680](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/021/#id=754d973d-274d-48bb-9f7a-eb58bb82244f&bytes=71680) · Baker272 · [754d973d](../submissions/754d973d.md) | 11,108,538 |
| 96→32 | [69,352](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/021/#id=d675700d-9749-4757-8fd1-5f540624cd93&bytes=69352) · newjordan · [d675700d](../submissions/d675700d.md) | 1,660,105 | [72,927](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/021/#id=8c865934-4145-4c56-9853-d5eb4584ec52&bytes=72927) · piyushjha0409 · [8c865934](../submissions/8c865934.md) | 12,354,952 |

### Two other accepted results

Both have a faster accepted alternative at the same size in this snapshot. Neither is a rejection. [Compare the same submitters’ Product measurements](score-history.md#five-pairs).

| Price | Accepted | Bytes | Fastest fit | Extra cycles |
|---|---|---:|---|---:|
| 64→32 | GumbiiDigital · [77cdc3dc](../submissions/77cdc3dc.md) | 66,736 | rajdeep-singha · [a0a823e6](../submissions/a0a823e6.md) | 384 |
| 64→32 | rajdeep-singha · [b3bc41bb](../submissions/b3bc41bb.md) | 66,736 | rajdeep-singha · [a0a823e6](../submissions/a0a823e6.md) | 128 |


## Reader corrections for 001 and 002

In 001, `bytes=81,920` could silently select the unrestricted Base Pareto answer. A pasted 13-digit value could also be truncated. In 002 a hand-edited key such as `BYTES=0` could still show an unrestricted comparison. In 021 these inputs suppress the budget result and the share link. Use lowercase `bytes` once with 1 to 12 digits and no separators. [Check the intended 80 KiB result](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/021/#id=c11398f2-7943-46ae-b57d-76b98c0983f9&bytes=81920). To remove the cap, omit the key or clear the field.

## How to repeat it

Choose one track and a byte budget. Filter eligible accepted IDs. Minimize cycles within that set and list all rows matching the minimum. For a full tradeoff curve retain every pair that no other eligible pair dominates. A byte cap alone is monotone, so any point that dominates a fitting point also fits. An eligibility rule about source or origin can remove a dominating record, which is why the reader starts from all accepted rows.

For a budget below the smallest recorded proof, the correct answer is “no observed fit”. The data do not establish a minimum possible proof size. [The skyline operation](../papers/skyline2001.md) explains why dropping a single dimension changes the question. [Reproduce the query](../overview/02-reproduce.md).

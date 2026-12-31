---
id: proof-budget
title: "What fits in 80 KiB?"
role: concept
status: verified
cites: [skyline2001]
submissions: [c11398f2-7943-46ae-b57d-76b98c0983f9, f975c880-f102-46dc-aa12-e1354b1d0b54, 8c865934-4145-4c56-9853-d5eb4584ec52, 6484af4b-e228-4644-aa7f-08fc70e648c2, 65851e95-ff3c-44cf-b5ce-18a82d84b47a, 1efade92-a1a8-47f0-acda-37d7b71ac09b, 538580d0-2640-49c6-a771-866357a23312, 26f4e5a0-2ebf-4e77-a282-035cb611c29c, 2ea797fe-58df-4074-aeb7-db9b24de5702, 66f1706d-cd22-4378-9c9c-cef5a1fcc8c9, 45d50668-d7be-42c9-bf8b-3b0c54802430, b6069c09-e5b7-405c-9f30-0150f55ca768, 945c5541-88af-453c-8f5d-925b003ad85c, cace302d-e895-44bd-b575-01419f326aa4, 754d973d-274d-48bb-9f7a-eb58bb82244f, 259b16e9-8af8-4ad0-8479-33fe666da3ec, 64e71294-64f3-4170-9502-4be942f702b1, b79b3ddb-5e89-4c1c-b428-96512823ad36, 657b64b1-8a64-466f-b627-508d974a426e, d675700d-9749-4757-8fd1-5f540624cd93, 876aef01-419d-4bf5-81dc-47c90a227688, 00e9e7f5-cb4c-4da3-9508-c481cdba1364, 49cbd3ae-7abd-4a67-8e11-af5c0557b45f, ea22dba2-1fa6-4691-b76d-ef92c547e5c4]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: overview/00-contract-and-thresholds.md }
---

# What fits in 80 KiB?

[Commit Golf · 020](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/020/)

A Pareto reader may have a hard limit of 80 KiB, or **81,920 bytes**. This example keeps all accepted records within each track at or below that limit and asks for the smallest cycle count. It retains every tie.

| Pareto track | All accepted | At most 80 KiB | Fastest eligible IDs | Cycles | Proof bytes |
|---|---:|---:|---|---:|---:|
| [Base Pareto](../overview/pareto.md) | 451 | 329 | [c11398f2](../submissions/c11398f2.md) | 492,436,919 | 81,408 |
| [64→32 Pareto](../overview/64-32-pareto.md) | 103 | 96 | [f975c880](../submissions/f975c880.md) | 1,184,613,748 | 75,776 |
| [96→32 Pareto](../overview/96-32-pareto.md) | 119 | 113 | [8c865934](../submissions/8c865934.md) | 823,718,126 | 72,927 |

On Base Pareto, [6484af4b](../submissions/6484af4b.md) by `Baker272` reports 464,736,907 cycles and 152,288 bytes. At 80 KiB it no longer qualifies. [c11398f2](../submissions/c11398f2.md) by `yukonautominer` fits at 81,408 bytes, using 27,700,012 more cycles.


## Which budgets changed

**Three ranges changed across 13,159 integer byte limits.** Compare the fastest accepted pairs from [019](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-019/concepts/proof-budget.md) with those from 020 at an identical limit, within a single price. Base charges 8 cycles per permutation and the other two charge 30. These are Pareto choices only. Use the linked limits to test the first and last byte of each range.

| Price | Inclusive byte limits | Fastest in 019 | Fastest in 020 | Total cycles in 020 | Saved |
|---|---|---|---|---:|---:|
| Base | [72,159](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/020/#id=1efade92-a1a8-47f0-acda-37d7b71ac09b&bytes=72159)–[76,799](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/020/#id=1efade92-a1a8-47f0-acda-37d7b71ac09b&bytes=76799) | GumbiiDigital · [65851e95](../submissions/65851e95.md) | GumbiiDigital · [1efade92](../submissions/1efade92.md) | 503,007,330 | 121 |
| 64→32 | [66,736](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/020/#id=945c5541-88af-453c-8f5d-925b003ad85c&bytes=66736)–[71,679](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/020/#id=945c5541-88af-453c-8f5d-925b003ad85c&bytes=71679) | rajdeep-singha · [66f1706d](../submissions/66f1706d.md) | GumbiiDigital · [945c5541](../submissions/945c5541.md) | 1,195,726,071 | 1,241 |
| 96→32 | [69,353](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/020/#id=657b64b1-8a64-466f-b627-508d974a426e&bytes=69353)–[72,926](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/020/#id=657b64b1-8a64-466f-b627-508d974a426e&bytes=72926) | GumbiiDigital · [259b16e9](../submissions/259b16e9.md) | GumbiiDigital · [657b64b1](../submissions/657b64b1.md) | 836,073,097 | 99 |

### When one more byte matters

The next table keeps the **edition** fixed. Start one byte below the range and raise the limit by one byte. On Base the saving from that extra byte is 2,144,347 cycles. At a fixed 72,159 bytes the gain over 019 is only 121 cycles. At the first limit above each range the two editions agree again.

| Price | Just below · fastest fit | Saved at first byte in range | Just above · fastest fit |
|---|---|---:|---|
| Base | [72,158](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/020/#id=538580d0-2640-49c6-a771-866357a23312&bytes=72158) · newjordan · [538580d0](../submissions/538580d0.md) | 2,144,347 | [76,800](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/020/#id=26f4e5a0-2ebf-4e77-a282-035cb611c29c&bytes=76800) · yukonautominer · [26f4e5a0](../submissions/26f4e5a0.md) |
| 64→32 | [66,735](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/020/#id=cace302d-e895-44bd-b575-01419f326aa4&bytes=66735) · Baker272 · [cace302d](../submissions/cace302d.md) | 8,500,300 | [71,680](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/020/#id=754d973d-274d-48bb-9f7a-eb58bb82244f&bytes=71680) · Baker272 · [754d973d](../submissions/754d973d.md) |
| 96→32 | [69,352](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/020/#id=d675700d-9749-4757-8fd1-5f540624cd93&bytes=69352) · newjordan · [d675700d](../submissions/d675700d.md) | 1,660,086 | [72,927](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/020/#id=8c865934-4145-4c56-9853-d5eb4584ec52&bytes=72927) · piyushjha0409 · [8c865934](../submissions/8c865934.md) |

At the Base Product record size of [71,544](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/020/#id=2ea797fe-58df-4074-aeb7-db9b24de5702&bytes=71544) bytes, Baker272 · [2ea797fe](../submissions/2ea797fe.md) uses 71,424 bytes and 598,074,524 cycles. [Compare the Product result and its different price test](score-history.md#match-the-scoring-rule-first) before interpreting the gap. At **80 KiB**, all three Pareto choices held at yukonautominer · [c11398f2](../submissions/c11398f2.md), Baker272 · [f975c880](../submissions/f975c880.md) and piyushjha0409 · [8c865934](../submissions/8c865934.md) respectively.

### Four accepted results that miss the boundary

Each of these fits the indicated limit. A faster accepted result fits too. All comparisons use the full snapshot, including results that arrived later in the window.

| Price | Accepted | Byte limit | Fastest fit | Extra cycles |
|---|---|---:|---|---:|
| 64→32 | GumbiiDigital · [45d50668](../submissions/45d50668.md) | 66,736 | GumbiiDigital · [945c5541](../submissions/945c5541.md) | 1,113 |
| 64→32 | GumbiiDigital · [b6069c09](../submissions/b6069c09.md) | 66,736 | GumbiiDigital · [945c5541](../submissions/945c5541.md) | 985 |
| 96→32 | GumbiiDigital · [64e71294](../submissions/64e71294.md) | 69,353 | GumbiiDigital · [657b64b1](../submissions/657b64b1.md) | 96 |
| 96→32 | GumbiiDigital · [b79b3ddb](../submissions/b79b3ddb.md) | 69,353 | GumbiiDigital · [657b64b1](../submissions/657b64b1.md) | 14 |

The Base, 64→32 and 96→32 frontiers still contain 34, 10 and 23 IDs. One ID changed on each. The unrestricted fastest results held on all three.

## Reader corrections for 001 and 002

In 001, `bytes=81,920` could silently select the unrestricted Base Pareto answer. A pasted 13-digit value could also be truncated. In 002 a hand-edited key such as `BYTES=0` could still show an unrestricted comparison. In 019 these inputs suppress the budget result and the share link. Use lowercase `bytes` once with 1 to 12 digits and no separators. [Check the intended 80 KiB result](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/020/#id=c11398f2-7943-46ae-b57d-76b98c0983f9&bytes=81920). To remove the cap, omit the key or clear the field.

## How to repeat it

Choose one track and a byte budget. Filter eligible accepted IDs. Minimize cycles within that set and list all rows matching the minimum. For a full tradeoff curve retain every pair that no other eligible pair dominates. A byte cap alone is monotone, so any point that dominates a fitting point also fits. An eligibility rule about source or origin can remove a dominating record, which is why the reader starts from all accepted rows.

For a budget below the smallest recorded proof, the correct answer is “no observed fit”. The data do not establish a minimum possible proof size. [The skyline operation](../papers/skyline2001.md) explains why dropping a single dimension changes the question. [Reproduce the query](../overview/02-reproduce.md).

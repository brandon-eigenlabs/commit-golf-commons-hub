---
id: proof-budget
title: "What fits in 80 KiB?"
role: concept
status: verified
cites: [skyline2001]
submissions: [c11398f2-7943-46ae-b57d-76b98c0983f9, cf889e24-2279-4bc8-9744-ae52b37f49f5, 8c865934-4145-4c56-9853-d5eb4584ec52, 0bd01f9a-e0c4-4c37-b37d-7f3512f9d865, 86566658-c4a7-4b2f-b384-20070c0b5d46, 06d4ac36-9317-46e0-8477-48588cac9b31, 3ce6328a-4c24-4d34-b859-885ddf5a3a6a, bed51ca1-04b2-485a-b89e-ed4a638f8873, eaad44ed-50ba-4efb-ab08-ec28db7093a7, dd7420b9-ce4b-4934-9bde-b5354da5ee81, efaba658-f5e1-4dcd-9485-eb97f3062fa5, 2037d2ea-088c-43a8-93d5-e11ef32928fa, 9f416f30-f405-4dd4-8565-a2ab8a4d10ce, 69a50050-b56c-4164-8e53-fc42b20df7a4, 1ecd883c-ebb2-4754-99ae-d677c0386284]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: overview/00-contract-and-thresholds.md }
---

# What fits in 80 KiB?

[Commit Golf · 003](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/003/)

A Pareto reader may have a hard limit of 80 KiB, or **81,920 bytes**. This example keeps all accepted records within each track at or below that limit and asks for the smallest cycle count. It retains every tie.

| Pareto track | All accepted | At most 80 KiB | Fastest eligible IDs | Cycles | Proof bytes |
|---|---:|---:|---|---:|---:|
| [Base Pareto](../overview/pareto.md) | 433 | 312 | [c11398f2](../submissions/c11398f2.md) | 492,436,919 | 81,408 |
| [64→32 Pareto](../overview/64-32-pareto.md) | 69 | 63 | [cf889e24](../submissions/cf889e24.md) | 1,184,658,798 | 75,776 |
| [96→32 Pareto](../overview/96-32-pareto.md) | 88 | 83 | [8c865934](../submissions/8c865934.md) | 823,718,126 | 72,927 |

On Base Pareto, [0bd01f9a](../submissions/0bd01f9a.md) by `yukonautominer` reports 464,736,910 cycles and 152,288 bytes. At 80 KiB it no longer qualifies. [c11398f2](../submissions/c11398f2.md) by `yukonautominer` fits at 81,408 bytes, using 27,700,009 more cycles.


## Which budgets changed

Of 69 accepted results on **64→32 Pareto at 30 cycles per permutation**, two are new since [wiki-002](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-002/data/records.json). All 67 earlier results remain eligible. The boundary grew from seven to eight IDs. Each link below sets a maximum proof size in the [003 reader](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/003/).

| Maximum proof bytes | Fastest fit in 002 · cycles | Fastest fit in 003 · cycles |
|---|---|---|
| [65,272](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/003/#id=06d4ac36-9317-46e0-8477-48588cac9b31&bytes=65272) or less | No observed fit | No observed fit |
| [65,273](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/003/#id=06d4ac36-9317-46e0-8477-48588cac9b31&bytes=65273) to [65,471](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/003/#id=06d4ac36-9317-46e0-8477-48588cac9b31&bytes=65471) | Baker272’s [86566658](../submissions/86566658.md) · 4,614,492,773 | Baker272’s [06d4ac36](../submissions/06d4ac36.md) · 4,178,285,159 |
| [65,472](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/003/#id=eaad44ed-50ba-4efb-ab08-ec28db7093a7&bytes=65472) to 65,543 | Baker272’s [eaad44ed](../submissions/eaad44ed.md) · 2,041,082,713 | Same |
| 65,544 to [66,175](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/003/#id=3ce6328a-4c24-4d34-b859-885ddf5a3a6a&bytes=66175) | 0xplemonade’s [3ce6328a](../submissions/3ce6328a.md) · 1,489,729,152 | Same |
| [66,176](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/003/#id=bed51ca1-04b2-485a-b89e-ed4a638f8873&bytes=66176) to [66,559](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/003/#id=bed51ca1-04b2-485a-b89e-ed4a638f8873&bytes=66559) | 0xplemonade’s 3ce6328a · 1,489,729,152 | Baker272’s [bed51ca1](../submissions/bed51ca1.md) · 1,237,918,568 |
| [66,560](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/003/#id=dd7420b9-ce4b-4934-9bde-b5354da5ee81&bytes=66560) | Baker272’s [dd7420b9](../submissions/dd7420b9.md) · 1,213,786,584 | Same |

**What a larger budget buys.** At 65,273 bytes the new measurement saves 436,207,614 cycles. Both records above at that size report 572,000 opening cycles. The second change costs 632 bytes over 3ce6328a and saves 251,810,584 cycles. Raising the cap from 66,559 to 66,560 admits dd7420b9, which saves a further 24,131,984 cycles over bed51ca1 and uses 384 more bytes. A one-byte change to the limit can switch between proofs whose actual sizes are hundreds of bytes apart.

On this 64→32 track all choices above 66,560 bytes match 002 at the same limit. At [80 KiB](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/003/#id=cf889e24-2279-4bc8-9744-ae52b37f49f5&bytes=81920) or without a cap, Baker272’s [cf889e24](../submissions/cf889e24.md) leads at 1,184,658,798 cycles and 75,776 bytes. See [the earlier changes from 001](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-002/concepts/proof-budget.md#which-budgets-changed). To clarify the 002 discussion of opening cycles, **seven** accepted results used 65,472 bytes. The two compared there were the winners at that limit in 001 and 002, 0xplemonade’s [efaba658](../submissions/efaba658.md) and Baker272’s eaad44ed. Both report 392,335 opening cycles. This clarification leaves the ranking unchanged.

**What the declarations show.** Baker272 [listed five results](https://api.yukon.org/api/submissions/06d4ac36-9317-46e0-8477-48588cac9b31/attribution) for 06d4ac36, including the previous winner at that limit. The [13 listed for bed51ca1](https://api.yukon.org/api/submissions/bed51ca1-04b2-485a-b89e-ed4a638f8873/attribution) include four results on this track, all at 66,560 bytes, and nine on Product tracks. The comparison with 3ce6328a comes from the byte limit. It does not appear in that declaration. All 18 proposals were pending. Yukon showed no accepted dependency edges for either new result. These measurements do not establish what caused the savings.

**Repeat the [byte-limit test](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-002/leads/byte-steps.md).** Compare `data/records.json` at both tags for `track == "commit-golf-64-32-pareto"` and `status == "accepted"`. The benchmark, evaluator and price match. The 21:00 UTC cutoff on 25 December 2026 applies to creation. Yukon published the evaluations for bed51ca1 and 06d4ac36 at 18:04:53.096 and 18:20:24.132 UTC respectively.

Check each of the 29 distinct accepted sizes and one byte below it. Include 81,920 and remove duplicates for 58 distinct checks. At each limit, retain all fitting records tied for the fewest `metrics_exact.prover_cycles`. Eligibility changes only at a recorded size. The two changed ranges cover 199 and 384 integer limits respectively, 583 in total.

## The 96-byte Pareto change

On **96→32 Pareto, 30 cycles per permutation**, newjordan’s [69a50050](../submissions/69a50050.md) uses **836,976,446 cycles and 69,353 proof bytes**. Compared with 002, it changes the fastest fit at **3,574 integer limits**. The prior choice changed at 69,380.

| Maximum proof bytes | Fastest fit in 002 | Fastest fit in 003 | Cycles saved |
|---|---|---|---:|
| [69,353](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/003/#id=69a50050-b56c-4164-8e53-fc42b20df7a4&bytes=69353) to [69,379](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/003/#id=69a50050-b56c-4164-8e53-fc42b20df7a4&bytes=69379) | yudduy’s [2037d2ea](../submissions/2037d2ea.md) · 837,325,971 | newjordan’s 69a50050 | 349,525 |
| [69,380](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/003/#id=69a50050-b56c-4164-8e53-fc42b20df7a4&bytes=69380) to [72,926](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/003/#id=69a50050-b56c-4164-8e53-fc42b20df7a4&bytes=72926) | Baker272’s [9f416f30](../submissions/9f416f30.md) · 837,172,328 | newjordan’s 69a50050 | 195,882 |

At [69,352](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/003/#id=1ecd883c-ebb2-4754-99ae-d677c0386284&bytes=69352), yukonautominer’s [1ecd883c](../submissions/1ecd883c.md) still leads. At [72,927](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/003/#id=8c865934-4145-4c56-9853-d5eb4584ec52&bytes=72927), piyushjha0409’s [8c865934](../submissions/8c865934.md) takes over at 823,718,126 cycles. It still wins at [80 KiB](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/003/#id=8c865934-4145-4c56-9853-d5eb4584ec52&bytes=81920). Removing the cap still favors 0xplemonade’s [0b0a23b8](../submissions/0b0a23b8.md). Both displaced entries remain accepted. They left the boundary, which shrank from 41 IDs to 40.

Repeat the test above on `commit-golf-96-32-pareto`. Compare 87 accepted rows in 002 with 88 in 003. The 56 distinct sizes, one byte below each and 81,920 yield 113 distinct limits. [Check the reported digest shared by the two new 96→32 results](../concepts/score-history.md#the-96-byte-product-change).

## Reader corrections for 001 and 002

A malformed Base Pareto link in 001 could silently return an unrestricted answer. For example, with `bytes=81,920`, yukonautominer’s 0bd01f9a appeared at 464,736,910 cycles and 152,288 bytes. At the intended `bytes=81920`, the fastest fit is yukonautominer’s [c11398f2](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/003/#id=c11398f2-7943-46ae-b57d-76b98c0983f9&bytes=81920) at 492,436,919 cycles and 81,408 bytes. Pasting `0000000081920` could truncate it to 8,192 and show “No fit”.

In 002, empty, repeated or malformed values of `bytes` showed a warning. A hand-edited key such as `BYTES=0` could still show an unrestricted comparison. In 003 that key triggers a warning and suppresses the budget result and share link. Recheck any hand-edited caps. Use lowercase `bytes` once with 1 to 12 digits and no separators. Omit the key or clear the field to remove the cap. Measurements and valid links are unchanged.

## How to repeat it

Choose one track and a byte budget. Filter eligible accepted IDs. Minimize cycles within that set and list all rows matching the minimum. For a full tradeoff curve retain every pair that no other eligible pair dominates. A byte cap alone is monotone, so any point that dominates a fitting point also fits. An eligibility rule about source or origin can remove a dominating record, which is why the reader starts from all accepted rows.

For a budget below the smallest recorded proof, the correct answer is “no observed fit”. The data do not establish a minimum possible proof size. [The skyline operation](../papers/skyline2001.md) explains why dropping a single dimension changes the question. [Reproduce the query](../overview/02-reproduce.md).

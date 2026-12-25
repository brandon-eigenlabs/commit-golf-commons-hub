---
id: proof-budget
title: "What fits in 80 KiB?"
role: concept
status: verified
cites: [skyline2001]
submissions: [c11398f2-7943-46ae-b57d-76b98c0983f9, cf889e24-2279-4bc8-9744-ae52b37f49f5, 8c865934-4145-4c56-9853-d5eb4584ec52, 0bd01f9a-e0c4-4c37-b37d-7f3512f9d865, f2dc142f-0307-48a6-90ad-218790efd1d0, 86566658-c4a7-4b2f-b384-20070c0b5d46, eaad44ed-50ba-4efb-ab08-ec28db7093a7, efaba658-f5e1-4dcd-9485-eb97f3062fa5, fa2ef3cf-c835-45b4-a5cd-659e0215cb48, 3ce6328a-4c24-4d34-b859-885ddf5a3a6a, 97fc9f3f-2041-42b7-afcc-b6b102ed566f, ef59eac5-c23c-42db-a6b8-e9fef2a52baf, a510e614-a8cc-4cc3-bed9-fe3ed9beed4e]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: overview/00-contract-and-thresholds.md }
---

# What fits in 80 KiB?

[Commit Golf · 002](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/002/)

A Pareto reader may have a hard limit of 80 KiB, or **81,920 bytes**. This example keeps all accepted records within each track at or below that limit and asks for the smallest cycle count. It retains every tie.

| Pareto track | All accepted | At most 80 KiB | Fastest eligible IDs | Cycles | Proof bytes |
|---|---:|---:|---|---:|---:|
| [Base Pareto](../overview/pareto.md) | 433 | 312 | [c11398f2](../submissions/c11398f2.md) | 492,436,919 | 81,408 |
| [64→32 Pareto](../overview/64-32-pareto.md) | 67 | 61 | [cf889e24](../submissions/cf889e24.md) | 1,184,658,798 | 75,776 |
| [96→32 Pareto](../overview/96-32-pareto.md) | 87 | 82 | [8c865934](../submissions/8c865934.md) | 823,718,126 | 72,927 |

On Base Pareto, [0bd01f9a](../submissions/0bd01f9a.md) by `yukonautominer` reports 464,736,910 cycles and 152,288 bytes. At 80 KiB it no longer qualifies. [c11398f2](../submissions/c11398f2.md) by `yukonautominer` fits at 81,408 bytes, using 27,700,009 more cycles.


## Which budgets changed

On **64→32 Pareto at 30 cycles per permutation**, the fewest-cycle choice changed in three ranges between [wiki-001](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-001/data/records.json) and [wiki-002](../data/records.json). Baker272 added three native results. The boundary grew from six to seven entries. Two former boundary entries remain accepted but now have a faster alternative of the same size.

| Maximum proof bytes | Fewest cycles in 001 | Fewest cycles in 002 |
|---|---|---|
| [65,272](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/002/#id=86566658-c4a7-4b2f-b384-20070c0b5d46&bytes=65272) or less | No observed fit | No observed fit |
| [65,273](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/002/#id=86566658-c4a7-4b2f-b384-20070c0b5d46&bytes=65273) to [65,471](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/002/#id=86566658-c4a7-4b2f-b384-20070c0b5d46&bytes=65471) | sean-regents’ [f2dc142f](../submissions/f2dc142f.md) · 6,543,671,747 | Baker272’s [86566658](../submissions/86566658.md) · 4,614,492,773 |
| [65,472](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/002/#id=eaad44ed-50ba-4efb-ab08-ec28db7093a7&bytes=65472) to [65,543](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/002/#id=eaad44ed-50ba-4efb-ab08-ec28db7093a7&bytes=65543) | 0xplemonade’s [efaba658](../submissions/efaba658.md) · 2,417,128,273 | Baker272’s [eaad44ed](../submissions/eaad44ed.md) · 2,041,082,713 |
| [65,544](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/002/#id=3ce6328a-4c24-4d34-b859-885ddf5a3a6a&bytes=65544) | 0xplemonade’s [3ce6328a](https://api.yukon.org/api/submissions/3ce6328a-4c24-4d34-b859-885ddf5a3a6a) · 1,489,729,152 | Same |
| [75,775](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/002/#id=97fc9f3f-2041-42b7-afcc-b6b102ed566f&bytes=75775) | sean-regents’ [97fc9f3f](../submissions/97fc9f3f.md) · 1,196,096,831 | Same |
| [75,776](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/002/#id=cf889e24-2279-4bc8-9744-ae52b37f49f5&bytes=75776) and above, including [81,920](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/002/#id=cf889e24-2279-4bc8-9744-ae52b37f49f5&bytes=81920) | sean-regents’ [97fc9f3f](../submissions/97fc9f3f.md) · 1,196,096,831 | Baker272’s [cf889e24](../submissions/cf889e24.md) · 1,184,658,798 |

**How much does 80 KiB buy?** The new choice uses 75,776 bytes, leaving 6,144 bytes unused at 80 KiB. Against the earlier best **under the limit**, it saves **11,438,033 cycles** at the cost of **9,040 bytes**. The previous choice uses 66,736 bytes and still leads from there through 75,775. Both remain on the boundary.

**Why a same-size comparison gives a different answer.** Among the four earlier results at exactly 75,776 bytes, espitau’s [ef59eac5](https://api.yukon.org/api/submissions/ef59eac5-c23c-42db-a6b8-e9fef2a52baf) was fastest at 1,201,431,918 cycles. Subtracting the new cost gives 16,773,120 cycles. Using that as the gain for an 80 KiB reader would overstate the saving by **5,335,087 cycles**. The smaller 97fc9f3f was already faster and eligible.

**Why the other two ranges cover 271 integer limits.** The first 199 limits include 65,321 bytes, where yudduy’s [fa2ef3cf](https://api.yukon.org/api/submissions/fa2ef3cf-c835-45b4-a5cd-659e0215cb48) also fits but uses 6,543,675,747 cycles. At 65,472 bytes the next two competing records fit. That comparison covers 72 limits. At 65,544 bytes 3ce6328a fits and beats both additions. The answer stays unchanged between editions until 75,776. Below 65,273 bytes the reader still shows a row for context. Check for “No observed proof fits”.

The two 65,273-byte entries each report 572,000 opening cycles. The two 65,472-byte entries each report 392,335. For these two comparisons, subtracting commitment cycles gives the same saving as subtracting total cycles, **1,929,178,974** and **376,045,560** respectively. These are differences in recorded costs. The measurements alone cannot establish their cause or independent replication.

**What Baker272 declared.** The [first declaration](https://api.yukon.org/api/submissions/86566658-c4a7-4b2f-b384-20070c0b5d46/attribution) lists f2dc142f and its three declared dependencies. The [second](https://api.yukon.org/api/submissions/eaad44ed-50ba-4efb-ab08-ec28db7093a7/attribution) lists ten records including efaba658. Two of the first four and four of the second ten are on Base Pareto at eight cycles per permutation. The [third declaration](https://api.yukon.org/api/submissions/cf889e24-2279-4bc8-9744-ae52b37f49f5/attribution) names all four prior 75,776-byte results on this track and hybridnoise’s [a510e614](https://api.yukon.org/api/submissions/a510e614-a8cc-4cc3-bed9-fe3ed9beed4e) on 64→32 Product. Only results on this 30-cycle Pareto track enter the table. All 19 proposed additions were pending. Yukon showed no accepted dependency edge for any of the three results.

**Repeat the [test proposed in 001](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-001/leads/byte-steps.md).** Compare `data/records.json` at both tags. Keep `track == "commit-golf-64-32-pareto"` and `status == "accepted"`. All 64 earlier accepted results remain. The 17:00 UTC cutoff on 25 December 2026 applies to creation. Yukon published the three new measurements at 15:52:50.700, 16:28:00.277 and 16:55:42.158 UTC. All three were available when the listings were captured.

The benchmark, active evaluator and price match across both snapshots. At each of 28 distinct accepted sizes in the union, check that limit and one byte less. Add 81,920 and remove duplicates for 56 checks. In each snapshot, keep all fitting rows tied at the lowest `metrics_exact.prover_cycles`. Eligible sets can change only at a recorded size. The [next test](../leads/byte-steps.md) uses the same rule.

## Reader correction for 001

The 001 reader could silently drop a malformed byte limit from a hand-edited link. For example, on **Base Pareto** with record `0bd01f9a`, writing `bytes=81,920` with a comma showed the unrestricted result, 464,736,910 cycles at 152,288 bytes. With the intended `bytes=81920` limit, the best observed result is [c11398f2](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/002/#id=c11398f2-7943-46ae-b57d-76b98c0983f9&bytes=81920) at 492,436,919 cycles and 81,408 bytes. Both entries are by yukonautominer. The three changed intervals above concern a different price.

Pasting a limit longer than 12 characters into 001 could also drop the last digits. For example, `0000000081920` became 8,192 bytes and gave “No fit”.

In 002 a missing, repeated or invalid value for `bytes` in a Pareto link gives a warning and no budget result. The input field rejects overlong values without truncating them. Enter 1 to 12 digits without separators to restore the comparison, or clear the field for no limit. Use the reader’s **Permalink** to share. This correction concerns the reader. It leaves the 001 measurements and correctly formed links unchanged.

## How to repeat it

Choose one track and a byte budget. Filter eligible accepted IDs. Minimize cycles within that set and list all rows matching the minimum. For a full tradeoff curve retain every pair that no other eligible pair dominates. A byte cap alone is monotone, so any point that dominates a fitting point also fits. An eligibility rule about source or origin can remove a dominating record, which is why the reader starts from all accepted rows.

For a budget below the smallest recorded proof, the correct answer is “no observed fit”. The data do not establish a minimum possible proof size. [The skyline operation](../papers/skyline2001.md) explains why dropping a single dimension changes the question. [Reproduce the query](../overview/02-reproduce.md).

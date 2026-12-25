---
id: byte-steps
title: "Measure what one more byte admits"
role: lead
status: active-lead
cites: [skyline2001]
submissions: [0bd01f9a-e0c4-4c37-b37d-7f3512f9d865, cf889e24-2279-4bc8-9744-ae52b37f49f5, 0b0a23b8-9360-457f-9f7c-de6eceba3383, 86566658-c4a7-4b2f-b384-20070c0b5d46, 06d4ac36-9317-46e0-8477-48588cac9b31, 3ce6328a-4c24-4d34-b859-885ddf5a3a6a, bed51ca1-04b2-485a-b89e-ed4a638f8873, eaad44ed-50ba-4efb-ab08-ec28db7093a7, dd7420b9-ce4b-4934-9bde-b5354da5ee81, 2037d2ea-088c-43a8-93d5-e11ef32928fa, 9f416f30-f405-4dd4-8565-a2ab8a4d10ce, 69a50050-b56c-4164-8e53-fc42b20df7a4, 1ecd883c-ebb2-4754-99ae-d677c0386284, 8c865934-4145-4c56-9853-d5eb4584ec52]
relations:
  - { rel: derives-from, target: concepts/proof-budget.md }
---

# Measure what one more byte admits

[Commit Golf · 003](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/003/)

**active-lead** · The next accepted result could change only a narrow range of byte limits while leaving the boundary count and the fastest result at 80 KiB unchanged.

**Observed in 003.** [Two ranges changed since 002](../concepts/proof-budget.md#which-budgets-changed) on 64→32 Pareto at 30 cycles per permutation. The fastest fit changed at 583 integer limits. The boundary grew from seven to eight IDs while the answer at 80 KiB held. On [96→32 Pareto](../concepts/proof-budget.md#the-96-byte-pareto-change), newjordan’s 69a50050 changed the answer at 3,574 limits. The boundary shrank from 41 to 40. The 80 KiB answer held again. Neither comparison tests an unchanged boundary count. Use 003 as the next reference and retain the exact limits and all ties.

## Run the comparison

Freeze one Pareto track and compare two complete captures. Check budgets equal to every distinct proof length and one byte below each, plus 81,920. For each budget record the minimum cycles and all tied IDs. Report every changed interval and its endpoints. Check both neighboring limits.

**Required evidence.** Two accepted tables of the same track and comparable measurements. This is an offline comparison. The number of budget probes is at most twice the number of rows plus one.

**Stop when** the evaluation contract differs or either table is incomplete. Otherwise stop after all breakpoints are checked. Record equal minima with different IDs as a credit change.

## Limit of this test

An empty interval of observed costs gives no lower bound on other submissions. A change in price or origin can invalidate the comparison. Repeat when the track settles another result or a contract change is reconciled.

[Why this test](../concepts/proof-budget.md) · [0bd01f9a](../submissions/0bd01f9a.md) · [cf889e24](../submissions/cf889e24.md) · [0b0a23b8](../submissions/0b0a23b8.md) · [86566658](../submissions/86566658.md) · [06d4ac36](../submissions/06d4ac36.md) · [3ce6328a](../submissions/3ce6328a.md) · [bed51ca1](../submissions/bed51ca1.md) · [eaad44ed](../submissions/eaad44ed.md) · [dd7420b9](../submissions/dd7420b9.md) · [2037d2ea](../submissions/2037d2ea.md) · [9f416f30](../submissions/9f416f30.md) · [69a50050](../submissions/69a50050.md) · [1ecd883c](../submissions/1ecd883c.md) · [8c865934](../submissions/8c865934.md) · [Report the result](../COMMONS.md#contribute-back)

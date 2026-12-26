---
id: byte-steps
title: "Measure what one more byte admits"
role: lead
status: active-lead
cites: [skyline2001]
submissions: [0bd01f9a-e0c4-4c37-b37d-7f3512f9d865, cf889e24-2279-4bc8-9744-ae52b37f49f5, 0b0a23b8-9360-457f-9f7c-de6eceba3383, cac21879-3186-4b52-8049-2c6072258f23, 9e9704ee-8bb8-4344-b0ca-6dfe1be5c382, 6de36883-7f31-41f8-a012-9ebbcdf7625a, da46883c-9e0c-474e-b44b-8adbb8abf657, 09a38554-3324-4024-b686-a750c3e95313, bb6de4f3-340f-44a5-aaae-d126b574bfa0, 5d48bd82-d867-4219-907b-75817c355528, 1f35a173-e493-4b7e-8959-87dc00270080, a43cf634-ae4e-46e2-b79e-9f4f0b10571b, aaf413a0-9486-4f7d-a6c2-89fda1830423, fe0f40bb-85aa-42c4-8f63-c9ac78b48308, 69a50050-b56c-4164-8e53-fc42b20df7a4, 6119e1db-79d2-4e1a-aa79-fced852505aa, eaad44ed-50ba-4efb-ab08-ec28db7093a7, 0d903ae1-f74b-47ea-b0d0-a2649ad94826, 098f2d4e-bd64-4e0c-b24f-c38d3e983308, ff4ece14-0e0f-466b-808e-71708af6d872, 306d9934-0bde-4a74-851b-120f3da518c0, 725b67d6-b880-48ab-94a5-ab69ef9b45a4, 1ecd883c-ebb2-4754-99ae-d677c0386284, 8c865934-4145-4c56-9853-d5eb4584ec52, 26f4e5a0-2ebf-4e77-a282-035cb611c29c]
relations:
  - { rel: derives-from, target: concepts/proof-budget.md }
---

# Measure what one more byte admits

[Commit Golf · 007](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/007/)

**active-lead** · A new result could replace an earlier choice over part of the budget range while the boundary count and the fastest result at 80 KiB both hold. Check the actual IDs even when these summaries stay stable.

**Observed in 007.** [Compare 65,536 and 65,544 bytes](../concepts/proof-budget.md#which-budgets-changed) on Base and 64→32. Test both sides of 71,680 on 64→32 as well. All three 80 KiB choices stayed the same.

## Run the comparison

Freeze one Pareto track and compare two complete captures. Check budgets equal to every distinct proof length and one byte below each, plus 81,920. For each budget record the minimum cycles and all tied IDs. Report every changed interval and its endpoints. Check both neighboring limits.

**Required evidence.** Two accepted tables of the same track and comparable measurements. This is an offline comparison. The number of budget probes is at most twice the number of rows plus one.

**Stop when** the evaluation contract differs or either table is incomplete. Otherwise stop after all breakpoints are checked. Record equal minima with different IDs as a credit change.

## Limit of this test

An empty interval of observed costs gives no lower bound on other submissions. A change in price or origin can invalidate the comparison. Repeat when the track settles another result or a contract change is reconciled.

[Why this test](../concepts/proof-budget.md) · [0bd01f9a](../submissions/0bd01f9a.md) · [cf889e24](../submissions/cf889e24.md) · [0b0a23b8](../submissions/0b0a23b8.md) · [cac21879](../submissions/cac21879.md) · [9e9704ee](../submissions/9e9704ee.md) · [6de36883](../submissions/6de36883.md) · [da46883c](../submissions/da46883c.md) · [09a38554](../submissions/09a38554.md) · [bb6de4f3](../submissions/bb6de4f3.md) · [5d48bd82](../submissions/5d48bd82.md) · [1f35a173](../submissions/1f35a173.md) · [a43cf634](../submissions/a43cf634.md) · [aaf413a0](../submissions/aaf413a0.md) · [fe0f40bb](../submissions/fe0f40bb.md) · [69a50050](../submissions/69a50050.md) · [6119e1db](../submissions/6119e1db.md) · [eaad44ed](../submissions/eaad44ed.md) · [0d903ae1](../submissions/0d903ae1.md) · [098f2d4e](../submissions/098f2d4e.md) · [ff4ece14](../submissions/ff4ece14.md) · [306d9934](../submissions/306d9934.md) · [725b67d6](../submissions/725b67d6.md) · [cf889e24](../submissions/cf889e24.md) · [1ecd883c](../submissions/1ecd883c.md) · [8c865934](../submissions/8c865934.md) · [26f4e5a0](../submissions/26f4e5a0.md) · [Report the result](../COMMONS.md#contribute-back)

---
id: byte-steps
title: "Measure what one more byte admits"
role: lead
status: active-lead
cites: [skyline2001]
submissions: [0bd01f9a-e0c4-4c37-b37d-7f3512f9d865, cf889e24-2279-4bc8-9744-ae52b37f49f5, 0b0a23b8-9360-457f-9f7c-de6eceba3383, 306d9934-0bde-4a74-851b-120f3da518c0, d6135ef6-011c-4b8a-adbd-ba545aeeb1fe, 09a38554-3324-4024-b686-a750c3e95313, 26f4e5a0-2ebf-4e77-a282-035cb611c29c, 725b67d6-b880-48ab-94a5-ab69ef9b45a4, 97fc9f3f-2041-42b7-afcc-b6b102ed566f, a43cf634-ae4e-46e2-b79e-9f4f0b10571b, 5d48bd82-d867-4219-907b-75817c355528, 06d4ac36-9317-46e0-8477-48588cac9b31, eaad44ed-50ba-4efb-ab08-ec28db7093a7]
relations:
  - { rel: derives-from, target: concepts/proof-budget.md }
---

# Measure what one more byte admits

[Commit Golf · 004](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/004/)

**active-lead** · A new result could replace an earlier choice over part of the budget range while the boundary count and the fastest result at 80 KiB both hold. Check the actual IDs even when these summaries stay stable.

**Observed in 004.** [Three counterexamples to using the count alone](../concepts/proof-budget.md#which-budgets-changed) came from Base and 64→32. The fastest fits changed at 4,641 and 9,239 integer byte limits respectively. The latter span two separate intervals. Both boundary counts and both 80 KiB answers held. Repeat from 004 to check the next change, including tied IDs.

## Run the comparison

Freeze one Pareto track and compare two complete captures. Check budgets equal to every distinct proof length and one byte below each, plus 81,920. For each budget record the minimum cycles and all tied IDs. Report every changed interval and its endpoints. Check both neighboring limits.

**Required evidence.** Two accepted tables of the same track and comparable measurements. This is an offline comparison. The number of budget probes is at most twice the number of rows plus one.

**Stop when** the evaluation contract differs or either table is incomplete. Otherwise stop after all breakpoints are checked. Record equal minima with different IDs as a credit change.

## Limit of this test

An empty interval of observed costs gives no lower bound on other submissions. A change in price or origin can invalidate the comparison. Repeat when the track settles another result or a contract change is reconciled.

[Why this test](../concepts/proof-budget.md) · [0bd01f9a](../submissions/0bd01f9a.md) · [cf889e24](../submissions/cf889e24.md) · [0b0a23b8](../submissions/0b0a23b8.md) · [306d9934](../submissions/306d9934.md) · [d6135ef6](../submissions/d6135ef6.md) · [09a38554](../submissions/09a38554.md) · [26f4e5a0](../submissions/26f4e5a0.md) · [725b67d6](../submissions/725b67d6.md) · [97fc9f3f](../submissions/97fc9f3f.md) · [a43cf634](../submissions/a43cf634.md) · [5d48bd82](../submissions/5d48bd82.md) · [06d4ac36](../submissions/06d4ac36.md) · [eaad44ed](../submissions/eaad44ed.md) · [Report the result](../COMMONS.md#contribute-back)

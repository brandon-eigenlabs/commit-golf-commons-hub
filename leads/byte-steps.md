---
id: byte-steps
title: "Measure what one more byte admits"
role: lead
status: active-lead
cites: [skyline2001]
submissions: [0bd01f9a-e0c4-4c37-b37d-7f3512f9d865, cf889e24-2279-4bc8-9744-ae52b37f49f5, 0b0a23b8-9360-457f-9f7c-de6eceba3383, 306d9934-0bde-4a74-851b-120f3da518c0, 09a38554-3324-4024-b686-a750c3e95313, 718261f2-ec44-4c27-b854-6b7489393f91]
relations:
  - { rel: derives-from, target: concepts/proof-budget.md }
---

# Measure what one more byte admits

[Commit Golf · 006](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/006/)

**active-lead** · A new result could replace an earlier choice over part of the budget range while the boundary count and the fastest result at 80 KiB both hold. Check the actual IDs even when these summaries stay stable.

**Observed in 006.** The Base Product change left every Pareto answer intact. [Try the neighboring limits](../concepts/proof-budget.md#which-budgets-changed) at 72,158, 72,159 and 72,160 bytes.

## Run the comparison

Freeze one Pareto track and compare two complete captures. Check budgets equal to every distinct proof length and one byte below each, plus 81,920. For each budget record the minimum cycles and all tied IDs. Report every changed interval and its endpoints. Check both neighboring limits.

**Required evidence.** Two accepted tables of the same track and comparable measurements. This is an offline comparison. The number of budget probes is at most twice the number of rows plus one.

**Stop when** the evaluation contract differs or either table is incomplete. Otherwise stop after all breakpoints are checked. Record equal minima with different IDs as a credit change.

## Limit of this test

An empty interval of observed costs gives no lower bound on other submissions. A change in price or origin can invalidate the comparison. Repeat when the track settles another result or a contract change is reconciled.

[Why this test](../concepts/proof-budget.md) · [0bd01f9a](../submissions/0bd01f9a.md) · [cf889e24](../submissions/cf889e24.md) · [0b0a23b8](../submissions/0b0a23b8.md) · [306d9934](../submissions/306d9934.md) · [09a38554](../submissions/09a38554.md) · [718261f2](../submissions/718261f2.md) · [Report the result](../COMMONS.md#contribute-back)

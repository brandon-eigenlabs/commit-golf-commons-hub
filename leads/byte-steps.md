---
id: byte-steps
title: "Measure what one more byte admits"
role: lead
status: active-lead
cites: [skyline2001]
submissions: [0bd01f9a-e0c4-4c37-b37d-7f3512f9d865, 97fc9f3f-2041-42b7-afcc-b6b102ed566f, 0b0a23b8-9360-457f-9f7c-de6eceba3383]
relations:
  - { rel: derives-from, target: concepts/proof-budget.md }
---

# Measure what one more byte admits

[Commit Golf · 001](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/001/)

**active-lead** · A newly published pair could change the fastest observed result in only a narrow interval of byte budgets.

## Run the comparison

Freeze one Pareto track and compare two complete captures. Check budgets equal to every distinct proof length and one byte below each, plus 81,920. For each budget record the minimum cycles and all tied IDs. Report the first changed interval and its endpoints.

**Required evidence.** Two accepted tables of the same track and comparable measurements. This is an offline comparison. The number of budget probes is at most twice the number of rows plus one.

**Stop when** the evaluation contract differs or either table is incomplete. Otherwise stop after all breakpoints are checked. Record equal minima with different IDs as a credit change.

## Limit of this test

An empty interval of observed costs gives no lower bound on other submissions. A change in price or origin can invalidate the comparison. Repeat when the track settles another result or a contract change is reconciled.

[Why this test](../concepts/proof-budget.md) · [0bd01f9a](../submissions/0bd01f9a.md) · [97fc9f3f](../submissions/97fc9f3f.md) · [0b0a23b8](../submissions/0b0a23b8.md) · [Report the result](../COMMONS.md#contribute-back)

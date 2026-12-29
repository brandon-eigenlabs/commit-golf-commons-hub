---
id: byte-steps
title: "Measure what one more byte admits"
role: lead
status: active-lead
cites: [skyline2001]
submissions: [6484af4b-e228-4644-aa7f-08fc70e648c2, f975c880-f102-46dc-aa12-e1354b1d0b54, 876aef01-419d-4bf5-81dc-47c90a227688, 26f4e5a0-2ebf-4e77-a282-035cb611c29c, 4188f8e6-de24-400c-a078-50ddd9dc9ab5, c11398f2-7943-46ae-b57d-76b98c0983f9, 078a85bc-c34d-4fa7-962a-53ef33c4242e, 754d973d-274d-48bb-9f7a-eb58bb82244f, 6af8ee0a-087d-48fd-8995-f328dfd026fe, d01a26a7-2a51-4737-85cb-fbb8f81bd8df, 049d426c-0295-429a-8721-7dc7dfb9b37a, 8c865934-4145-4c56-9853-d5eb4584ec52, d675700d-9749-4757-8fd1-5f540624cd93, fc2cdaf7-3ffb-4b8e-8f21-3440d4dbab4e, 98b47203-ee48-4b1c-a511-ca40fd3856c9, 5011b019-811a-4b41-bebd-a08bbb4bc4b1, 30438be6-3502-4e40-a609-05956a4e624c]
relations:
  - { rel: derives-from, target: concepts/proof-budget.md }
---

# Measure what one more byte admits

[Commit Golf · 014](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/014/)

**active-lead** · A new result could replace an earlier choice over part of the budget range while the boundary count and the fastest result at 80 KiB both hold. Check the actual IDs even when these summaries stay stable.

**Observed in 014.** [Check both neighbors](../concepts/proof-budget.md#which-budgets-changed). The 96→32 choice changed at all 3,574 integer limits from 69,353 through 72,926 bytes. At 72,927 bytes the previous choice at that limit still wins. The number of frontier entries held.

## Run the comparison

Freeze one Pareto track and compare two complete captures. Check budgets equal to every distinct proof length and one byte below each, plus 81,920. For each budget record the minimum cycles and all tied IDs. Report every changed interval and its endpoints. Check both neighboring limits.

**Required evidence.** Two accepted tables of the same track and comparable measurements. This is an offline comparison. The number of budget probes is at most twice the number of rows plus one.

**Stop when** the evaluation contract differs or either table is incomplete. Otherwise stop after all breakpoints are checked. Record equal minima with different IDs as a credit change.

## Limit of this test

An empty interval of observed costs gives no lower bound on other submissions. A change in price or origin can invalidate the comparison. Repeat when the track settles another result or a contract change is reconciled.

[Why this test](../concepts/proof-budget.md) · [6484af4b](../submissions/6484af4b.md) · [f975c880](../submissions/f975c880.md) · [876aef01](../submissions/876aef01.md) · [26f4e5a0](../submissions/26f4e5a0.md) · [4188f8e6](../submissions/4188f8e6.md) · [c11398f2](../submissions/c11398f2.md) · [078a85bc](../submissions/078a85bc.md) · [754d973d](../submissions/754d973d.md) · [6af8ee0a](../submissions/6af8ee0a.md) · [d01a26a7](../submissions/d01a26a7.md) · [049d426c](../submissions/049d426c.md) · [8c865934](../submissions/8c865934.md) · [d675700d](../submissions/d675700d.md) · [fc2cdaf7](../submissions/fc2cdaf7.md) · [98b47203](../submissions/98b47203.md) · [5011b019](../submissions/5011b019.md) · [30438be6](../submissions/30438be6.md) · [Report the result](../COMMONS.md#contribute-back)

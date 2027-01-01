---
id: byte-steps
title: "Measure what one more byte admits"
role: lead
status: active-lead
cites: [skyline2001]
submissions: [6484af4b-e228-4644-aa7f-08fc70e648c2, f975c880-f102-46dc-aa12-e1354b1d0b54, 876aef01-419d-4bf5-81dc-47c90a227688, 0ba2c780-462d-48c1-81ac-bf01f615b2f6, 2ea797fe-58df-4074-aeb7-db9b24de5702, c11398f2-7943-46ae-b57d-76b98c0983f9, 480f55ba-00ac-4f2f-8c3d-f3eb892ba992, 65e2f90b-e1f8-4b6c-acab-7d2040334a33, cace302d-e895-44bd-b575-01419f326aa4, 754d973d-274d-48bb-9f7a-eb58bb82244f, 9a45115a-51d7-4ee3-b291-ef10e59ce8e7, d675700d-9749-4757-8fd1-5f540624cd93, 8c865934-4145-4c56-9853-d5eb4584ec52, cd446e88-49cf-4898-a53f-14bf4bfff65d, 9358f3d0-4fa0-4c47-ba7f-9fd385354c1b, b90a1424-3a81-476a-828e-f466e8c0a0b6]
relations:
  - { rel: derives-from, target: concepts/proof-budget.md }
---

# Measure what one more byte admits

[Commit Golf · 024](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/024/)

**active-lead** · A new result could replace an earlier choice over part of the budget range while the boundary count and the fastest result at 80 KiB both hold. Check the actual IDs even when these summaries stay stable.

**Observed in 024.** [Compare adjacent limits](../concepts/proof-budget.md#which-budgets-changed). The 64→32 choice improved by 256 cycles from 66,736 up to and including 71,679 bytes. At 71,680 the fastest eligible result held.

## Run the comparison

Freeze one Pareto track and compare two complete captures. Check budgets equal to every distinct proof length and one byte below each, plus 81,920. For each budget record the minimum cycles and all tied IDs. Report every changed interval and its endpoints. Check both neighboring limits.

**Required evidence.** Two accepted tables of the same track and comparable measurements. This is an offline comparison. The number of budget probes is at most twice the number of rows plus one.

**Stop when** the evaluation contract differs or either table is incomplete. Otherwise stop after all breakpoints are checked. Record equal minima with different IDs as a credit change.

## Limit of this test

An empty interval of observed costs gives no lower bound on other submissions. A change in price or origin can invalidate the comparison. Repeat when the track settles another result or a contract change is reconciled.

[Why this test](../concepts/proof-budget.md) · [6484af4b](../submissions/6484af4b.md) · [f975c880](../submissions/f975c880.md) · [876aef01](../submissions/876aef01.md) · [0ba2c780](../submissions/0ba2c780.md) · [2ea797fe](../submissions/2ea797fe.md) · [c11398f2](../submissions/c11398f2.md) · [480f55ba](../submissions/480f55ba.md) · [65e2f90b](../submissions/65e2f90b.md) · [cace302d](../submissions/cace302d.md) · [754d973d](../submissions/754d973d.md) · [9a45115a](../submissions/9a45115a.md) · [d675700d](../submissions/d675700d.md) · [8c865934](../submissions/8c865934.md) · [cd446e88](../submissions/cd446e88.md) · [9358f3d0](../submissions/9358f3d0.md) · [b90a1424](../submissions/b90a1424.md) · [Report the result](../COMMONS.md#contribute-back)

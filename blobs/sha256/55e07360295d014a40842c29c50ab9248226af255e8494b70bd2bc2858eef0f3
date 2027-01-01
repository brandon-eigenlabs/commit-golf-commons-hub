---
id: byte-steps
title: "Measure what one more byte admits"
role: lead
status: active-lead
cites: [skyline2001]
submissions: [6484af4b-e228-4644-aa7f-08fc70e648c2, f975c880-f102-46dc-aa12-e1354b1d0b54, 876aef01-419d-4bf5-81dc-47c90a227688, 1f55ed9c-9731-4cf4-9aa9-f4115045a384, 0ba2c780-462d-48c1-81ac-bf01f615b2f6, 2ea797fe-58df-4074-aeb7-db9b24de5702, 1efade92-a1a8-47f0-acda-37d7b71ac09b, c11398f2-7943-46ae-b57d-76b98c0983f9, b5c70067-78c5-4937-9856-ea1910740b25, 704696b5-d2c1-426f-ae40-07748f970ae2, 4bc404bf-e7ea-4020-99bd-54d62cb2e696, 6e3fa603-97e7-41a4-90e3-984592422312, c7bd8776-60ed-43a6-bee0-70b3a8aaea19, 65e2f90b-e1f8-4b6c-acab-7d2040334a33, cace302d-e895-44bd-b575-01419f326aa4, 754d973d-274d-48bb-9f7a-eb58bb82244f, d3d47330-94b9-4fa4-8df6-b27fb5b9b2fd, 9a45115a-51d7-4ee3-b291-ef10e59ce8e7, d675700d-9749-4757-8fd1-5f540624cd93, 8c865934-4145-4c56-9853-d5eb4584ec52, 343898e8-518d-44a0-b2a4-80b73b12e058, af2d34b2-1d51-4c57-934f-0307e08d02ef, 9b1d8fb0-42d6-4ded-8994-36b7f2744a3f]
relations:
  - { rel: derives-from, target: concepts/proof-budget.md }
---

# Measure what one more byte admits

[Commit Golf · 025](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/025/)

**active-lead** · A new result could replace an earlier choice over part of the budget range while the boundary count and the fastest result at 80 KiB both hold. Check the actual IDs even when these summaries stay stable.

**Observed in 025.** [Compare adjacent limits](../concepts/proof-budget.md#which-budgets-changed). The new 96→32 Pareto choice saves 509 cycles from 69,353 through 72,926 bytes. The Product record improved by one cycle at 69,353.

## Run the comparison

Freeze one Pareto track and compare two complete captures. Check budgets equal to every distinct proof length and one byte below each, plus 81,920. For each budget record the minimum cycles and all tied IDs. Report every changed interval and its endpoints. Check both neighboring limits.

**Required evidence.** Two accepted tables of the same track and comparable measurements. This is an offline comparison. The number of budget probes is at most twice the number of rows plus one.

**Stop when** the evaluation contract differs or either table is incomplete. Otherwise stop after all breakpoints are checked. Record equal minima with different IDs as a credit change.

## Limit of this test

An empty interval of observed costs gives no lower bound on other submissions. A change in price or origin can invalidate the comparison. Repeat when the track settles another result or a contract change is reconciled.

[Why this test](../concepts/proof-budget.md) · [6484af4b](../submissions/6484af4b.md) · [f975c880](../submissions/f975c880.md) · [876aef01](../submissions/876aef01.md) · [1f55ed9c](../submissions/1f55ed9c.md) · [0ba2c780](../submissions/0ba2c780.md) · [2ea797fe](../submissions/2ea797fe.md) · [1efade92](../submissions/1efade92.md) · [c11398f2](../submissions/c11398f2.md) · [b5c70067](../submissions/b5c70067.md) · [704696b5](../submissions/704696b5.md) · [4bc404bf](../submissions/4bc404bf.md) · [6e3fa603](../submissions/6e3fa603.md) · [c7bd8776](../submissions/c7bd8776.md) · [65e2f90b](../submissions/65e2f90b.md) · [cace302d](../submissions/cace302d.md) · [754d973d](../submissions/754d973d.md) · [d3d47330](../submissions/d3d47330.md) · [9a45115a](../submissions/9a45115a.md) · [d675700d](../submissions/d675700d.md) · [8c865934](../submissions/8c865934.md) · [343898e8](../submissions/343898e8.md) · [af2d34b2](../submissions/af2d34b2.md) · [9b1d8fb0](../submissions/9b1d8fb0.md) · [Report the result](../COMMONS.md#contribute-back)

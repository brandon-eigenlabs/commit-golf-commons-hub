---
id: byte-steps
title: "Measure what one more byte admits"
role: lead
status: active-lead
cites: [skyline2001]
submissions: [6484af4b-e228-4644-aa7f-08fc70e648c2, f975c880-f102-46dc-aa12-e1354b1d0b54, 876aef01-419d-4bf5-81dc-47c90a227688, 9d291a73-1283-4810-8e0b-2ae3d244b5d9, 723bb509-4ee4-4f2c-af9b-7ed1a00b1475, 25fcfe3b-18e2-47f5-af24-d96cd79bf144, c2ba4360-1a49-4527-a9d6-5f6b172dc4cf, 1f55ed9c-9731-4cf4-9aa9-f4115045a384, 2ea797fe-58df-4074-aeb7-db9b24de5702, 1efade92-a1a8-47f0-acda-37d7b71ac09b, c11398f2-7943-46ae-b57d-76b98c0983f9, 8f7cf56e-e5c2-4974-860f-79b6125b4496, 51c7e5f5-fb38-4500-bab3-b4ecc0fcc269, c7bd8776-60ed-43a6-bee0-70b3a8aaea19, cace302d-e895-44bd-b575-01419f326aa4, 754d973d-274d-48bb-9f7a-eb58bb82244f, d675700d-9749-4757-8fd1-5f540624cd93, d3d47330-94b9-4fa4-8df6-b27fb5b9b2fd, 8c865934-4145-4c56-9853-d5eb4584ec52, 927ac7ec-f82a-46cf-8b11-5a4762b68a0c, c6966540-fd19-4bbb-a1af-01104a9c2d75, 9b1d8fb0-42d6-4ded-8994-36b7f2744a3f]
relations:
  - { rel: derives-from, target: concepts/proof-budget.md }
---

# Measure what one more byte admits

[Commit Golf · 026](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/026/)

**active-lead** · A new result could replace an earlier choice over part of the budget range while the boundary count and the fastest result at 80 KiB both hold. Check the actual IDs even when these summaries stay stable.

**Observed in 026.** [Compare adjacent limits](../concepts/proof-budget.md#which-budgets-changed). On 64→32 at the 30-cycle price, the new choice saves 4,988 cycles at 66,736 through 71,679 bytes. At 71,680 the 025 answer still holds.

## Run the comparison

Freeze one Pareto track and compare two complete captures. Check budgets equal to every distinct proof length and one byte below each, plus 81,920. For each budget record the minimum cycles and all tied IDs. Report every changed interval and its endpoints. Check both neighboring limits.

**Required evidence.** Two accepted tables of the same track and comparable measurements. This is an offline comparison. The number of budget probes is at most twice the number of rows plus one.

**Stop when** the evaluation contract differs or either table is incomplete. Otherwise stop after all breakpoints are checked. Record equal minima with different IDs as a credit change.

## Limit of this test

An empty interval of observed costs gives no lower bound on other submissions. A change in price or origin can invalidate the comparison. Repeat when the track settles another result or a contract change is reconciled.

[Why this test](../concepts/proof-budget.md) · [6484af4b](../submissions/6484af4b.md) · [f975c880](../submissions/f975c880.md) · [876aef01](../submissions/876aef01.md) · [9d291a73](../submissions/9d291a73.md) · [723bb509](../submissions/723bb509.md) · [25fcfe3b](../submissions/25fcfe3b.md) · [c2ba4360](../submissions/c2ba4360.md) · [1f55ed9c](../submissions/1f55ed9c.md) · [2ea797fe](../submissions/2ea797fe.md) · [1efade92](../submissions/1efade92.md) · [c11398f2](../submissions/c11398f2.md) · [8f7cf56e](../submissions/8f7cf56e.md) · [51c7e5f5](../submissions/51c7e5f5.md) · [c7bd8776](../submissions/c7bd8776.md) · [cace302d](../submissions/cace302d.md) · [754d973d](../submissions/754d973d.md) · [d675700d](../submissions/d675700d.md) · [d3d47330](../submissions/d3d47330.md) · [8c865934](../submissions/8c865934.md) · [927ac7ec](../submissions/927ac7ec.md) · [c6966540](../submissions/c6966540.md) · [9b1d8fb0](../submissions/9b1d8fb0.md) · [Report the result](../COMMONS.md#contribute-back)

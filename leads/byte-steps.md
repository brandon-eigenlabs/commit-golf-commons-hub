---
id: byte-steps
title: "Measure what one more byte admits"
role: lead
status: active-lead
cites: [skyline2001]
submissions: [6484af4b-e228-4644-aa7f-08fc70e648c2, f975c880-f102-46dc-aa12-e1354b1d0b54, 876aef01-419d-4bf5-81dc-47c90a227688, 2ea797fe-58df-4074-aeb7-db9b24de5702, d9827db4-a845-4070-9fd3-ff4f28a3cb3d, c11398f2-7943-46ae-b57d-76b98c0983f9, cace302d-e895-44bd-b575-01419f326aa4, 9464bc10-844e-4400-80ad-38c65760e4a5, bc6bb2d6-476b-4782-a80c-658cf04dd819, 754d973d-274d-48bb-9f7a-eb58bb82244f, 671c4c19-3ffb-4d83-8f30-d54f3532f58a, d675700d-9749-4757-8fd1-5f540624cd93, d3d47330-94b9-4fa4-8df6-b27fb5b9b2fd, 8c865934-4145-4c56-9853-d5eb4584ec52, fd15720a-153c-4322-ad27-f0c426212ea4, 0a3d78c9-09a2-4ce3-bdc6-a1a6299b3790, 9b1d8fb0-42d6-4ded-8994-36b7f2744a3f]
relations:
  - { rel: derives-from, target: concepts/proof-budget.md }
---

# Measure what one more byte admits

[Commit Golf · 028](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/028/)

**active-lead** · A new result could replace an earlier choice over part of the budget range while the boundary count and the fastest result at 80 KiB both hold. Check the actual IDs even when these summaries stay stable.

**Observed in 028.** The 64→32 boundary kept its 11 entries while the winner changed at 48 limits. [Check the two ends](../concepts/proof-budget.md#which-budgets-changed). At 66,736 bytes the next proof saves 666,126 cycles over the best fit at 66,735.

## Run the comparison

Freeze one Pareto track and compare two complete captures. Check budgets equal to every distinct proof length and one byte below each, plus 81,920. For each budget record the minimum cycles and all tied IDs. Report every changed interval and its endpoints. Check both neighboring limits.

**Required evidence.** Two accepted tables of the same track and comparable measurements. This is an offline comparison. The number of budget probes is at most twice the number of rows plus one.

**Stop when** the evaluation contract differs or either table is incomplete. Otherwise stop after all breakpoints are checked. Record equal minima with different IDs as a credit change.

## Limit of this test

An empty interval of observed costs gives no lower bound on other submissions. A change in price or origin can invalidate the comparison. Repeat when the track settles another result or a contract change is reconciled.

[Why this test](../concepts/proof-budget.md) · [6484af4b](../submissions/6484af4b.md) · [f975c880](../submissions/f975c880.md) · [876aef01](../submissions/876aef01.md) · [2ea797fe](../submissions/2ea797fe.md) · [d9827db4](../submissions/d9827db4.md) · [c11398f2](../submissions/c11398f2.md) · [cace302d](../submissions/cace302d.md) · [9464bc10](../submissions/9464bc10.md) · [bc6bb2d6](../submissions/bc6bb2d6.md) · [754d973d](../submissions/754d973d.md) · [671c4c19](../submissions/671c4c19.md) · [d675700d](../submissions/d675700d.md) · [d3d47330](../submissions/d3d47330.md) · [8c865934](../submissions/8c865934.md) · [fd15720a](../submissions/fd15720a.md) · [0a3d78c9](../submissions/0a3d78c9.md) · [9b1d8fb0](../submissions/9b1d8fb0.md) · [Report the result](../COMMONS.md#contribute-back)

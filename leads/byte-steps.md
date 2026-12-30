---
id: byte-steps
title: "Measure what one more byte admits"
role: lead
status: active-lead
cites: [skyline2001]
submissions: [6484af4b-e228-4644-aa7f-08fc70e648c2, f975c880-f102-46dc-aa12-e1354b1d0b54, 876aef01-419d-4bf5-81dc-47c90a227688, 65851e95-ff3c-44cf-b5ce-18a82d84b47a, c11398f2-7943-46ae-b57d-76b98c0983f9, 538580d0-2640-49c6-a771-866357a23312, 26f4e5a0-2ebf-4e77-a282-035cb611c29c, a11a3771-d080-4db9-8834-3034b8dc046d, 66f1706d-cd22-4378-9c9c-cef5a1fcc8c9, cace302d-e895-44bd-b575-01419f326aa4, 754d973d-274d-48bb-9f7a-eb58bb82244f, 259b16e9-8af8-4ad0-8479-33fe666da3ec, 8c865934-4145-4c56-9853-d5eb4584ec52, ac703078-b48c-4c74-b8b3-34afe0a2bd84, 4cabec7f-d70c-4164-b2fe-7ff7cf780abe, 58610826-1c5f-4c1d-8016-66026eb9a008]
relations:
  - { rel: derives-from, target: concepts/proof-budget.md }
---

# Measure what one more byte admits

[Commit Golf · 019](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/019/)

**active-lead** · A new result could replace an earlier choice over part of the budget range while the boundary count and the fastest result at 80 KiB both hold. Check the actual IDs even when these summaries stay stable.

**Observed in 019.** [Check the limits](../concepts/proof-budget.md#which-budgets-changed) for 64→32 at 30 cycles per permutation. The step at 66,736 bytes saves 8,499,059 cycles relative to one byte below. At the same limit the gain since 018 is 512 cycles.

## Run the comparison

Freeze one Pareto track and compare two complete captures. Check budgets equal to every distinct proof length and one byte below each, plus 81,920. For each budget record the minimum cycles and all tied IDs. Report every changed interval and its endpoints. Check both neighboring limits.

**Required evidence.** Two accepted tables of the same track and comparable measurements. This is an offline comparison. The number of budget probes is at most twice the number of rows plus one.

**Stop when** the evaluation contract differs or either table is incomplete. Otherwise stop after all breakpoints are checked. Record equal minima with different IDs as a credit change.

## Limit of this test

An empty interval of observed costs gives no lower bound on other submissions. A change in price or origin can invalidate the comparison. Repeat when the track settles another result or a contract change is reconciled.

[Why this test](../concepts/proof-budget.md) · [6484af4b](../submissions/6484af4b.md) · [f975c880](../submissions/f975c880.md) · [876aef01](../submissions/876aef01.md) · [65851e95](../submissions/65851e95.md) · [c11398f2](../submissions/c11398f2.md) · [538580d0](../submissions/538580d0.md) · [26f4e5a0](../submissions/26f4e5a0.md) · [a11a3771](../submissions/a11a3771.md) · [66f1706d](../submissions/66f1706d.md) · [cace302d](../submissions/cace302d.md) · [754d973d](../submissions/754d973d.md) · [259b16e9](../submissions/259b16e9.md) · [8c865934](../submissions/8c865934.md) · [ac703078](../submissions/ac703078.md) · [4cabec7f](../submissions/4cabec7f.md) · [58610826](../submissions/58610826.md) · [Report the result](../COMMONS.md#contribute-back)

---
id: byte-steps
title: "Measure what one more byte admits"
role: lead
status: active-lead
cites: [skyline2001]
submissions: [6484af4b-e228-4644-aa7f-08fc70e648c2, f975c880-f102-46dc-aa12-e1354b1d0b54, 876aef01-419d-4bf5-81dc-47c90a227688, 65851e95-ff3c-44cf-b5ce-18a82d84b47a, 672cc0a6-d218-409c-95ea-97fd15b4eb75, 281c6de3-2256-46e2-a3a8-2d02ca216545, 26f4e5a0-2ebf-4e77-a282-035cb611c29c, 538580d0-2640-49c6-a771-866357a23312, c11398f2-7943-46ae-b57d-76b98c0983f9, a11a3771-d080-4db9-8834-3034b8dc046d, 259b16e9-8af8-4ad0-8479-33fe666da3ec, 8c865934-4145-4c56-9853-d5eb4584ec52, 28db920a-79f6-43ed-a8a9-f8b15fb14cc9, 685d0335-7974-44af-959d-64dfdb0853e3, d3ae78e2-bc07-4e53-b36d-c89bdc3cab46]
relations:
  - { rel: derives-from, target: concepts/proof-budget.md }
---

# Measure what one more byte admits

[Commit Golf · 018](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/018/)

**active-lead** · A new result could replace an earlier choice over part of the budget range while the boundary count and the fastest result at 80 KiB both hold. Check the actual IDs even when these summaries stay stable.

**Observed in 018.** [Check the limits](../concepts/proof-budget.md#which-budgets-changed) for Base at 8 cycles per permutation. The step at 72,159 bytes saves 2,144,226 cycles relative to one byte below. At the same limit the gain since 017 is 255 cycles.

## Run the comparison

Freeze one Pareto track and compare two complete captures. Check budgets equal to every distinct proof length and one byte below each, plus 81,920. For each budget record the minimum cycles and all tied IDs. Report every changed interval and its endpoints. Check both neighboring limits.

**Required evidence.** Two accepted tables of the same track and comparable measurements. This is an offline comparison. The number of budget probes is at most twice the number of rows plus one.

**Stop when** the evaluation contract differs or either table is incomplete. Otherwise stop after all breakpoints are checked. Record equal minima with different IDs as a credit change.

## Limit of this test

An empty interval of observed costs gives no lower bound on other submissions. A change in price or origin can invalidate the comparison. Repeat when the track settles another result or a contract change is reconciled.

[Why this test](../concepts/proof-budget.md) · [6484af4b](../submissions/6484af4b.md) · [f975c880](../submissions/f975c880.md) · [876aef01](../submissions/876aef01.md) · [65851e95](../submissions/65851e95.md) · [672cc0a6](../submissions/672cc0a6.md) · [281c6de3](../submissions/281c6de3.md) · [26f4e5a0](../submissions/26f4e5a0.md) · [538580d0](../submissions/538580d0.md) · [c11398f2](../submissions/c11398f2.md) · [a11a3771](../submissions/a11a3771.md) · [259b16e9](../submissions/259b16e9.md) · [8c865934](../submissions/8c865934.md) · [28db920a](../submissions/28db920a.md) · [685d0335](../submissions/685d0335.md) · [d3ae78e2](../submissions/d3ae78e2.md) · [Report the result](../COMMONS.md#contribute-back)

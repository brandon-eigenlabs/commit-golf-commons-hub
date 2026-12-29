---
id: byte-steps
title: "Measure what one more byte admits"
role: lead
status: active-lead
cites: [skyline2001]
submissions: [6484af4b-e228-4644-aa7f-08fc70e648c2, f975c880-f102-46dc-aa12-e1354b1d0b54, 876aef01-419d-4bf5-81dc-47c90a227688, 4188f8e6-de24-400c-a078-50ddd9dc9ab5, 86f3faa5-83a5-4c2d-a863-1de466a23f6c, 26f4e5a0-2ebf-4e77-a282-035cb611c29c, c11398f2-7943-46ae-b57d-76b98c0983f9, 078a85bc-c34d-4fa7-962a-53ef33c4242e, a8cd3a5d-ebc7-4409-b672-01e9e81bbf4a, 754d973d-274d-48bb-9f7a-eb58bb82244f, d84b2b2b-0061-432f-b767-a255efa94801, d01a26a7-2a51-4737-85cb-fbb8f81bd8df, 61824226-015b-4eb4-92a2-55964c4ef058, 34308166-7b9c-4101-9698-4fa75c56be05, 5f0b740f-1103-47ff-92e0-22830d284d6c, 049d426c-0295-429a-8721-7dc7dfb9b37a, 8c865934-4145-4c56-9853-d5eb4584ec52, d675700d-9749-4757-8fd1-5f540624cd93, fc2cdaf7-3ffb-4b8e-8f21-3440d4dbab4e, 98b47203-ee48-4b1c-a511-ca40fd3856c9, 5011b019-811a-4b41-bebd-a08bbb4bc4b1, b103cf1e-34c8-4d9b-abb5-ed25d4e7633d, cf25be73-1b3f-4ef1-94ca-3fc4dab63cec]
relations:
  - { rel: derives-from, target: concepts/proof-budget.md }
---

# Measure what one more byte admits

[Commit Golf · 013](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/013/)

**active-lead** · A new result could replace an earlier choice over part of the budget range while the boundary count and the fastest result at 80 KiB both hold. Check the actual IDs even when these summaries stay stable.

**Observed in 013.** [Compare the four changed ranges](../concepts/proof-budget.md#which-budgets-changed). The three frontier counts held, but the best fit on 96→32 improved by 493,549 cycles from 69,065 through 69,192 bytes. At 69,193 the earlier answer still wins. The next change starts at 69,353.

## Run the comparison

Freeze one Pareto track and compare two complete captures. Check budgets equal to every distinct proof length and one byte below each, plus 81,920. For each budget record the minimum cycles and all tied IDs. Report every changed interval and its endpoints. Check both neighboring limits.

**Required evidence.** Two accepted tables of the same track and comparable measurements. This is an offline comparison. The number of budget probes is at most twice the number of rows plus one.

**Stop when** the evaluation contract differs or either table is incomplete. Otherwise stop after all breakpoints are checked. Record equal minima with different IDs as a credit change.

## Limit of this test

An empty interval of observed costs gives no lower bound on other submissions. A change in price or origin can invalidate the comparison. Repeat when the track settles another result or a contract change is reconciled.

[Why this test](../concepts/proof-budget.md) · [6484af4b](../submissions/6484af4b.md) · [f975c880](../submissions/f975c880.md) · [876aef01](../submissions/876aef01.md) · [4188f8e6](../submissions/4188f8e6.md) · [86f3faa5](../submissions/86f3faa5.md) · [26f4e5a0](../submissions/26f4e5a0.md) · [c11398f2](../submissions/c11398f2.md) · [078a85bc](../submissions/078a85bc.md) · [a8cd3a5d](../submissions/a8cd3a5d.md) · [754d973d](../submissions/754d973d.md) · [d84b2b2b](../submissions/d84b2b2b.md) · [d01a26a7](../submissions/d01a26a7.md) · [61824226](../submissions/61824226.md) · [34308166](../submissions/34308166.md) · [5f0b740f](../submissions/5f0b740f.md) · [049d426c](../submissions/049d426c.md) · [8c865934](../submissions/8c865934.md) · [d675700d](../submissions/d675700d.md) · [fc2cdaf7](../submissions/fc2cdaf7.md) · [98b47203](../submissions/98b47203.md) · [5011b019](../submissions/5011b019.md) · [b103cf1e](../submissions/b103cf1e.md) · [cf25be73](../submissions/cf25be73.md) · [Report the result](../COMMONS.md#contribute-back)

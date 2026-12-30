---
id: byte-steps
title: "Measure what one more byte admits"
role: lead
status: active-lead
cites: [skyline2001]
submissions: [6484af4b-e228-4644-aa7f-08fc70e648c2, f975c880-f102-46dc-aa12-e1354b1d0b54, 876aef01-419d-4bf5-81dc-47c90a227688, ad83d0f4-f87c-434b-be3a-06cb90f640d6, 672cc0a6-d218-409c-95ea-97fd15b4eb75, 281c6de3-2256-46e2-a3a8-2d02ca216545, 26f4e5a0-2ebf-4e77-a282-035cb611c29c, 538580d0-2640-49c6-a771-866357a23312, c11398f2-7943-46ae-b57d-76b98c0983f9, 86885787-f808-48d8-82d7-011e21a6c2a1, 8915e1fe-0826-447c-886b-9787109a8d8a, a11a3771-d080-4db9-8834-3034b8dc046d, f86a6fd4-ccf3-4ff7-b8ad-8a3236fbba7e, 754d973d-274d-48bb-9f7a-eb58bb82244f, cace302d-e895-44bd-b575-01419f326aa4, 121f372c-0221-45e9-a17a-7ba47afb343a, 3f115be4-0017-4f60-bda4-63f3d65c9ea3, a5df0963-51f9-4054-9fb7-d372ea6e89bc, 63de6654-58a8-473a-b9d9-de64f5d516c9, 24a52ce1-e55f-476b-9a72-b6af44d4ad0f, 259b16e9-8af8-4ad0-8479-33fe666da3ec, 049d426c-0295-429a-8721-7dc7dfb9b37a, 3f583f37-e0b0-4e72-98d9-893a6cfc868d, 61824226-015b-4eb4-92a2-55964c4ef058, 6af8ee0a-087d-48fd-8995-f328dfd026fe, 383e7562-55e5-439f-9796-14b6bd05197a, 8c865934-4145-4c56-9853-d5eb4584ec52, d675700d-9749-4757-8fd1-5f540624cd93, fc2cdaf7-3ffb-4b8e-8f21-3440d4dbab4e, cc9efaaa-219a-4598-b3fd-69917601f107, 9f617512-a6a5-4f28-89a8-c9fda852e439, 8a82be08-c700-4ae8-9395-205f2a29591a, ed6b7c15-fefa-4ce7-b660-9233f79f5037, 8c581cf4-8bd2-4ef7-8dfc-61f1dcc2c384, 701885d1-71e5-4f3f-897a-bcc8416d0a81, 685d0335-7974-44af-959d-64dfdb0853e3, d3ae78e2-bc07-4e53-b36d-c89bdc3cab46]
relations:
  - { rel: derives-from, target: concepts/proof-budget.md }
---

# Measure what one more byte admits

[Commit Golf · 017](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/017/)

**active-lead** · A new result could replace an earlier choice over part of the budget range while the boundary count and the fastest result at 80 KiB both hold. Check the actual IDs even when these summaries stay stable.

**Observed in 017.** [Check the limits](../concepts/proof-budget.md#which-budgets-changed) on 96→32 at 30 cycles per permutation. The step at 68,553 bytes cuts 34,589,103 cycles compared with one byte below. The choices from 69,193 through 69,352 bytes held.

## Run the comparison

Freeze one Pareto track and compare two complete captures. Check budgets equal to every distinct proof length and one byte below each, plus 81,920. For each budget record the minimum cycles and all tied IDs. Report every changed interval and its endpoints. Check both neighboring limits.

**Required evidence.** Two accepted tables of the same track and comparable measurements. This is an offline comparison. The number of budget probes is at most twice the number of rows plus one.

**Stop when** the evaluation contract differs or either table is incomplete. Otherwise stop after all breakpoints are checked. Record equal minima with different IDs as a credit change.

## Limit of this test

An empty interval of observed costs gives no lower bound on other submissions. A change in price or origin can invalidate the comparison. Repeat when the track settles another result or a contract change is reconciled.

[Why this test](../concepts/proof-budget.md) · [6484af4b](../submissions/6484af4b.md) · [f975c880](../submissions/f975c880.md) · [876aef01](../submissions/876aef01.md) · [ad83d0f4](../submissions/ad83d0f4.md) · [672cc0a6](../submissions/672cc0a6.md) · [281c6de3](../submissions/281c6de3.md) · [26f4e5a0](../submissions/26f4e5a0.md) · [538580d0](../submissions/538580d0.md) · [c11398f2](../submissions/c11398f2.md) · [86885787](../submissions/86885787.md) · [8915e1fe](../submissions/8915e1fe.md) · [a11a3771](../submissions/a11a3771.md) · [f86a6fd4](../submissions/f86a6fd4.md) · [754d973d](../submissions/754d973d.md) · [cace302d](../submissions/cace302d.md) · [121f372c](../submissions/121f372c.md) · [3f115be4](../submissions/3f115be4.md) · [a5df0963](../submissions/a5df0963.md) · [63de6654](../submissions/63de6654.md) · [24a52ce1](../submissions/24a52ce1.md) · [259b16e9](../submissions/259b16e9.md) · [049d426c](../submissions/049d426c.md) · [3f583f37](../submissions/3f583f37.md) · [61824226](../submissions/61824226.md) · [6af8ee0a](../submissions/6af8ee0a.md) · [383e7562](../submissions/383e7562.md) · [8c865934](../submissions/8c865934.md) · [d675700d](../submissions/d675700d.md) · [fc2cdaf7](../submissions/fc2cdaf7.md) · [cc9efaaa](../submissions/cc9efaaa.md) · [9f617512](../submissions/9f617512.md) · [8a82be08](../submissions/8a82be08.md) · [ed6b7c15](../submissions/ed6b7c15.md) · [8c581cf4](../submissions/8c581cf4.md) · [701885d1](../submissions/701885d1.md) · [685d0335](../submissions/685d0335.md) · [d3ae78e2](../submissions/d3ae78e2.md) · [Report the result](../COMMONS.md#contribute-back)

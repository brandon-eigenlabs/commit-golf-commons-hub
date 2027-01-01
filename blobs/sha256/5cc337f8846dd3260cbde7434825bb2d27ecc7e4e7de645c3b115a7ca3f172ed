---
id: byte-steps
title: "Measure what one more byte admits"
role: lead
status: active-lead
cites: [skyline2001]
submissions: [6484af4b-e228-4644-aa7f-08fc70e648c2, f975c880-f102-46dc-aa12-e1354b1d0b54, 876aef01-419d-4bf5-81dc-47c90a227688, 26cb24d3-9e5d-4d48-97cb-51a004ba8d00, afe82562-3b04-4747-9409-25193a3c831f, 9a03dcdf-ef2e-4e50-ad29-521f5c5f3d75, fac7d87f-a766-4bd8-be37-972f13f488df, d9827db4-a845-4070-9fd3-ff4f28a3cb3d, 098f2d4e-bd64-4e0c-b24f-c38d3e983308, a20f5e85-f903-4f0d-bf34-6358c1cb03a9, c7c66e69-f32f-4522-971d-edd1d45f0ad6, 88c9191c-ff39-44d4-b957-01e26cf93701, 8ce018dc-6f05-4df5-97b2-ff9a1f6e7cff, e4e54202-05b6-4a66-a1a0-df1dd66ffa49, 23369224-4d81-4adb-83bd-95a09500ec0c, 9a06a472-74f3-47fc-8fcf-9a825b910394, 23854e2c-b575-40d2-8db7-b8b88f048503, 44ddbde0-4569-4813-a4da-c18f5a928ac2, 151485c2-dbb2-4540-8950-04dcf127f9db, a5b7f1f5-3dfa-457f-8bf3-c2f25fe90873, 17870ce8-c86c-4f78-b92b-b9ddb60ae2c9, 35ba56a2-aceb-4367-8bea-acd1d1a48860, 73031190-b2a4-4ec1-97f8-7d76e82c8593, f085c165-661c-4285-b24f-5865b4658dc8, c2ba4360-1a49-4527-a9d6-5f6b172dc4cf, 600b89ec-7eca-48a3-8f7e-909b65dd5efa, 2ea797fe-58df-4074-aeb7-db9b24de5702, 1efade92-a1a8-47f0-acda-37d7b71ac09b, c11398f2-7943-46ae-b57d-76b98c0983f9, bc6bb2d6-476b-4782-a80c-658cf04dd819, 66155286-8784-4e52-b990-890ddf6704b3, 671c4c19-3ffb-4d83-8f30-d54f3532f58a, cace302d-e895-44bd-b575-01419f326aa4, 51c7e5f5-fb38-4500-bab3-b4ecc0fcc269, 754d973d-274d-48bb-9f7a-eb58bb82244f, d675700d-9749-4757-8fd1-5f540624cd93, d3d47330-94b9-4fa4-8df6-b27fb5b9b2fd, 8c865934-4145-4c56-9853-d5eb4584ec52, fd15720a-153c-4322-ad27-f0c426212ea4, 13eea11b-aab6-4172-bf62-db4517071470, 9b1d8fb0-42d6-4ded-8994-36b7f2744a3f]
relations:
  - { rel: derives-from, target: concepts/proof-budget.md }
---

# Measure what one more byte admits

[Commit Golf · 027](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/027/)

**active-lead** · A new result could replace an earlier choice over part of the budget range while the boundary count and the fastest result at 80 KiB both hold. Check the actual IDs even when these summaries stay stable.

**Observed in 027.** [Check the two sides of the 66,736-byte limit](../concepts/proof-budget.md#which-budgets-changed). At the 64→32 price the larger proof saves 666,382 cycles against the best fit one byte below.

## Run the comparison

Freeze one Pareto track and compare two complete captures. Check budgets equal to every distinct proof length and one byte below each, plus 81,920. For each budget record the minimum cycles and all tied IDs. Report every changed interval and its endpoints. Check both neighboring limits.

**Required evidence.** Two accepted tables of the same track and comparable measurements. This is an offline comparison. The number of budget probes is at most twice the number of rows plus one.

**Stop when** the evaluation contract differs or either table is incomplete. Otherwise stop after all breakpoints are checked. Record equal minima with different IDs as a credit change.

## Limit of this test

An empty interval of observed costs gives no lower bound on other submissions. A change in price or origin can invalidate the comparison. Repeat when the track settles another result or a contract change is reconciled.

[Why this test](../concepts/proof-budget.md) · [6484af4b](../submissions/6484af4b.md) · [f975c880](../submissions/f975c880.md) · [876aef01](../submissions/876aef01.md) · [26cb24d3](../submissions/26cb24d3.md) · [afe82562](https://api.yukon.org/api/submissions/afe82562-3b04-4747-9409-25193a3c831f) · [9a03dcdf](../submissions/9a03dcdf.md) · [fac7d87f](../submissions/fac7d87f.md) · [d9827db4](../submissions/d9827db4.md) · [098f2d4e](../submissions/098f2d4e.md) · [a20f5e85](../submissions/a20f5e85.md) · [c7c66e69](../submissions/c7c66e69.md) · [88c9191c](../submissions/88c9191c.md) · [8ce018dc](../submissions/8ce018dc.md) · [e4e54202](../submissions/e4e54202.md) · [23369224](../submissions/23369224.md) · [9a06a472](../submissions/9a06a472.md) · [23854e2c](../submissions/23854e2c.md) · [44ddbde0](../submissions/44ddbde0.md) · [151485c2](../submissions/151485c2.md) · [a5b7f1f5](../submissions/a5b7f1f5.md) · [17870ce8](../submissions/17870ce8.md) · [35ba56a2](../submissions/35ba56a2.md) · [73031190](../submissions/73031190.md) · [f085c165](../submissions/f085c165.md) · [c2ba4360](../submissions/c2ba4360.md) · [600b89ec](../submissions/600b89ec.md) · [2ea797fe](../submissions/2ea797fe.md) · [1efade92](../submissions/1efade92.md) · [c11398f2](../submissions/c11398f2.md) · [bc6bb2d6](../submissions/bc6bb2d6.md) · [66155286](../submissions/66155286.md) · [671c4c19](../submissions/671c4c19.md) · [cace302d](../submissions/cace302d.md) · [51c7e5f5](../submissions/51c7e5f5.md) · [754d973d](../submissions/754d973d.md) · [d675700d](../submissions/d675700d.md) · [d3d47330](../submissions/d3d47330.md) · [8c865934](../submissions/8c865934.md) · [fd15720a](../submissions/fd15720a.md) · [13eea11b](../submissions/13eea11b.md) · [9b1d8fb0](../submissions/9b1d8fb0.md) · [Report the result](../COMMONS.md#contribute-back)

---
id: byte-steps
title: "Measure what one more byte admits"
role: lead
status: active-lead
cites: [skyline2001]
submissions: [6484af4b-e228-4644-aa7f-08fc70e648c2, f975c880-f102-46dc-aa12-e1354b1d0b54, 876aef01-419d-4bf5-81dc-47c90a227688, 65851e95-ff3c-44cf-b5ce-18a82d84b47a, 1efade92-a1a8-47f0-acda-37d7b71ac09b, c11398f2-7943-46ae-b57d-76b98c0983f9, 538580d0-2640-49c6-a771-866357a23312, 26f4e5a0-2ebf-4e77-a282-035cb611c29c, 2ea797fe-58df-4074-aeb7-db9b24de5702, 66f1706d-cd22-4378-9c9c-cef5a1fcc8c9, 45d50668-d7be-42c9-bf8b-3b0c54802430, b6069c09-e5b7-405c-9f30-0150f55ca768, 945c5541-88af-453c-8f5d-925b003ad85c, cace302d-e895-44bd-b575-01419f326aa4, 754d973d-274d-48bb-9f7a-eb58bb82244f, 259b16e9-8af8-4ad0-8479-33fe666da3ec, 64e71294-64f3-4170-9502-4be942f702b1, b79b3ddb-5e89-4c1c-b428-96512823ad36, 657b64b1-8a64-466f-b627-508d974a426e, 8c865934-4145-4c56-9853-d5eb4584ec52, d675700d-9749-4757-8fd1-5f540624cd93, 00e9e7f5-cb4c-4da3-9508-c481cdba1364, 49cbd3ae-7abd-4a67-8e11-af5c0557b45f, ea22dba2-1fa6-4691-b76d-ef92c547e5c4]
relations:
  - { rel: derives-from, target: concepts/proof-budget.md }
---

# Measure what one more byte admits

[Commit Golf · 020](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/020/)

**active-lead** · A new result could replace an earlier choice over part of the budget range while the boundary count and the fastest result at 80 KiB both hold. Check the actual IDs even when these summaries stay stable.

**Observed in 020.** [Test both sides of each range](../concepts/proof-budget.md#when-one-more-byte-matters). On Base, relaxing the limit by one byte to 72,159 saves 2,144,347 cycles within 020. At the same budget the gain since 019 is 121 cycles.

## Run the comparison

Freeze one Pareto track and compare two complete captures. Check budgets equal to every distinct proof length and one byte below each, plus 81,920. For each budget record the minimum cycles and all tied IDs. Report every changed interval and its endpoints. Check both neighboring limits.

**Required evidence.** Two accepted tables of the same track and comparable measurements. This is an offline comparison. The number of budget probes is at most twice the number of rows plus one.

**Stop when** the evaluation contract differs or either table is incomplete. Otherwise stop after all breakpoints are checked. Record equal minima with different IDs as a credit change.

## Limit of this test

An empty interval of observed costs gives no lower bound on other submissions. A change in price or origin can invalidate the comparison. Repeat when the track settles another result or a contract change is reconciled.

[Why this test](../concepts/proof-budget.md) · [6484af4b](../submissions/6484af4b.md) · [f975c880](../submissions/f975c880.md) · [876aef01](../submissions/876aef01.md) · [65851e95](../submissions/65851e95.md) · [1efade92](../submissions/1efade92.md) · [c11398f2](../submissions/c11398f2.md) · [538580d0](../submissions/538580d0.md) · [26f4e5a0](../submissions/26f4e5a0.md) · [2ea797fe](../submissions/2ea797fe.md) · [66f1706d](../submissions/66f1706d.md) · [45d50668](../submissions/45d50668.md) · [b6069c09](../submissions/b6069c09.md) · [945c5541](../submissions/945c5541.md) · [cace302d](../submissions/cace302d.md) · [754d973d](../submissions/754d973d.md) · [259b16e9](../submissions/259b16e9.md) · [64e71294](../submissions/64e71294.md) · [b79b3ddb](../submissions/b79b3ddb.md) · [657b64b1](../submissions/657b64b1.md) · [8c865934](../submissions/8c865934.md) · [d675700d](../submissions/d675700d.md) · [00e9e7f5](../submissions/00e9e7f5.md) · [49cbd3ae](../submissions/49cbd3ae.md) · [ea22dba2](../submissions/ea22dba2.md) · [Report the result](../COMMONS.md#contribute-back)

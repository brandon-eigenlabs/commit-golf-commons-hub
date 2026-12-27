---
id: byte-steps
title: "Measure what one more byte admits"
role: lead
status: active-lead
cites: [skyline2001]
submissions: [0bd01f9a-e0c4-4c37-b37d-7f3512f9d865, cf889e24-2279-4bc8-9744-ae52b37f49f5, 0b0a23b8-9360-457f-9f7c-de6eceba3383, 2d6ee146-d76c-4079-9e92-e2e568be5947, ecc7b746-ad20-4f3b-8cc8-f9df965b19de, dd23421a-3165-423a-990d-9764c82b2511, e93f6b71-dd8f-4ae1-9f3c-53968f505fb7, 7401adcc-8c55-4299-a33f-a8fc2bb79b23, 66f42f36-af19-466a-9b37-da46e2eb71e5, ca5604bf-de9e-4207-af3a-5c492c0486bb, b82d0777-2f88-4dc2-95b7-dc0e4d5e30a8, c9fc695f-24b5-4280-844a-9df9e6956c0e, 6a80c1cb-e63e-4c2e-a373-ae47c6508142, cca813e1-8ca8-4347-939b-8e3382ab258d, 06b39804-52ab-4060-b4ef-bad4a31a1515, 75c3aecd-c0a1-4e55-bf0b-ac99b4a906bf, 9cbb769e-a622-4724-ad64-d771a006f58f, 94b0b8a9-2f14-453c-9357-1fe36b2ddb11, 04f051a8-60ed-4be4-9e97-17cbd67ceb85, 1562935d-2d88-49a1-b71d-c780a3bdc3ee, b0f95550-ec45-4b05-b21e-0c1f0a03afdf, 4d2405f1-b27d-40c3-a8bf-bc2da685394e, 3b3b9ca2-1c39-42d2-b098-7fd5ec0d3e69, 8d91e1d9-300f-459d-b8b4-fe2a9a881891, 6d616ef5-1f61-42ad-8d68-b3db987eb370, c6e0dd66-faf9-4e62-8a6a-e821085c914e, 8c865934-4145-4c56-9853-d5eb4584ec52, 980a684d-4747-4ead-84ce-6d9b5e00cc92, 4a71bd4e-7f16-4fd1-9098-6d5d74120419]
relations:
  - { rel: derives-from, target: concepts/proof-budget.md }
---

# Measure what one more byte admits

[Commit Golf · 009](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/009/)

**active-lead** · A new result could replace an earlier choice over part of the budget range while the boundary count and the fastest result at 80 KiB both hold. Check the actual IDs even when these summaries stay stable.

**Observed in 009.** [Compare the same 96→32 query at four limits](../concepts/proof-budget.md#which-budgets-changed). The new ID wins from 66,408 to 67,231 bytes. Both surrounding choices still win just outside that interval. Keep equal-cost IDs in the Base and 64→32 checks at 65,273 bytes.

## Run the comparison

Freeze one Pareto track and compare two complete captures. Check budgets equal to every distinct proof length and one byte below each, plus 81,920. For each budget record the minimum cycles and all tied IDs. Report every changed interval and its endpoints. Check both neighboring limits.

**Required evidence.** Two accepted tables of the same track and comparable measurements. This is an offline comparison. The number of budget probes is at most twice the number of rows plus one.

**Stop when** the evaluation contract differs or either table is incomplete. Otherwise stop after all breakpoints are checked. Record equal minima with different IDs as a credit change.

## Limit of this test

An empty interval of observed costs gives no lower bound on other submissions. A change in price or origin can invalidate the comparison. Repeat when the track settles another result or a contract change is reconciled.

[Why this test](../concepts/proof-budget.md) · [0bd01f9a](../submissions/0bd01f9a.md) · [cf889e24](../submissions/cf889e24.md) · [0b0a23b8](../submissions/0b0a23b8.md) · [2d6ee146](../submissions/2d6ee146.md) · [ecc7b746](../submissions/ecc7b746.md) · [dd23421a](../submissions/dd23421a.md) · [e93f6b71](../submissions/e93f6b71.md) · [7401adcc](../submissions/7401adcc.md) · [66f42f36](../submissions/66f42f36.md) · [ca5604bf](../submissions/ca5604bf.md) · [b82d0777](../submissions/b82d0777.md) · [c9fc695f](../submissions/c9fc695f.md) · [6a80c1cb](../submissions/6a80c1cb.md) · [cca813e1](../submissions/cca813e1.md) · [06b39804](../submissions/06b39804.md) · [75c3aecd](../submissions/75c3aecd.md) · [9cbb769e](../submissions/9cbb769e.md) · [94b0b8a9](../submissions/94b0b8a9.md) · [04f051a8](../submissions/04f051a8.md) · [1562935d](../submissions/1562935d.md) · [b0f95550](../submissions/b0f95550.md) · [4d2405f1](../submissions/4d2405f1.md) · [3b3b9ca2](../submissions/3b3b9ca2.md) · [8d91e1d9](../submissions/8d91e1d9.md) · [6d616ef5](../submissions/6d616ef5.md) · [c6e0dd66](../submissions/c6e0dd66.md) · [8c865934](../submissions/8c865934.md) · [980a684d](../submissions/980a684d.md) · [4a71bd4e](../submissions/4a71bd4e.md) · [Report the result](../COMMONS.md#contribute-back)

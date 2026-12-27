---
id: byte-steps
title: "Measure what one more byte admits"
role: lead
status: active-lead
cites: [skyline2001]
submissions: [0bd01f9a-e0c4-4c37-b37d-7f3512f9d865, cf889e24-2279-4bc8-9744-ae52b37f49f5, 0b0a23b8-9360-457f-9f7c-de6eceba3383, 980a684d-4747-4ead-84ce-6d9b5e00cc92, 9e9704ee-8bb8-4344-b0ca-6dfe1be5c382, 3dcb2e50-7873-4a72-964a-505cbf7d1ea2, 538580d0-2640-49c6-a771-866357a23312, 306d9934-0bde-4a74-851b-120f3da518c0, bb6de4f3-340f-44a5-aaae-d126b574bfa0, 86f3faa5-83a5-4c2d-a863-1de466a23f6c, 4a71bd4e-7f16-4fd1-9098-6d5d74120419, 1f35a173-e493-4b7e-8959-87dc00270080, bed51ca1-04b2-485a-b89e-ed4a638f8873, b6a76920-849c-4270-851e-83d859d18797, d2eb2d8e-817c-4f2f-98d9-5217002c8299, 61bd57ed-910d-436f-adf6-3a6b39111c63, dd7420b9-ce4b-4934-9bde-b5354da5ee81, 725b67d6-b880-48ab-94a5-ab69ef9b45a4, aaf413a0-9486-4f7d-a6c2-89fda1830423, 4a812501-577e-49de-89ee-9212440ecf06, 605fdbb5-4b52-453c-adbf-3749451ba48c, 5f0b740f-1103-47ff-92e0-22830d284d6c, 1ecd883c-ebb2-4754-99ae-d677c0386284, fc2cdaf7-3ffb-4b8e-8f21-3440d4dbab4e, d675700d-9749-4757-8fd1-5f540624cd93, 6119e1db-79d2-4e1a-aa79-fced852505aa, c6e0dd66-faf9-4e62-8a6a-e821085c914e, da46883c-9e0c-474e-b44b-8adbb8abf657, eaad44ed-50ba-4efb-ab08-ec28db7093a7, 26f4e5a0-2ebf-4e77-a282-035cb611c29c, fe0f40bb-85aa-42c4-8f63-c9ac78b48308, 8c865934-4145-4c56-9853-d5eb4584ec52, fea7fd8f-7c79-422d-9529-d3fb4bbe1b4c]
relations:
  - { rel: derives-from, target: concepts/proof-budget.md }
---

# Measure what one more byte admits

[Commit Golf · 008](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/008/)

**active-lead** · A new result could replace an earlier choice over part of the budget range while the boundary count and the fastest result at 80 KiB both hold. Check the actual IDs even when these summaries stay stable.

**Observed in 008.** [At 65,273 bytes](../concepts/proof-budget.md#which-budgets-changed), two IDs tie on Base and two on 64→32. Recheck at 65,272, then at 65,472. Dropping dominated pairs before this query loses one eligible tied ID on each track.

## Run the comparison

Freeze one Pareto track and compare two complete captures. Check budgets equal to every distinct proof length and one byte below each, plus 81,920. For each budget record the minimum cycles and all tied IDs. Report every changed interval and its endpoints. Check both neighboring limits.

**Required evidence.** Two accepted tables of the same track and comparable measurements. This is an offline comparison. The number of budget probes is at most twice the number of rows plus one.

**Stop when** the evaluation contract differs or either table is incomplete. Otherwise stop after all breakpoints are checked. Record equal minima with different IDs as a credit change.

## Limit of this test

An empty interval of observed costs gives no lower bound on other submissions. A change in price or origin can invalidate the comparison. Repeat when the track settles another result or a contract change is reconciled.

[Why this test](../concepts/proof-budget.md) · [0bd01f9a](../submissions/0bd01f9a.md) · [cf889e24](../submissions/cf889e24.md) · [0b0a23b8](../submissions/0b0a23b8.md) · [980a684d](../submissions/980a684d.md) · [9e9704ee](../submissions/9e9704ee.md) · [3dcb2e50](../submissions/3dcb2e50.md) · [538580d0](../submissions/538580d0.md) · [306d9934](../submissions/306d9934.md) · [bb6de4f3](../submissions/bb6de4f3.md) · [86f3faa5](../submissions/86f3faa5.md) · [4a71bd4e](../submissions/4a71bd4e.md) · [1f35a173](../submissions/1f35a173.md) · [bed51ca1](../submissions/bed51ca1.md) · [b6a76920](../submissions/b6a76920.md) · [d2eb2d8e](../submissions/d2eb2d8e.md) · [61bd57ed](../submissions/61bd57ed.md) · [dd7420b9](../submissions/dd7420b9.md) · [725b67d6](../submissions/725b67d6.md) · [aaf413a0](../submissions/aaf413a0.md) · [4a812501](../submissions/4a812501.md) · [605fdbb5](../submissions/605fdbb5.md) · [5f0b740f](../submissions/5f0b740f.md) · [1ecd883c](../submissions/1ecd883c.md) · [fc2cdaf7](../submissions/fc2cdaf7.md) · [d675700d](../submissions/d675700d.md) · [6119e1db](../submissions/6119e1db.md) · [c6e0dd66](../submissions/c6e0dd66.md) · [da46883c](../submissions/da46883c.md) · [eaad44ed](../submissions/eaad44ed.md) · [26f4e5a0](../submissions/26f4e5a0.md) · [fe0f40bb](../submissions/fe0f40bb.md) · [8c865934](../submissions/8c865934.md) · [fea7fd8f](../submissions/fea7fd8f.md) · [Report the result](../COMMONS.md#contribute-back)

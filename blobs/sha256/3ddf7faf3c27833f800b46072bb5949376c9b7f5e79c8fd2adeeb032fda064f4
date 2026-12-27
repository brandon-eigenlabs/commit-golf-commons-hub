---
id: proof-budget
title: "What fits in 80 KiB?"
role: concept
status: verified
cites: [skyline2001]
submissions: [c11398f2-7943-46ae-b57d-76b98c0983f9, cf889e24-2279-4bc8-9744-ae52b37f49f5, 8c865934-4145-4c56-9853-d5eb4584ec52, 0bd01f9a-e0c4-4c37-b37d-7f3512f9d865, 2d6ee146-d76c-4079-9e92-e2e568be5947, ecc7b746-ad20-4f3b-8cc8-f9df965b19de, dd23421a-3165-423a-990d-9764c82b2511, e93f6b71-dd8f-4ae1-9f3c-53968f505fb7, 7401adcc-8c55-4299-a33f-a8fc2bb79b23, 66f42f36-af19-466a-9b37-da46e2eb71e5, ca5604bf-de9e-4207-af3a-5c492c0486bb, b82d0777-2f88-4dc2-95b7-dc0e4d5e30a8, c9fc695f-24b5-4280-844a-9df9e6956c0e, 6a80c1cb-e63e-4c2e-a373-ae47c6508142, cca813e1-8ca8-4347-939b-8e3382ab258d, 06b39804-52ab-4060-b4ef-bad4a31a1515, 75c3aecd-c0a1-4e55-bf0b-ac99b4a906bf, 9cbb769e-a622-4724-ad64-d771a006f58f, 94b0b8a9-2f14-453c-9357-1fe36b2ddb11, 04f051a8-60ed-4be4-9e97-17cbd67ceb85, 1562935d-2d88-49a1-b71d-c780a3bdc3ee, b0f95550-ec45-4b05-b21e-0c1f0a03afdf, 4d2405f1-b27d-40c3-a8bf-bc2da685394e, 3b3b9ca2-1c39-42d2-b098-7fd5ec0d3e69, 8d91e1d9-300f-459d-b8b4-fe2a9a881891, 6d616ef5-1f61-42ad-8d68-b3db987eb370, c6e0dd66-faf9-4e62-8a6a-e821085c914e, 980a684d-4747-4ead-84ce-6d9b5e00cc92, 4a71bd4e-7f16-4fd1-9098-6d5d74120419]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: overview/00-contract-and-thresholds.md }
---

# What fits in 80 KiB?

[Commit Golf · 009](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/009/)

A Pareto reader may have a hard limit of 80 KiB, or **81,920 bytes**. This example keeps all accepted records within each track at or below that limit and asks for the smallest cycle count. It retains every tie.

| Pareto track | All accepted | At most 80 KiB | Fastest eligible IDs | Cycles | Proof bytes |
|---|---:|---:|---|---:|---:|
| [Base Pareto](../overview/pareto.md) | 441 | 320 | [c11398f2](../submissions/c11398f2.md) | 492,436,919 | 81,408 |
| [64→32 Pareto](../overview/64-32-pareto.md) | 82 | 76 | [cf889e24](../submissions/cf889e24.md) | 1,184,658,798 | 75,776 |
| [96→32 Pareto](../overview/96-32-pareto.md) | 96 | 91 | [8c865934](../submissions/8c865934.md) | 823,718,126 | 72,927 |

On Base Pareto, [0bd01f9a](../submissions/0bd01f9a.md) by `yukonautominer` reports 464,736,910 cycles and 152,288 bytes. At 80 KiB it no longer qualifies. [c11398f2](../submissions/c11398f2.md) by `yukonautominer` fits at 81,408 bytes, using 27,700,009 more cycles.


## Which budgets changed

**96→32 Pareto.** At every integer limit from **66,408 to 67,231 bytes** the fastest eligible result now takes 940,233,509 cycles. The same submission replaces 20 earlier choices. Nineteen of those left the boundary. The twentieth still wins just below the interval.

- [66,407 bytes](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/009/#id=2d6ee146-d76c-4079-9e92-e2e568be5947&bytes=66407) still selects yukonautominer · [2d6ee146](../submissions/2d6ee146.md). Its proof uses 66,400 bytes.
- At [66,408](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/009/#id=ecc7b746-ad20-4f3b-8cc8-f9df965b19de&bytes=66408), Baker272 · [ecc7b746](../submissions/ecc7b746.md) fits and saves 85,735,688 cycles against that choice.
- [67,231](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/009/#id=ecc7b746-ad20-4f3b-8cc8-f9df965b19de&bytes=67231) still selects the new result. At [67,232](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/009/#id=6d616ef5-1f61-42ad-8d68-b3db987eb370&bytes=67232), yukonautominer · [6d616ef5](../submissions/6d616ef5.md) takes over with 3,391,101 fewer cycles.

Compare [008](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-008/data/records.json) with [009](../data/records.json). Each row covers inclusive byte limits with the same winners in both snapshots. The links open the new result at the lower endpoint. Filter all accepted pairs by proof size first and keep every eligible ID at the minimum cycle count.

| Limit in bytes | Fastest in 008 | Fastest in 009 | Cycles saved |
|---|---|---|---:|
| [66,408–66,415](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/009/#id=ecc7b746-ad20-4f3b-8cc8-f9df965b19de&bytes=66408) | yukonautominer · [2d6ee146](../submissions/2d6ee146.md) | Baker272 · [ecc7b746](../submissions/ecc7b746.md) | 85,735,688 |
| [66,416–66,431](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/009/#id=ecc7b746-ad20-4f3b-8cc8-f9df965b19de&bytes=66416) | yukonautominer · [dd23421a](../submissions/dd23421a.md) | Baker272 · [ecc7b746](../submissions/ecc7b746.md) | 77,871,509 |
| [66,432–66,447](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/009/#id=ecc7b746-ad20-4f3b-8cc8-f9df965b19de&bytes=66432) | yukonautominer · [e93f6b71](../submissions/e93f6b71.md) | Baker272 · [ecc7b746](../submissions/ecc7b746.md) | 68,958,062 |
| [66,448–66,463](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/009/#id=ecc7b746-ad20-4f3b-8cc8-f9df965b19de&bytes=66448) | yukonautominer · [7401adcc](../submissions/7401adcc.md) | Baker272 · [ecc7b746](../submissions/ecc7b746.md) | 61,094,319 |
| [66,464–66,479](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/009/#id=ecc7b746-ad20-4f3b-8cc8-f9df965b19de&bytes=66464) | yukonautominer · [66f42f36](../submissions/66f42f36.md) | Baker272 · [ecc7b746](../submissions/ecc7b746.md) | 57,203,103 |
| [66,480–66,495](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/009/#id=ecc7b746-ad20-4f3b-8cc8-f9df965b19de&bytes=66480) | yukonautominer · [ca5604bf](../submissions/ca5604bf.md) | Baker272 · [ecc7b746](../submissions/ecc7b746.md) | 52,705,737 |
| [66,496–66,511](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/009/#id=ecc7b746-ad20-4f3b-8cc8-f9df965b19de&bytes=66496) | yukonautominer · [b82d0777](../submissions/b82d0777.md) | Baker272 · [ecc7b746](../submissions/ecc7b746.md) | 48,036,243 |
| [66,512–66,527](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/009/#id=ecc7b746-ad20-4f3b-8cc8-f9df965b19de&bytes=66512) | yukonautominer · [c9fc695f](../submissions/c9fc695f.md) | Baker272 · [ecc7b746](../submissions/ecc7b746.md) | 44,849,625 |
| [66,528–66,575](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/009/#id=ecc7b746-ad20-4f3b-8cc8-f9df965b19de&bytes=66528) | yukonautominer · [6a80c1cb](../submissions/6a80c1cb.md) | Baker272 · [ecc7b746](../submissions/ecc7b746.md) | 39,647,721 |
| [66,576–66,591](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/009/#id=ecc7b746-ad20-4f3b-8cc8-f9df965b19de&bytes=66576) | yukonautominer · [cca813e1](../submissions/cca813e1.md) | Baker272 · [ecc7b746](../submissions/ecc7b746.md) | 31,777,399 |
| [66,592–66,639](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/009/#id=ecc7b746-ad20-4f3b-8cc8-f9df965b19de&bytes=66592) | yukonautominer · [06b39804](../submissions/06b39804.md) | Baker272 · [ecc7b746](../submissions/ecc7b746.md) | 31,476,274 |
| [66,640–66,655](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/009/#id=ecc7b746-ad20-4f3b-8cc8-f9df965b19de&bytes=66640) | yukonautominer · [75c3aecd](../submissions/75c3aecd.md) | Baker272 · [ecc7b746](../submissions/ecc7b746.md) | 23,691,950 |
| [66,656–66,719](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/009/#id=ecc7b746-ad20-4f3b-8cc8-f9df965b19de&bytes=66656) | yukonautominer · [9cbb769e](../submissions/9cbb769e.md) | Baker272 · [ecc7b746](../submissions/ecc7b746.md) | 22,370,862 |
| [66,720–66,783](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/009/#id=ecc7b746-ad20-4f3b-8cc8-f9df965b19de&bytes=66720) | yukonautominer · [94b0b8a9](../submissions/94b0b8a9.md) | Baker272 · [ecc7b746](../submissions/ecc7b746.md) | 19,424,846 |
| [66,784–66,815](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/009/#id=ecc7b746-ad20-4f3b-8cc8-f9df965b19de&bytes=66784) | yukonautominer · [04f051a8](../submissions/04f051a8.md) | Baker272 · [ecc7b746](../submissions/ecc7b746.md) | 16,803,495 |
| [66,816–66,847](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/009/#id=ecc7b746-ad20-4f3b-8cc8-f9df965b19de&bytes=66816) | yukonautominer · [1562935d](../submissions/1562935d.md) | Baker272 · [ecc7b746](../submissions/ecc7b746.md) | 15,205,511 |
| [66,848–66,911](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/009/#id=ecc7b746-ad20-4f3b-8cc8-f9df965b19de&bytes=66848) | yukonautominer · [b0f95550](../submissions/b0f95550.md) | Baker272 · [ecc7b746](../submissions/ecc7b746.md) | 11,011,389 |
| [66,912–67,007](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/009/#id=ecc7b746-ad20-4f3b-8cc8-f9df965b19de&bytes=66912) | yukonautominer · [4d2405f1](../submissions/4d2405f1.md) | Baker272 · [ecc7b746](../submissions/ecc7b746.md) | 8,390,038 |
| [67,008–67,071](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/009/#id=ecc7b746-ad20-4f3b-8cc8-f9df965b19de&bytes=67008) | yukonautominer · [3b3b9ca2](../submissions/3b3b9ca2.md) | Baker272 · [ecc7b746](../submissions/ecc7b746.md) | 6,946,907 |
| [67,072–67,231](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/009/#id=ecc7b746-ad20-4f3b-8cc8-f9df965b19de&bytes=67072) | yukonautominer · [8d91e1d9](../submissions/8d91e1d9.md) | Baker272 · [ecc7b746](../submissions/ecc7b746.md) | 4,326,780 |

The 96→32 boundary went from 42 to 24 IDs. The new result’s [four declared additions](https://api.yukon.org/api/submissions/ecc7b746-ad20-4f3b-8cc8-f9df965b19de/attribution) were pending. Its reported digest appears on no other accepted submission in this capture. The data alone do not identify a cause.

**Check a tie as well.** No fastest fit changed on Base or 64→32. At 65,273 through 65,471 bytes each has two equally fast IDs, although only the smaller proof of the pair is nondominated. Open [Base](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/009/#id=980a684d-4747-4ead-84ce-6d9b5e00cc92&bytes=65273) or [64→32](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/009/#id=4a71bd4e-7f16-4fd1-9098-6d5d74120419&bytes=65273). At [81,920 bytes](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/009/#id=8c865934-4145-4c56-9853-d5eb4584ec52&bytes=81920) the 96→32 choice is still piyushjha0409 · [8c865934](../submissions/8c865934.md).


## Reader corrections for 001 and 002

In 001, `bytes=81,920` could silently select the unrestricted Base Pareto answer. A pasted 13-digit value could also be truncated. In 002 a hand-edited key such as `BYTES=0` could still show an unrestricted comparison. In 009 these inputs suppress the budget result and the share link. Use lowercase `bytes` once with 1 to 12 digits and no separators. [Check the intended 80 KiB result](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/009/#id=c11398f2-7943-46ae-b57d-76b98c0983f9&bytes=81920). To remove the cap, omit the key or clear the field.

## How to repeat it

Choose one track and a byte budget. Filter eligible accepted IDs. Minimize cycles within that set and list all rows matching the minimum. For a full tradeoff curve retain every pair that no other eligible pair dominates. A byte cap alone is monotone, so any point that dominates a fitting point also fits. An eligibility rule about source or origin can remove a dominating record, which is why the reader starts from all accepted rows.

For a budget below the smallest recorded proof, the correct answer is “no observed fit”. The data do not establish a minimum possible proof size. [The skyline operation](../papers/skyline2001.md) explains why dropping a single dimension changes the question. [Reproduce the query](../overview/02-reproduce.md).

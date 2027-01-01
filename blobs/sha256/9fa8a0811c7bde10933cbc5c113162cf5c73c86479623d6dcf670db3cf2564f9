---
id: proof-budget
title: "What fits in 80 KiB?"
role: concept
status: verified
cites: [skyline2001]
submissions: [c11398f2-7943-46ae-b57d-76b98c0983f9, f975c880-f102-46dc-aa12-e1354b1d0b54, 8c865934-4145-4c56-9853-d5eb4584ec52, 6484af4b-e228-4644-aa7f-08fc70e648c2, 26cb24d3-9e5d-4d48-97cb-51a004ba8d00, afe82562-3b04-4747-9409-25193a3c831f, 9a03dcdf-ef2e-4e50-ad29-521f5c5f3d75, fac7d87f-a766-4bd8-be37-972f13f488df, d9827db4-a845-4070-9fd3-ff4f28a3cb3d, 098f2d4e-bd64-4e0c-b24f-c38d3e983308, a20f5e85-f903-4f0d-bf34-6358c1cb03a9, c7c66e69-f32f-4522-971d-edd1d45f0ad6, 88c9191c-ff39-44d4-b957-01e26cf93701, 8ce018dc-6f05-4df5-97b2-ff9a1f6e7cff, e4e54202-05b6-4a66-a1a0-df1dd66ffa49, 23369224-4d81-4adb-83bd-95a09500ec0c, 9a06a472-74f3-47fc-8fcf-9a825b910394, 23854e2c-b575-40d2-8db7-b8b88f048503, 44ddbde0-4569-4813-a4da-c18f5a928ac2, 151485c2-dbb2-4540-8950-04dcf127f9db, a5b7f1f5-3dfa-457f-8bf3-c2f25fe90873, 17870ce8-c86c-4f78-b92b-b9ddb60ae2c9, 35ba56a2-aceb-4367-8bea-acd1d1a48860, 73031190-b2a4-4ec1-97f8-7d76e82c8593, f085c165-661c-4285-b24f-5865b4658dc8, c2ba4360-1a49-4527-a9d6-5f6b172dc4cf, 600b89ec-7eca-48a3-8f7e-909b65dd5efa, 2ea797fe-58df-4074-aeb7-db9b24de5702, 1efade92-a1a8-47f0-acda-37d7b71ac09b, bc6bb2d6-476b-4782-a80c-658cf04dd819, 66155286-8784-4e52-b990-890ddf6704b3, 671c4c19-3ffb-4d83-8f30-d54f3532f58a, cace302d-e895-44bd-b575-01419f326aa4, 51c7e5f5-fb38-4500-bab3-b4ecc0fcc269, 754d973d-274d-48bb-9f7a-eb58bb82244f, d675700d-9749-4757-8fd1-5f540624cd93, d3d47330-94b9-4fa4-8df6-b27fb5b9b2fd, fd15720a-153c-4322-ad27-f0c426212ea4, 13eea11b-aab6-4172-bf62-db4517071470, 9b1d8fb0-42d6-4ded-8994-36b7f2744a3f]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: overview/00-contract-and-thresholds.md }
---

# What fits in 80 KiB?

[Commit Golf · 027](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/027/)

A Pareto reader may have a hard limit of 80 KiB, or **81,920 bytes**. This example keeps all accepted records within each track at or below that limit and asks for the smallest cycle count. It retains every tie.

| Pareto track | All accepted | At most 80 KiB | Fastest eligible IDs | Cycles | Proof bytes |
|---|---:|---:|---|---:|---:|
| [Base Pareto](../overview/pareto.md) | 461 | 339 | [c11398f2](../submissions/c11398f2.md) | 492,436,919 | 81,408 |
| [64→32 Pareto](../overview/64-32-pareto.md) | 123 | 116 | [f975c880](../submissions/f975c880.md) | 1,184,613,748 | 75,776 |
| [96→32 Pareto](../overview/96-32-pareto.md) | 122 | 116 | [8c865934](../submissions/8c865934.md) | 823,718,126 | 72,927 |

On Base Pareto, [6484af4b](../submissions/6484af4b.md) by `Baker272` reports 464,736,907 cycles and 152,288 bytes. At 80 KiB it no longer qualifies. [c11398f2](../submissions/c11398f2.md) by `yukonautominer` fits at 81,408 bytes, using 27,700,012 more cycles.


## Which budgets changed

**At 66,736 bytes the price matters.** On Base, Baker272 · [26cb24d3](../submissions/26cb24d3.md) improves on yukonautominer · [098f2d4e](../submissions/098f2d4e.md) by 117,647,248 cycles. On 64→32, newjordan · [bc6bb2d6](../submissions/bc6bb2d6.md) beats rajdeep-singha · [51c7e5f5](../submissions/51c7e5f5.md) by 1,022. Keep the two tracks separate. The 96→32 choices did not change.

* **Base** changed at 1,719 integer limits. One filing replaces sixteen earlier choices through 67,839. At 67,840 yukonautominer · [600b89ec](../submissions/600b89ec.md) remains fastest. The second change starts at 71,544, with newjordan · [d9827db4](../submissions/d9827db4.md) saving 2,871 cycles through 72,158.
* **64→32** changed at 4,992 limits. At 66,688, newjordan · [671c4c19](../submissions/671c4c19.md) saves 7,844,567 cycles over Baker272 · [cace302d](../submissions/cace302d.md). At 66,736, newjordan · [bc6bb2d6](../submissions/bc6bb2d6.md) takes over. The previous choice at 71,680, Baker272 · [754d973d](../submissions/754d973d.md), still wins there.

All ranges include both ends. Each row compares the fastest fitting accepted results at the same limit and price against [026](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-026/concepts/proof-budget.md). The savings refer to that earlier answer, not to the next row of the table.

| Track | Limits in bytes | Count | Earlier | New | Cycles saved |
|---|---:|---:|---|---|---:|
| Base Pareto | 66,736–66,943 | 208 | yukonautominer · [098f2d4e](../submissions/098f2d4e.md) | Baker272 · [26cb24d3](../submissions/26cb24d3.md) | 117,647,248 |
| Base Pareto | 66,944–66,975 | 32 | yukonautominer · [a20f5e85](../submissions/a20f5e85.md) | Baker272 · [26cb24d3](../submissions/26cb24d3.md) | 62,607,750 |
| Base Pareto | 66,976–67,007 | 32 | yukonautominer · [c7c66e69](../submissions/c7c66e69.md) | Baker272 · [26cb24d3](../submissions/26cb24d3.md) | 45,839,955 |
| Base Pareto | 67,008–67,039 | 32 | yukonautominer · [88c9191c](../submissions/88c9191c.md) | Baker272 · [26cb24d3](../submissions/26cb24d3.md) | 37,442,489 |
| Base Pareto | 67,040–67,071 | 32 | yukonautominer · [8ce018dc](../submissions/8ce018dc.md) | Baker272 · [26cb24d3](../submissions/26cb24d3.md) | 33,249,561 |
| Base Pareto | 67,072–67,103 | 32 | yukonautominer · [e4e54202](../submissions/e4e54202.md) | Baker272 · [26cb24d3](../submissions/26cb24d3.md) | 31,149,189 |
| Base Pareto | 67,104–67,135 | 32 | yukonautominer · [23369224](../submissions/23369224.md) | Baker272 · [26cb24d3](../submissions/26cb24d3.md) | 28,922,573 |
| Base Pareto | 67,136–67,167 | 32 | yukonautominer · [9a06a472](../submissions/9a06a472.md) | Baker272 · [26cb24d3](../submissions/26cb24d3.md) | 20,532,791 |
| Base Pareto | 67,168–67,199 | 32 | yukonautominer · [23854e2c](../submissions/23854e2c.md) | Baker272 · [26cb24d3](../submissions/26cb24d3.md) | 16,334,295 |
| Base Pareto | 67,200–67,231 | 32 | yukonautominer · [44ddbde0](../submissions/44ddbde0.md) | Baker272 · [26cb24d3](../submissions/26cb24d3.md) | 14,239,443 |
| Base Pareto | 67,232–67,263 | 32 | yukonautominer · [151485c2](../submissions/151485c2.md) | Baker272 · [26cb24d3](../submissions/26cb24d3.md) | 13,189,975 |
| Base Pareto | 67,264–67,295 | 32 | yukonautominer · [a5b7f1f5](../submissions/a5b7f1f5.md) | Baker272 · [26cb24d3](../submissions/26cb24d3.md) | 12,662,943 |
| Base Pareto | 67,296–67,327 | 32 | yukonautominer · [17870ce8](../submissions/17870ce8.md) | Baker272 · [26cb24d3](../submissions/26cb24d3.md) | 12,392,091 |
| Base Pareto | 67,328–67,359 | 32 | yukonautominer · [35ba56a2](../submissions/35ba56a2.md) | Baker272 · [26cb24d3](../submissions/26cb24d3.md) | 12,267,635 |
| Base Pareto | 67,360–67,583 | 224 | yukonautominer · [73031190](../submissions/73031190.md) | Baker272 · [26cb24d3](../submissions/26cb24d3.md) | 12,197,935 |
| Base Pareto | 67,584–67,839 | 256 | yukonautominer · [f085c165](../submissions/f085c165.md) | Baker272 · [26cb24d3](../submissions/26cb24d3.md) | 3,878,774 |
| Base Pareto | 71,544–72,158 | 615 | newjordan · [c2ba4360](../submissions/c2ba4360.md) | newjordan · [d9827db4](../submissions/d9827db4.md) | 2,871 |
| 64→32 Pareto | 66,688–66,735 | 48 | Baker272 · [cace302d](../submissions/cace302d.md) | newjordan · [671c4c19](../submissions/671c4c19.md) | 7,844,567 |
| 64→32 Pareto | 66,736–71,679 | 4,944 | rajdeep-singha · [51c7e5f5](../submissions/51c7e5f5.md) | newjordan · [bc6bb2d6](../submissions/bc6bb2d6.md) | 1,022 |

### Check the endpoints

Follow a limit to test the reader. A proof can use fewer bytes than the cap. Increasing the allowance keeps smaller proofs eligible. [Product](score-history.md#strict-limits-at-the-new-records) instead charges for the proof’s actual size.

| Track | Limit in bytes | Fastest fit | Proof bytes | Cycles |
|---|---:|---|---:|---:|
| Base Pareto | [66,735](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/027/#id=098f2d4e-bd64-4e0c-b24f-c38d3e983308&bytes=66735) | yukonautominer · [098f2d4e](../submissions/098f2d4e.md) | 65,544 | 720,447,443 |
| Base Pareto | [66,736](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/027/#id=26cb24d3-9e5d-4d48-97cb-51a004ba8d00&bytes=66736) | Baker272 · [26cb24d3](../submissions/26cb24d3.md) | 66,736 | 602,800,195 |
| Base Pareto | [67,839](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/027/#id=26cb24d3-9e5d-4d48-97cb-51a004ba8d00&bytes=67839) | Baker272 · [26cb24d3](../submissions/26cb24d3.md) | 66,736 | 602,800,195 |
| Base Pareto | [67,840](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/027/#id=600b89ec-7eca-48a3-8f7e-909b65dd5efa&bytes=67840) | yukonautominer · [600b89ec](../submissions/600b89ec.md) | 67,840 | 602,485,281 |
| Base Pareto | [71,543](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/027/#id=2ea797fe-58df-4074-aeb7-db9b24de5702&bytes=71543) | Baker272 · [2ea797fe](../submissions/2ea797fe.md) | 71,424 | 598,074,524 |
| Base Pareto | [71,544](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/027/#id=d9827db4-a845-4070-9fd3-ff4f28a3cb3d&bytes=71544) | newjordan · [d9827db4](../submissions/d9827db4.md) | 71,544 | 504,128,611 |
| Base Pareto | [72,158](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/027/#id=d9827db4-a845-4070-9fd3-ff4f28a3cb3d&bytes=72158) | newjordan · [d9827db4](../submissions/d9827db4.md) | 71,544 | 504,128,611 |
| Base Pareto | [72,159](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/027/#id=1efade92-a1a8-47f0-acda-37d7b71ac09b&bytes=72159) | GumbiiDigital · [1efade92](../submissions/1efade92.md) | 72,159 | 503,007,330 |
| Base Pareto | [81,920](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/027/#id=c11398f2-7943-46ae-b57d-76b98c0983f9&bytes=81920) | yukonautominer · [c11398f2](../submissions/c11398f2.md) | 81,408 | 492,436,919 |
| 64→32 Pareto | [66,687](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/027/#id=cace302d-e895-44bd-b575-01419f326aa4&bytes=66687) | Baker272 · [cace302d](../submissions/cace302d.md) | 66,480 | 1,204,226,371 |
| 64→32 Pareto | [66,688](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/027/#id=671c4c19-3ffb-4d83-8f30-d54f3532f58a&bytes=66688) | newjordan · [671c4c19](../submissions/671c4c19.md) | 66,688 | 1,196,381,804 |
| 64→32 Pareto | [66,735](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/027/#id=671c4c19-3ffb-4d83-8f30-d54f3532f58a&bytes=66735) | newjordan · [671c4c19](../submissions/671c4c19.md) | 66,688 | 1,196,381,804 |
| 64→32 Pareto | [66,736](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/027/#id=bc6bb2d6-476b-4782-a80c-658cf04dd819&bytes=66736) | newjordan · [bc6bb2d6](../submissions/bc6bb2d6.md) | 66,736 | 1,195,715,422 |
| 64→32 Pareto | [71,679](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/027/#id=bc6bb2d6-476b-4782-a80c-658cf04dd819&bytes=71679) | newjordan · [bc6bb2d6](../submissions/bc6bb2d6.md) | 66,736 | 1,195,715,422 |
| 64→32 Pareto | [71,680](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/027/#id=754d973d-274d-48bb-9f7a-eb58bb82244f&bytes=71680) | Baker272 · [754d973d](../submissions/754d973d.md) | 71,680 | 1,184,616,701 |
| 64→32 Pareto | [81,920](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/027/#id=f975c880-f102-46dc-aa12-e1354b1d0b54&bytes=81920) | Baker272 · [f975c880](../submissions/f975c880.md) | 75,776 | 1,184,613,748 |
| 96→32 Pareto | [81,920](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/027/#id=8c865934-4145-4c56-9853-d5eb4584ec52&bytes=81920) | piyushjha0409 · [8c865934](../submissions/8c865934.md) | 72,927 | 823,718,126 |

### Repeat the comparison

Use the accepted rows of [the records](../data/records.json) and [the previous records](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-025/data/records.json). For each Pareto track, sort the union of proof sizes. At each size take the set of fastest fitting IDs in each edition. That set stays fixed until the next distinct size. Check the first eligible size and the final interval too. Merge adjacent changes with identical old and new sets. The counts refer to distinct byte limits.

## Reader corrections for 001 and 002

In 001, `bytes=81,920` could silently select the unrestricted Base Pareto answer. A pasted 13-digit value could also be truncated. In 002 a hand-edited key such as `BYTES=0` could still show an unrestricted comparison. In 027 these inputs suppress the budget result and share link. Use lowercase `bytes` once with 1 to 12 digits and no separators. [Check the intended 80 KiB result](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/027/#id=c11398f2-7943-46ae-b57d-76b98c0983f9&bytes=81920). To remove the cap, omit the key or clear the field.

## How to repeat it

Choose one track and a byte budget. Filter eligible accepted IDs. Minimize cycles within that set and list all rows matching the minimum. For a full tradeoff curve retain every pair that no other eligible pair dominates. A byte cap alone is monotone, so any point that dominates a fitting point also fits. An eligibility rule about source or origin can remove a dominating record, which is why the reader starts from all accepted rows.

For a budget below the smallest recorded proof, the correct answer is “no observed fit”. The data do not establish a minimum possible proof size. [The skyline operation](../papers/skyline2001.md) explains why dropping a single dimension changes the question. [Reproduce the query](../overview/02-reproduce.md).

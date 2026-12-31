---
id: digest-comparisons
title: "One digest does not predict one cost pair"
role: negative-result
status: refuted-negative
cites: [provenance2001]
submissions: [e7e18f2b-d0c5-410e-adf8-41be33d50af0, a7d35280-c53f-40e6-8c1d-71765d19bf8b, 9b8735d7-7e4f-4590-80e2-ffc57fac472d, 8c865934-4145-4c56-9853-d5eb4584ec52]
relations:
  - { rel: derives-from, target: data/comparisons.json }
  - { rel: derives-from, target: data/records.json }
---

# One digest does not predict one cost pair

[Commit Golf · 023](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/023/)

The reported artifact digest alone cannot identify a unique pair of certified costs across tracks. In 1005 measured records, 168 reported digests occur across tracks, covering 355 records. Of these groups 15 contain more than one cost pair. This count includes the measured rejections.

## Check two accepted records

Both report `bab3f0231b073c012ce6f7fe84ad9df6fd4cb611553a306c7c71c36cd73aaf29`. Base Pareto charges 8 cycles per permutation and 64→32 Pareto charges 30. The two prices prevent a like-for-like comparison of the cycle totals. [Check the price schedules](../overview/00-contract-and-thresholds.md).

| Case and public record | Credit | Track | Cycles per permutation | Cycles | Bytes |
|---|---|---|---:|---:|---:|
| [e7e18f2b](../submissions/e7e18f2b.md) · [e7e18f2b-d0c5-410e-adf8-41be33d50af0](https://api.yukon.org/api/submissions/e7e18f2b-d0c5-410e-adf8-41be33d50af0) | `zkfriendly` | Base Pareto | 8 | 621,312,545 | 69,632 |
| [a7d35280](../submissions/a7d35280.md) · [a7d35280-c53f-40e6-8c1d-71765d19bf8b](https://api.yukon.org/api/submissions/a7d35280-c53f-40e6-8c1d-71765d19bf8b) | `dadon` | 64→32 Pareto | 30 | 1,359,510,049 | 69,632 |

Keep both submissions, both costs and both credit lines. The comparison alone cannot assign the difference to any particular change or establish reuse. This is a counterexample to merging results by the digest field.

## Hold the track fixed

Two accepted 96→32 Pareto rows also share a reported digest within one track. [9b8735d7](https://api.yukon.org/api/submissions/9b8735d7-7e4f-4590-80e2-ffc57fac472d) by `dadon` reports 823,720,390 cycles and [8c865934](https://api.yukon.org/api/submissions/8c865934-4145-4c56-9853-d5eb4584ec52) by `piyushjha0409` reports 823,718,126. Both report 72,927 bytes. The common track removes the difference in pricing. The records alone do not explain the difference in cycles.

Recheck the ID, track, revision, metric units and contract before grouping measurements. Revisit the comparison if Yukon corrects a record or revises the prices. [Cross-track groups](../data/comparisons.json) · [All records](../data/records.json) · [Source fields](../concepts/revisions.md)

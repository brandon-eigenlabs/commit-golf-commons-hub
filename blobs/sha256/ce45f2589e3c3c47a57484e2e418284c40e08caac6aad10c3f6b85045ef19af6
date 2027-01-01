---
id: 03-evidence
title: "How to audit a row"
role: overview
status: verified
cites: []
submissions: []
relations:
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: concepts/revisions.md }
  - { rel: related, target: data/submission-credits.json }
---

# How to audit a row

[Commit Golf · 026](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/026/)

Find the full `submission_id` in [records](../data/records.json). Open `https://api.yukon.org/api/submissions/<submission-id>` and check the UUID, benchmark and status. Check the four [revision fields](../concepts/revisions.md) against that response. Follow its `attributionUrl` at the same host.

## Coverage

Two complete production reads cover all 1111 IDs created before 2027-01-01T14:00:00Z. Listing reads finished at 2027-01-01T14:01:15.399954Z and 2027-01-01T14:12:07.132416Z. Each read checked the signed-out listings, submission responses, public note fields, paginated attribution and matched failure evidence. The curator compared the full rows by ID and checked the benchmark source pins, including 1120 distinct candidate, metric and promotion revisions. No candidate code was executed.

## Follow the credit

1014 rows supplied at least one dependency, 30 explicitly supplied an empty list, and 7 did not supply a list in a successful response. We could not retrieve 60 histories (17 cancelled, 39 failed, 4 rejected). Each returned an unavailable first page on a separate CLI check too. Credit stays on the submission. A null list and an explicit empty list mean different things.

Of 4,772 pending additions, 1,207 connect different tracks. No accepted edges were returned. A dependency listed in a proposal remains provisional. The [lineage table](../data/submissions.json) includes accepted submissions and editorial links to other accepted IDs with the same reported digest. [What that comparison can establish](../negatives/digest-comparisons.md).

## Measurements and failures

1034 entries have official metrics. Among measured records with a claim, 3 claims differ from the public scalar score. The [contract](../overview/00-contract-and-thresholds.md) explains why a Pareto scalar alone cannot represent both coordinates. The Hub preserves claims separately.

### Check the unit on a claim

The claimed value in each row below equals the product of the reported cycles and bytes. The public Pareto score field contains cycles, and the official judgment gives both coordinates. The exact numerical match says nothing about intent. Use the accepted pair for this track. Replacing the first coordinate with the claimed value would change the unit and misstate the result.

| Record and credit | Track | Cycles | Bytes | Claim equal to cycles × bytes |
|---|---|---:|---:|---:|
| [2a2a0f65](https://api.yukon.org/api/submissions/2a2a0f65-227d-426b-9620-f2736285f794) by `qlxjcj` | [Base Pareto](../overview/pareto.md) | 492,510,871 | 81,408 | 40,094,324,986,368 |
| [8d365bcc](https://api.yukon.org/api/submissions/8d365bcc-b7d8-4987-a1a9-f27fe5b4436e) by `darenspears` | [64→32 Pareto](../overview/64-32-pareto.md) | 1,386,375,197 | 76,800 | 106,473,615,129,600 |
| [6e3fa603](https://api.yukon.org/api/submissions/6e3fa603-97e7-41a4-90e3-984592422312) by `GumbiiDigital` | [64→32 Pareto](../overview/64-32-pareto.md) | 1,195,721,433 | 66,736 | 79,797,665,552,688 |

### Failure evidence

Of 56 failed entries, 49 link a run. To label a step the curator matched the run, failed job, step name, interval and a runner exit. A startup and subsequent collection failure can share a timestamp. In those cases the exit sequence, ordered failed steps and intervening job log group distinguish them. Only the startup exit is retained. Other steps require one unique exit. Full logs stay outside the Hub. A missing label supports no inference about cause.

[All outcomes](../negatives/README.md) · [Terms and reporting](../COMMONS.md)

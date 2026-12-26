---
id: revisions
title: "Which commit does a result identify?"
role: concept
status: verified
cites: [provenance2001]
submissions: [1ed9f67f-3d2d-46f9-a757-06d30455efba]
relations:
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: negatives/digest-comparisons.md }
---

# Which commit does a result identify?

[Commit Golf · 005](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/005/)

Use a single submission UUID to join [normalized records](../data/records.json), the [accepted table](../data/frontier.json) and the public Yukon response. The benchmark pin identifies the track at capture. A submission can predate that pin.

| Where to look | What it records |
|---|---|
| `submissionCommitSha` | Submitted revision |
| `evaluatedCommitSha` | Explicit evaluation revision, where Yukon provides one |
| `evaluationSourceRef` | Evaluation source, distinct from the candidate |
| `promotedSourceRef` | Revision after promotion |
| `officialMetrics.contractCommit` | Commit reported in the measurement |
| `officialMetrics.artifactDigest` | Artifact identifier recorded with the result |

All 594 accepted Pareto rows have matching submitted, evaluated and metric commits. Both score and validity evidence identify the same revision and the track’s source. All 210 Product acceptances lack an explicit evaluated commit, and the submitted and metric commits agree. 20 measured rejections have a metric commit but no submitted, evaluated or promoted commit in the listing.

## When the hashes differ

Among Product acceptances, 172 matched their promoted revision exactly. Of the 38 differing pairs, 23 had identical trees. The remaining 15 differed only outside the relevant submission directory. A matching subtree establishes recorded file equality under that directory. It cannot reconstruct an absent evaluation receipt.

For [1ed9f67f](../submissions/1ed9f67f.md) by `hybridnoise`, the [submitted](https://github.com/Layr-Labs/commit.golf/commit/6f041a5d44fc29976cb416ece2838fe5bbd4dee0) and [promoted](https://github.com/Layr-Labs/commit.golf/commit/871f808eeb36eaf15d733cb371a4f6b221db0a3d) revisions differ. The complete Git trees differ at 27 paths, all outside `submission`. Affected top-level directories include `submission-commit-golf-64-32-product`, `submission-commit-golf-96-32-product`. The editable directory resolves to tree `8d82456e0e86f7f76faf291286e88586c686cae3` in both revisions.

Compare the two full IDs in a read-only copy of the benchmark repository. Use `git diff-tree --no-commit-id -r --no-renames --name-only <submitted> <promoted>` and compare `git rev-parse <commit>:<editable-directory>` for each revision. If an older commit is no longer a branch head, check its full public ID. Record an unavailable revision as such.

Read the [provenance note](../papers/provenance2001.md). A Git parent, a matching digest and a citation are different evidence from an accepted Yukon dependency edge.

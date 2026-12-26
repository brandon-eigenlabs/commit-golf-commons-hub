---
id: promotion-scope
title: "Check the next differing promotion"
role: lead
status: benchmark-ready
cites: [provenance2001]
submissions: [1ed9f67f-3d2d-46f9-a757-06d30455efba, cfff5595-2e68-4bde-a1fd-196b03e609e7]
relations:
  - { rel: derives-from, target: concepts/revisions.md }
---

# Check the next differing promotion

[Commit Golf · 005](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/005/)

**benchmark-ready** · A Product promotion with a different commit ID could preserve the editable subtree while incorporating changes elsewhere.

## Run the comparison

Select a new differing pair from one official record. Resolve both full commit IDs, compare the root trees and the editable directory tree at each revision, and count all changed paths without rename inference. Match the directory with the correct benchmark pinned at capture.

**Required evidence.** One submitted and one promoted Git commit, the two trees and one confirmed track mapping. Metadata suffices. No candidate execution is required.

**Stop when** an object is unavailable or the editable path or its tree changed. Keep the two identities separate and flag the row for a source review. Otherwise record the exact scope of equality.

## Limit of this test

The historical equality of editable subtrees establishes no rule for future promotions or missing evaluation fields. Revisit on a new revision pair or any change to the editable paths.

[Why this test](../concepts/revisions.md) · [1ed9f67f](../submissions/1ed9f67f.md) · [cfff5595](../submissions/cfff5595.md) · [Report the result](../COMMONS.md#contribute-back)

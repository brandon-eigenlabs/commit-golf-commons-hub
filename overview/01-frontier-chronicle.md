---
id: 01-frontier-chronicle
title: "Six tracks, six separate comparisons"
role: overview
status: verified
cites: []
submissions: []
relations:
  - { rel: derives-from, target: data/comparisons.json }
  - { rel: related, target: overview/00-contract-and-thresholds.md }
---

# Six tracks, six separate comparisons

[Commit Golf · 020](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/020/)

Open a Product track for its accepted steps by publication time. Open a Pareto track for the tradeoff between cycles and bytes. These are reconstructed from the accepted records under the [track rules](../overview/00-contract-and-thresholds.md). Submissions created before **2026-12-31T02:15:00Z**. Statuses read through **2026-12-31T02:34:34Z**. Later submissions belong to a later edition.

| Track | Submitted | Accepted | Other | Result |
|---|---:|---:|---:|---|
| [Base Product](../overview/product.md) | 150 | 114 | 36 | 36,072,496,461,672 cycle-bytes |
| [Base Pareto](../overview/pareto.md) | 478 | 451 | 27 | 34 nondominated IDs |
| [64→32 Product](../overview/64-32-product.md) | 87 | 76 | 11 | 79,797,963,929,344 cycle-bytes |
| [64→32 Pareto](../overview/64-32-pareto.md) | 105 | 103 | 2 | 10 nondominated IDs |
| [96→32 Product](../overview/96-32-product.md) | 101 | 93 | 8 | 57,984,176,386,593 cycle-bytes |
| [96→32 Pareto](../overview/96-32-pareto.md) | 130 | 119 | 11 | 23 nondominated IDs |

Base means 64 → 32 bytes and eight cycles per permutation. Both 64→32 and 96→32 named variants charge 30 per permutation. Identical numbers on two tracks are separate results.

## Start with a concrete comparison

- [A score changed while a submission waited](../concepts/score-history.md). Reconstruct the creation and publication references.
- [A measured byte limit](../concepts/proof-budget.md). Compare the fastest eligible row with the unrestricted minimum on the same track.
- [One digest, different costs](../negatives/digest-comparisons.md). Check why a digest cannot stand in for track and ID.
- [Study index](04-cases.md) · [Replay code](../overview/02-reproduce.md) · [Full outcomes](../negatives/README.md)

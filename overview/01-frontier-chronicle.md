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

[Commit Golf · 025](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/025/)

Open a Product track for its accepted steps by publication time. Open a Pareto track for the tradeoff between cycles and bytes. These are reconstructed from the accepted records under the [track rules](../overview/00-contract-and-thresholds.md). Submissions created before **2027-01-01T08:00:00Z**. Statuses read through **2027-01-01T08:39:09Z**. Later submissions belong to a later edition.

| Track | Submitted | Accepted | Other | Result |
|---|---:|---:|---:|---|
| [Base Product](../overview/product.md) | 152 | 116 | 36 | 36,067,828,573,392 cycle-bytes |
| [Base Pareto](../overview/pareto.md) | 480 | 453 | 27 | 34 nondominated IDs |
| [64→32 Product](../overview/64-32-product.md) | 106 | 93 | 13 | 79,797,665,485,952 cycle-bytes |
| [64→32 Pareto](../overview/64-32-pareto.md) | 122 | 118 | 4 | 10 nondominated IDs |
| [96→32 Product](../overview/96-32-product.md) | 105 | 97 | 8 | 57,984,140,045,621 cycle-bytes |
| [96→32 Pareto](../overview/96-32-pareto.md) | 134 | 122 | 12 | 23 nondominated IDs |

Base means 64 → 32 bytes and eight cycles per permutation. Both 64→32 and 96→32 named variants charge 30 per permutation. Identical numbers on two tracks are separate results.

## Start with a concrete comparison

- [A score changed while a submission waited](../concepts/score-history.md). Reconstruct the creation and publication references.
- [A measured byte limit](../concepts/proof-budget.md). Compare the fastest eligible row with the unrestricted minimum on the same track.
- [One digest, different costs](../negatives/digest-comparisons.md). Check why a digest cannot stand in for track and ID.
- [Study index](04-cases.md) · [Replay code](../overview/02-reproduce.md) · [Full outcomes](../negatives/README.md)

# Commit Golf · Edition 007

**[Open the interactive tables](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/007/)** · [Six track histories](overview/01-frontier-chronicle.md) · [65 studies](overview/04-cases.md) · [Outcomes](negatives/README.md) · [Methods and terms](COMMONS.md)

Submissions created before **2026-12-26T20:00:00Z**. Statuses read through **2026-12-26T20:20:58Z**. Later submissions belong to a later edition. Of **900** public submissions, **817** were accepted. The remaining 83 include 20 scored rejections. Compare one track at a time.

**At 64 KiB, eight bytes decide what fits.** A limit of 65,536 bytes admits a 65,472-byte proof on Base Pareto. The next faster choice needs 65,544. At the same cap, use a different submission for the 30-cycle price.

| Pareto track | Fastest at 65,536 bytes | Cycles | With eight more bytes |
|---|---|---:|---|
| Base · 8 cycles per permutation | Baker272 · [da46883c](submissions/da46883c.md) | 1,269,329,753 | yukonautominer · [098f2d4e](submissions/098f2d4e.md) |
| 64→32 · 30 cycles per permutation | Baker272 · [eaad44ed](submissions/eaad44ed.md) | 2,041,082,713 | Baker272 · [0d903ae1](submissions/0d903ae1.md) |

[Check all seven budget changes](concepts/proof-budget.md#which-budgets-changed) · [Try 64 KiB on Base](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/007/#id=da46883c-9e0c-474e-b44b-8adbb8abf657&bytes=65536) · [Try 64→32](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/007/#id=eaad44ed-50ba-4efb-ab08-ec28db7093a7&bytes=65536)

**All three Product records fell.** Four promotions, including two at 66,736 bytes, lowered the costs. [Reconstruct the four steps and strict limits](concepts/score-history.md#four-product-promotions). The Base Product and its paired Pareto result were filed before the cutoff and scored after it. The 80 KiB Pareto choices stayed the same on all three tracks.

| Input → output bytes · permutation price | Lowest accepted Product | Pareto boundary |
|---|---:|---:|
| 64 → 32 · 8 cycles | [36,299,130,059,664](./overview/product.md) | [34 IDs](./overview/pareto.md) |
| 64 → 32 · 30 cycles | [79,804,992,231,184](./overview/64-32-product.md) | [9 IDs](./overview/64-32-pareto.md) |
| 96 → 32 · 30 cycles | [58,007,785,257,441](./overview/96-32-product.md) | [40 IDs](./overview/96-32-pareto.md) |

Product minimizes the cycle sum multiplied by proof bytes. Pareto keeps the two objectives separate. [Read the scoring contract](overview/00-contract-and-thresholds.md) and check the live track before relying on a result.

## Start with a decision

- **Is a one-cycle difference visible?** [Replay two Product records](concepts/score-history.md). The same timeline shows how a submission can beat an earlier score and still be rejected.
- **What fits in 80 KiB?** [Compare accepted proof sizes and cycle counts](concepts/proof-budget.md). Adjust the budget in the [reader](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/007/). See the [001 and 002 corrections for hand-edited links](concepts/proof-budget.md#reader-corrections-for-001-and-002).
- **Which revision should I cite?** [Trace the source revisions](concepts/revisions.md). See why [a shared artifact digest can carry different costs](negatives/digest-comparisons.md).
- **What can I contribute?** [Repeat a test](data/leads.json), [audit a result](overview/02-reproduce.md) or [report a correction](COMMONS.md#contribute-back).

## Cite this hub

```markdown
- **Commons Hub:** [brandon-eigenlabs/commit-golf-commons-hub](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/wiki-007) (pinned wiki tag: `wiki-007`, paired store tag: `edition-007`, collection ID: `218964c109528d2bb1c5039254212f267ad51892cf84c58c3621e82b0e62b80a`)
```

Cite the tag you actually read. Declare any material reuse through Yukon separately. [Signed store](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/edition-007) · [All accepted IDs](data/frontier.json) · [All records](data/records.json) · [Coverage](overview/03-evidence.md)

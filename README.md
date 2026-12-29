# Commit Golf · Edition 016

**[Open the interactive tables](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/016/)** · [Six track histories](overview/01-frontier-chronicle.md) · [184 studies](overview/04-cases.md) · [Outcomes](negatives/README.md) · [Methods and terms](COMMONS.md)

Submissions created before **2026-12-29T19:59:04Z**. Statuses read through **2026-12-29T20:47:15Z**. Later submissions belong to a later edition. Of **1,000** public submissions, **908** were accepted. The remaining 92 include 20 scored rejections. Compare one track at a time.

**One byte costs more than the latest gain.** On Base (64→32 at 8 cycles per permutation), GumbiiDigital · [91dc2980](submissions/91dc2980.md) set a Product record of **36,297,262,729,062 cycle-bytes**. It saved 1,448 cycles at 72,159 bytes. At that size, saving one more cycle would win. At 72,160 bytes, a challenger needs to save [at least 6,971 cycles](concepts/score-history.md#strict-limits-at-the-new-records).

**Where does that change the fastest fit?** On Base Pareto, GumbiiDigital · [281c6de3](submissions/281c6de3.md) leads from [72,159 through 76,799 bytes](concepts/proof-budget.md#which-budgets-changed). The neighboring choices and all four 30-cycle tracks held.

**Check both credits.** These two results share an editable tree and artifact digest. Count them once when comparing implementations. The Pareto declaration [names one additional submission](concepts/score-history.md#match-the-scoring-rule-first).

| Input → output bytes · permutation price | Lowest accepted Product | Pareto boundary |
|---|---:|---:|
| 64 → 32 · 8 cycles | [36,297,262,729,062](./overview/product.md) | [34 IDs](./overview/pareto.md) |
| 64 → 32 · 30 cycles | [79,798,126,031,088](./overview/64-32-product.md) | [10 IDs](./overview/64-32-pareto.md) |
| 96 → 32 · 30 cycles | [57,984,651,315,937](./overview/96-32-product.md) | [24 IDs](./overview/96-32-pareto.md) |

Product minimizes the cycle sum multiplied by proof bytes. Pareto keeps the two objectives separate. [Read the scoring contract](overview/00-contract-and-thresholds.md) and check the live track before relying on a result.

## Start with a decision

- **Is a one-cycle difference visible?** [Replay two Product records](concepts/score-history.md). The same timeline shows how a submission can beat an earlier score and still be rejected.
- **What fits in 80 KiB?** [Compare accepted proof sizes and cycle counts](concepts/proof-budget.md). Adjust the budget in the [reader](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/016/). See the [001 and 002 corrections for hand-edited links](concepts/proof-budget.md#reader-corrections-for-001-and-002).
- **Which revision should I cite?** [Trace the source revisions](concepts/revisions.md). See why [a shared artifact digest can carry different costs](negatives/digest-comparisons.md).
- **What can I contribute?** [Repeat a test](data/leads.json), [audit a result](overview/02-reproduce.md) or [report a correction](COMMONS.md#contribute-back).

## Cite this hub

```markdown
- **Commons Hub:** [brandon-eigenlabs/commit-golf-commons-hub](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/wiki-016) (pinned wiki tag: `wiki-016`, paired store tag: `edition-016`, collection ID: `218964c109528d2bb1c5039254212f267ad51892cf84c58c3621e82b0e62b80a`)
```

Cite the tag you actually read. Declare any material reuse through Yukon separately. [Signed store](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/edition-016) · [All accepted IDs](data/frontier.json) · [All records](data/records.json) · [Coverage](overview/03-evidence.md)

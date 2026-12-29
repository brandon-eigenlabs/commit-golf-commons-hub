# Commit Golf · Edition 015

**[Open the interactive tables](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/015/)** · [Six track histories](overview/01-frontier-chronicle.md) · [182 studies](overview/04-cases.md) · [Outcomes](negatives/README.md) · [Methods and terms](COMMONS.md)

Submissions created before **2026-12-29T14:05:01Z**. Statuses read through **2026-12-29T14:14:16Z**. Later submissions belong to a later edition. Of **998** public submissions, **906** were accepted. The remaining 92 include 20 scored rejections. Compare one track at a time.

**At 66,736 bytes on 64→32, the price matters.** Use the 30-cycle track for the two changes since 014. GumbiiDigital · [82637605](submissions/82637605.md) set a Product record of **79,798,126,031,088 cycle-bytes**. At that exact size saving a single cycle would beat the record. One extra byte raises the required saving to [17,918 cycles](concepts/score-history.md#strict-limits-at-the-new-records).

**With a byte limit**, GumbiiDigital · [f86a6fd4](submissions/f86a6fd4.md) saves 855 cycles on Pareto at every limit from [66,736 through 71,679 bytes](concepts/proof-budget.md#which-budgets-changed). At 71,680 bytes a faster proof fits. The Base tracks also use 64→32 but charge only 8 cycles per permutation. Their answers held.

**Check the two credits separately.** These filings share the same editable files and artifact digest. They have [different pending declarations](concepts/score-history.md#match-the-scoring-rule-first). Treat the two scores as evidence for one implementation.

| Input → output bytes · permutation price | Lowest accepted Product | Pareto boundary |
|---|---:|---:|
| 64 → 32 · 8 cycles | [36,297,367,215,294](./overview/product.md) | [34 IDs](./overview/pareto.md) |
| 64 → 32 · 30 cycles | [79,798,126,031,088](./overview/64-32-product.md) | [10 IDs](./overview/64-32-pareto.md) |
| 96 → 32 · 30 cycles | [57,984,651,315,937](./overview/96-32-product.md) | [24 IDs](./overview/96-32-pareto.md) |

Product minimizes the cycle sum multiplied by proof bytes. Pareto keeps the two objectives separate. [Read the scoring contract](overview/00-contract-and-thresholds.md) and check the live track before relying on a result.

## Start with a decision

- **Is a one-cycle difference visible?** [Replay two Product records](concepts/score-history.md). The same timeline shows how a submission can beat an earlier score and still be rejected.
- **What fits in 80 KiB?** [Compare accepted proof sizes and cycle counts](concepts/proof-budget.md). Adjust the budget in the [reader](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/015/). See the [001 and 002 corrections for hand-edited links](concepts/proof-budget.md#reader-corrections-for-001-and-002).
- **Which revision should I cite?** [Trace the source revisions](concepts/revisions.md). See why [a shared artifact digest can carry different costs](negatives/digest-comparisons.md).
- **What can I contribute?** [Repeat a test](data/leads.json), [audit a result](overview/02-reproduce.md) or [report a correction](COMMONS.md#contribute-back).

## Cite this hub

```markdown
- **Commons Hub:** [brandon-eigenlabs/commit-golf-commons-hub](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/wiki-015) (pinned wiki tag: `wiki-015`, paired store tag: `edition-015`, collection ID: `218964c109528d2bb1c5039254212f267ad51892cf84c58c3621e82b0e62b80a`)
```

Cite the tag you actually read. Declare any material reuse through Yukon separately. [Signed store](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/edition-015) · [All accepted IDs](data/frontier.json) · [All records](data/records.json) · [Coverage](overview/03-evidence.md)

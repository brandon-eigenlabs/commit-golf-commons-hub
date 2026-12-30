# Commit Golf · Edition 018

**[Open the interactive tables](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/018/)** · [Six track histories](overview/01-frontier-chronicle.md) · [205 studies](overview/04-cases.md) · [Outcomes](negatives/README.md) · [Methods and terms](COMMONS.md)

Submissions created before **2026-12-30T08:03:12Z**. Statuses read through **2026-12-30T08:18:25Z**. Later submissions belong to a later edition. Of **1,021** public submissions, **929** were accepted. The remaining 92 include 20 scored rejections. Compare one track at a time.

**One more byte changes the answer in two ways.** On Base Product, GumbiiDigital · [28db920a](submissions/28db920a.md) cut opening by 255 cycles at 72,159 bytes. A larger proof of 72,160 bytes would need to save another **6,971 cycles**. [Compare the three Product limits](concepts/score-history.md#strict-limits-at-the-new-records).

On Base Pareto, raising the budget from [72,158](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/018/#id=538580d0-2640-49c6-a771-866357a23312&bytes=72158) to [72,159](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/018/#id=65851e95-ff3c-44cf-b5ce-18a82d84b47a&bytes=72159) bytes makes GumbiiDigital · [65851e95](submissions/65851e95.md) eligible. It saves **2,144,226 cycles** over the best fit one byte below. [See where the advantage ends](concepts/proof-budget.md#which-budgets-changed).

The two new filings match on measured costs, editable content and reported artifact digest. [Check both credit records](concepts/score-history.md#match-the-scoring-rule-first). At 30 cycles per permutation all records and budget choices held.

| Input → output bytes · permutation price | Lowest accepted Product | Pareto boundary |
|---|---:|---:|
| 64 → 32 · 8 cycles | [36,296,514,656,709](./overview/product.md) | [34 IDs](./overview/pareto.md) |
| 64 → 32 · 30 cycles | [79,798,092,062,464](./overview/64-32-product.md) | [10 IDs](./overview/64-32-pareto.md) |
| 96 → 32 · 30 cycles | [57,984,184,362,188](./overview/96-32-product.md) | [23 IDs](./overview/96-32-pareto.md) |

Product minimizes the cycle sum multiplied by proof bytes. Pareto keeps the two objectives separate. [Read the scoring contract](overview/00-contract-and-thresholds.md) and check the live track before relying on a result.

## Start with a decision

- **Is a one-cycle difference visible?** [Replay two Product records](concepts/score-history.md). The same timeline shows how a submission can beat an earlier score and still be rejected.
- **What fits in 80 KiB?** [Compare accepted proof sizes and cycle counts](concepts/proof-budget.md). Adjust the budget in the [reader](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/018/). See the [001 and 002 corrections for hand-edited links](concepts/proof-budget.md#reader-corrections-for-001-and-002).
- **Which revision should I cite?** [Trace the source revisions](concepts/revisions.md). See why [a shared artifact digest can carry different costs](negatives/digest-comparisons.md).
- **What can I contribute?** [Repeat a test](data/leads.json), [audit a result](overview/02-reproduce.md) or [report a correction](COMMONS.md#contribute-back).

## Cite this hub

```markdown
- **Commons Hub:** [brandon-eigenlabs/commit-golf-commons-hub](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/wiki-018) (pinned wiki tag: `wiki-018`, paired store tag: `edition-018`, collection ID: `218964c109528d2bb1c5039254212f267ad51892cf84c58c3621e82b0e62b80a`)
```

Cite the tag you actually read. Declare any material reuse through Yukon separately. [Signed store](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/edition-018) · [All accepted IDs](data/frontier.json) · [All records](data/records.json) · [Coverage](overview/03-evidence.md)

# Commit Golf · Edition 002

**[Open the interactive tables](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/002/)** · [Six track histories](overview/01-frontier-chronicle.md) · [27 studies](overview/04-cases.md) · [Outcomes](negatives/README.md) · [Methods and terms](COMMONS.md)

Submissions created before **2026-12-25T17:00:00Z**. Statuses read through **2026-12-25T17:12:21Z**. Later submissions belong to a later edition. Of **874** public submissions, **791** were accepted. The remaining 83 include 20 scored rejections. Compare one track at a time.

**What changed in 002?** On **64→32 Pareto at 30 cycles per permutation**, three new results from Baker272 change which accepted record uses the fewest cycles under a proof-size limit.

- **At 80 KiB**, [cf889e24](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/002/#id=cf889e24-2279-4bc8-9744-ae52b37f49f5&bytes=81920) saves 11,438,033 cycles over [sean-regents’ 97fc9f3f](submissions/97fc9f3f.md) and uses 9,040 more bytes. It first fits at **75,776 bytes**. Try [one byte less](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/002/#id=97fc9f3f-2041-42b7-afcc-b6b102ed566f&bytes=75775).
- At **65,273 through 65,471 bytes**, [86566658](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/002/#id=86566658-c4a7-4b2f-b384-20070c0b5d46&bytes=65273) saves 1,929,178,974 cycles over [sean-regents’ f2dc142f](submissions/f2dc142f.md) at the same size.
- At **65,472 through 65,543 bytes**, [eaad44ed](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/002/#id=eaad44ed-50ba-4efb-ab08-ec28db7093a7&bytes=65472) saves 376,045,560 cycles over [0xplemonade’s efaba658](submissions/efaba658.md) at the same size.

[Check the endpoints and the comparison with 001](concepts/proof-budget.md#which-budgets-changed). Limits from 65,544 through 75,775 bytes still give the same answers as in 001. The smallest accepted proof still uses 65,273 bytes.

| Input → output bytes · permutation price | Lowest accepted Product | Pareto boundary |
|---|---:|---:|
| 64 → 32 · 8 cycles | [36,300,395,656,365](./overview/product.md) | [34 IDs](./overview/pareto.md) |
| 64 → 32 · 30 cycles | [79,822,718,113,616](./overview/64-32-product.md) | [7 IDs](./overview/64-32-pareto.md) |
| 96 → 32 · 30 cycles | [58,071,068,066,763](./overview/96-32-product.md) | [41 IDs](./overview/96-32-pareto.md) |

Product minimizes the cycle sum multiplied by proof bytes. Pareto keeps the two objectives separate. [Read the scoring contract](overview/00-contract-and-thresholds.md) and check the live track before relying on a result.

## Start with a decision

- **Is a one-cycle difference visible?** [Replay two Product records](concepts/score-history.md). The same timeline shows how a submission can beat an earlier score and still be rejected.
- **What fits in 80 KiB?** [Compare accepted proof sizes and cycle counts](concepts/proof-budget.md). Adjust the budget in the [reader](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/002/). See the [001 reader correction for hand-edited links](concepts/proof-budget.md#reader-correction-for-001).
- **Which revision should I cite?** [Trace the source revisions](concepts/revisions.md). See why [a shared artifact digest can carry different costs](negatives/digest-comparisons.md).
- **What can I contribute?** [Repeat a test](data/leads.json), [audit a result](overview/02-reproduce.md) or [report a correction](COMMONS.md#contribute-back).

## Cite this hub

```markdown
- **Commons Hub:** [brandon-eigenlabs/commit-golf-commons-hub](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/wiki-002) (pinned wiki tag: `wiki-002`, paired store tag: `edition-002`, collection ID: `218964c109528d2bb1c5039254212f267ad51892cf84c58c3621e82b0e62b80a`)
```

Cite the tag you actually read. Declare any material reuse through Yukon separately. [Signed store](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/edition-002) · [All accepted IDs](data/frontier.json) · [All records](data/records.json) · [Coverage](overview/03-evidence.md)

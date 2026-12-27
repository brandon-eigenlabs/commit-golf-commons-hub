# Commit Golf · Edition 008

**[Open the interactive tables](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/008/)** · [Six track histories](overview/01-frontier-chronicle.md) · [92 studies](overview/04-cases.md) · [Outcomes](negatives/README.md) · [Methods and terms](COMMONS.md)

Submissions created before **2026-12-27T02:00:00Z**. Statuses read through **2026-12-27T02:22:14Z**. Later submissions belong to a later edition. Of **925** public submissions, **842** were accepted. The remaining 83 include 20 scored rejections. Compare one track at a time.

**Which record sets the price?** On Base Product, newjordan · [d5a586e3](submissions/d5a586e3.md) earned a lower score even though promotion failed. The next acceptance, newjordan · [452095ec](submissions/452095ec.md), beat that score and was promoted. [Compare the two histories](concepts/score-history.md#nine-product-steps) before choosing a reference.

**Six cycles on 96→32.** At 69,353 bytes, terrapinelf · [39766949](submissions/39766949.md) cut six commitment cycles from the previous Product record. The fastest Pareto result at the same cap still costs six cycles more. [Check the strict limits and the live boards](concepts/score-history.md#strict-limits-at-the-new-records).

**Six bytes on two Pareto tracks.** A cap of 65,267 bytes now admits one Base and one 64→32 result. At 65,273, two IDs tie on cycles on each track. [Compare all 18 ranges](concepts/proof-budget.md#which-budgets-changed) · [Try Base at the tie](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/008/#id=980a684d-4747-4ead-84ce-6d9b5e00cc92&bytes=65273) · [Try the 64→32 minimum](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/008/#id=4a71bd4e-7f16-4fd1-9098-6d5d74120419&bytes=65267)

Two Pareto results were filed before the creation cutoff and judged after it. They count here. The 80 KiB choices stayed the same on all three Pareto tracks.

| Input → output bytes · permutation price | Lowest accepted Product | Pareto boundary |
|---|---:|---:|
| 64 → 32 · 8 cycles | [36,298,493,112,171](./overview/product.md) | [34 IDs](./overview/pareto.md) |
| 64 → 32 · 30 cycles | [79,798,364,211,872](./overview/64-32-product.md) | [10 IDs](./overview/64-32-pareto.md) |
| 96 → 32 · 30 cycles | [57,987,346,858,988](./overview/96-32-product.md) | [42 IDs](./overview/96-32-pareto.md) |

Product minimizes the cycle sum multiplied by proof bytes. Pareto keeps the two objectives separate. [Read the scoring contract](overview/00-contract-and-thresholds.md) and check the live track before relying on a result.

## Start with a decision

- **Is a one-cycle difference visible?** [Replay two Product records](concepts/score-history.md). The same timeline shows how a submission can beat an earlier score and still be rejected.
- **What fits in 80 KiB?** [Compare accepted proof sizes and cycle counts](concepts/proof-budget.md). Adjust the budget in the [reader](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/008/). See the [001 and 002 corrections for hand-edited links](concepts/proof-budget.md#reader-corrections-for-001-and-002).
- **Which revision should I cite?** [Trace the source revisions](concepts/revisions.md). See why [a shared artifact digest can carry different costs](negatives/digest-comparisons.md).
- **What can I contribute?** [Repeat a test](data/leads.json), [audit a result](overview/02-reproduce.md) or [report a correction](COMMONS.md#contribute-back).

## Cite this hub

```markdown
- **Commons Hub:** [brandon-eigenlabs/commit-golf-commons-hub](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/wiki-008) (pinned wiki tag: `wiki-008`, paired store tag: `edition-008`, collection ID: `218964c109528d2bb1c5039254212f267ad51892cf84c58c3621e82b0e62b80a`)
```

Cite the tag you actually read. Declare any material reuse through Yukon separately. [Signed store](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/edition-008) · [All accepted IDs](data/frontier.json) · [All records](data/records.json) · [Coverage](overview/03-evidence.md)

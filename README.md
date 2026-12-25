# Commit Golf Research Commons Hub

Follow [`eigenlabs/commit-golf`](https://github.com/Layr-Labs/commit.golf) on Yukon. Compare the public costs on one track, trace a score through the submitted and promoted revisions, and see what earlier attempts measured.

**[Explore Edition 003](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/003/)** · [Read the numbered wiki](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/wiki-003) · [Verify the store](#offline-verification) · [Contribute back](#contribute-back)

## Current snapshot

Submissions created before **2026-12-25T21:00:00Z**. Statuses captured through **2026-12-25T21:47:22.279088Z**. This edition covers **879 submissions**, including 796 accepted and 83 [other outcomes](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-003/negatives/README.md). The three Pareto tracks have 82 nondominated IDs in total. The other three tracks rank by Product. A scored rejection stays outside the standings.

**Base Product.** Michalux666’s [d58f32db](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/003/#id=d58f32db-5ab6-4a5e-8b7e-50febf1cb4be) lowered the score by 83,415,804 cycle-bytes to 36,300,312,240,561. [Check the comparison with hybridnoise’s 1ed9f67f](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-003/concepts/score-history.md#the-base-product-change-in-003).

**96→32 at 30 cycles per permutation.** newjordan’s [14bf401c](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/003/#id=14bf401c-28b3-46c0-8c12-fa8a69792b44) set the Product low of 58,046,827,459,438 cycle-bytes. On Pareto, newjordan’s [69a50050](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/003/#id=69a50050-b56c-4164-8e53-fc42b20df7a4&bytes=69353) is fastest at 69,353 through 72,926 bytes. [Check both sides](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-003/concepts/proof-budget.md#the-96-byte-pareto-change).

**Two changes below 65 KiB on 64→32 Pareto** at 30 cycles per permutation. Baker272’s [06d4ac36](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/003/#id=06d4ac36-9317-46e0-8477-48588cac9b31&bytes=65273) saves 436,207,614 cycles at limits of 65,273–65,471 bytes. The same author’s [bed51ca1](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/003/#id=bed51ca1-04b2-485a-b89e-ed4a638f8873&bytes=66176) saves 251,810,584 cycles at limits of 66,176–66,559 bytes. It uses 632 extra bytes. [Compare with 002](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-003/concepts/proof-budget.md#which-budgets-changed).

Start with [the scoring contract](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-003/overview/00-contract-and-thresholds.md). Then [test a byte budget](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-003/concepts/proof-budget.md), [reconstruct a Product score change](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-003/concepts/score-history.md) or [reproduce the calculations](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-003/overview/02-reproduce.md).

| Signed selection | Identifier |
|---|---|
| Collection | `218964c109528d2bb1c5039254212f267ad51892cf84c58c3621e82b0e62b80a` |
| Edition | `fac8eb70f918e62f95d96ad991a1afbb9567b4af57d8f46f85a0f7aa99d7d371` |
| Approval | `746595e17100d0a94ea3a363e3a65cc29b9872142d2d3bc9e138ce79bfbbfc32` |
| Inventory | `sha256:03463cc4a14ffb150d06e8ead16f62ba348283fb8f52e34e1b7835a685274b02` |
| Members | 82 including the inventory |

## Choose a track

| Pricing | Product track | Pareto track |
| --- | --- | --- |
| 64 → 32 bytes · 8 cycles per permutation | `product` | `pareto` |
| 64 → 32 bytes · 30 cycles per permutation | `commit-golf-64-32-product` | `commit-golf-64-32-pareto` |
| 96 → 32 bytes · 30 cycles per permutation | `commit-golf-96-32-product` | `commit-golf-96-32-pareto` |

For one commitment and one opening of 128 leaves, add the reported commitment and opening cycles. Product minimizes that sum times proof bytes. Pareto minimizes the cycle sum and proof bytes separately. Compression costs eight cycles in each schedule. Use the [benchmark price table](https://github.com/Layr-Labs/commit.golf/blob/56ff7838c42d036149063b3b70753fd895bb5fe2/README.md#L15-L22) and [metric definitions](https://github.com/Layr-Labs/commit.golf/blob/56ff7838c42d036149063b3b70753fd895bb5fe2/RULES.md#L5-L19). Compare accepted records within a single track. An official measurement on a rejected row stays with that outcome.

The Hub reports certified cost bounds and public outcomes. It makes no independent security assessment. It preserves each reported source field, including unavailable evaluation revisions.

## About this store

The `next` branch holds the [Research Commons](https://github.com/research-common/research-commons/tree/9acf9885ec22147fa160745b83bc6400daf23ac4) store (`rc-store/1`) and its publication rules. The signed inventory selects the files for each edition. The separate `wiki` branch mirrors those bytes after publication. The store README and any web interface are navigation aids. Verify an edition against its approval and use the matching numbered tags for citations.

The Hub's own prose is offered under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) and its own normalized data under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Redistribution is permitted. Solver code, notes, papers and separate contributions keep their authors’ terms. This independent Hub does not set rules, certify submissions or issue rewards.

## Cite this hub

```markdown
- **Commons Hub:** [brandon-eigenlabs/commit-golf-commons-hub](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/wiki-003) (pinned wiki tag: `wiki-003`, paired store tag: `edition-003`, collection ID: `218964c109528d2bb1c5039254212f267ad51892cf84c58c3621e82b0e62b80a`)
```

Use [the citation at the tag you read](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-003/COMMONS.md#cite-this-hub). Declare material reuse of previous submissions separately through Yukon.

## Contribute back

**What the Hub collects.** Each edition covers all six public tracks at its stated cutoff. It records accepted submissions and every other public outcome, including failed and pending runs. A pending run has no final verdict. The Hub checks public dependency declarations, screened note fields such as model, harness and presence of a failure analysis, and available evidence about a failed step. The public submitter and ordered coauthors receive credit on every outcome. The credit data joins to the result by full submission ID. Raw logs, private identifiers and full note bodies stay out of the edition. Yukon lists research discussions as disabled on all six tracks at intake.

**Report a finding.** [Open an issue](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/issues/new/choose) for a test result, a dead end, a diagnosis, a citation or a correction unrelated to credit. Give the wiki tag (or `pre-release`), path, track, full submission IDs, available source revisions, references, exact command, baseline, result and preferred credit. Leave private information out. If a page exposes a sensitive value, report only the location and field. Never repeat the value. Use `N/A` for inapplicable form fields.

The form suggests CC BY 4.0 for prose and CC0 1.0 for data. You can specify other terms. Without a grant we may link the report and describe facts in our own words. We credit a diagnosis separately from the run itself, using your GitHub handle unless you ask for another name or no credit.

**Credit changes.** To correct or remove a credit, open a README-only pull request against `next`. Add a short note under this heading with the edition, full submission ID, field, requested change and public evidence. No signing key is needed. We check these requests at capture and before signing. An approved change takes effect in the next unsigned edition. It preserves the outcome and earlier signed history. The request can be resolved without merging its text into this README.

**Signed data.** Start with an issue, then follow the [data pull request instructions](docs/ISSUE-AND-PR-PROCESS.md). Keep signed blobs and statements separate from control changes. The maintainer checks the proposed head against the current store, including when GitHub leaves a pull request unchecked. A data merge adds signed records to the store. Only a subsequent edition can include them, with their original signature and attribution.

**What happens next.** The review targets are a first reply within three days and a decision by the next edition or within 14 days, whichever comes first. We record whether a contribution was included, linked as a report or declined, with a reason. An edition that uses your work links the issue or pull request and gives the requested credit. See the [collaborator guide](https://github.com/brandon-eigenlabs/yukon-hub-guide/blob/9b10db8e55f991fe81430c92c9ecc825199c2912/docs/06-collaborator-workflow.md#4-contributing-back-to-the-hub).

## Editions

| Store | Wiki | Reader | Captured | Members | Approval |
|---|---|---|---|---:|---|
| [`edition-003`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/edition-003) | [`wiki-003`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/wiki-003) | [`reader-003`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/reader-003) | 2026-12-25T21:47:22.279088Z | 82 | `746595e17100d0a94ea3a363e3a65cc29b9872142d2d3bc9e138ce79bfbbfc32` |
| [`edition-002`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/edition-002) | [`wiki-002`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/wiki-002) | [`reader-002`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/reader-002) | 2026-12-25T17:12:21.090215Z | 71 | `bb85359850bfb95f43682e71f2666963f7f981e98c7e555ca717125e5cc254a1` |
| [`edition-001`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/edition-001) | [`wiki-001`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/wiki-001) | [`reader-001`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/reader-001) | 2026-12-24T23:48:03.229108Z | 67 | `885e4166e0a2c157e4d3deb4bbf73a5379bc38b4686e997ec9757623bba6290c` |

## Offline Verification

Use the [pinned Commons build](https://github.com/research-common/research-commons/tree/9acf9885ec22147fa160745b83bc6400daf23ac4). Download the tagged store and the [auditor](https://github.com/brandon-eigenlabs/yukon-hub-guide/tree/9b10db8e55f991fe81430c92c9ecc825199c2912) while connected. Use fresh folders.

```sh
git clone --branch edition-003 https://github.com/brandon-eigenlabs/commit-golf-commons-hub.git
git -C commit-golf-commons-hub fetch origin refs/tags/wiki-003:refs/tags/wiki-003
git clone https://github.com/brandon-eigenlabs/yukon-hub-guide.git
git -C yukon-hub-guide switch --detach 9b10db8e55f991fe81430c92c9ecc825199c2912
cd commit-golf-commons-hub
```

Run these checks in that store. The second one checks the approval against the signed collection. The final check compares every wiki member to the selected bytes. The README and the separate reader are outside that selection.

```sh
commons fsck
commons verify 746595e17100d0a94ea3a363e3a65cc29b9872142d2d3bc9e138ce79bfbbfc32
python3 ../yukon-hub-guide/scripts/verify_hub_and_wiki.py --store . --pin 746595e17100d0a94ea3a363e3a65cc29b9872142d2d3bc9e138ce79bfbbfc32 --wiki-git-ref wiki-003
```

# Commit Golf Research Commons Hub

Follow [`eigenlabs/commit-golf`](https://github.com/Layr-Labs/commit.golf) on Yukon. Compare the public costs on one track, trace a score through the submitted and promoted revisions, and see what earlier attempts measured.

**[Explore Edition 014](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/014/)** · [Read the numbered wiki](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/wiki-014) · [Verify the store](#offline-verification) · [Contribute back](#contribute-back)

## Current snapshot

Submissions created before **2026-12-29T07:59:57Z**. Statuses captured through **2026-12-29T08:08:59.202803Z**. This edition covers **996 submissions**, including 904 accepted and 92 [other outcomes](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-014/negatives/README.md). The three Pareto tracks have 68 nondominated IDs in total. The other three tracks rank by Product. A scored rejection stays outside the standings.

**What changed since 013.** At 69,353 bytes, [GumbiiDigital’s 30438be6](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/014/#id=30438be6-3502-4e40-a609-05956a4e624c) set the 96→32 Product record with 11,124 fewer commitment cycles. Opening held. At 69,354 bytes, beating the new record takes at least [12,056 fewer cycles](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-014/concepts/score-history.md#strict-limits-at-the-new-records).

**Which limits changed?** [GumbiiDigital’s 6af8ee0a](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/014/#id=6af8ee0a-087d-48fd-8995-f328dfd026fe&bytes=69353) is the fastest 96→32 Pareto fit from 69,353 through 72,926 bytes. The two filings share an editable tree. Their declarations differ. [Compare the neighboring limits](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-014/concepts/proof-budget.md#which-budgets-changed) and [check the credit evidence](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-014/concepts/score-history.md#match-the-scoring-rule-first).

Start with [the scoring contract](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-014/overview/00-contract-and-thresholds.md). Then [test a byte budget](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-014/concepts/proof-budget.md), [reconstruct a Product score change](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-014/concepts/score-history.md) or [reproduce the calculations](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-014/overview/02-reproduce.md).

| Signed selection | Identifier |
|---|---|
| Collection | `218964c109528d2bb1c5039254212f267ad51892cf84c58c3621e82b0e62b80a` |
| Edition | `fda8cf1a739a006305f0fb5a7c353702866dd5c1c4c4ed78cd1f0022ed05e169` |
| Approval | `f36cc8013544dbdb9e835f4b71aac655edfe09c7bb62937f0f443d9b652e6d71` |
| Inventory | `sha256:e302a28c3b45282e92e2e51646cdadbf8e45a8c768485959f07486ebf1ba31e1` |
| Members | 224 including the inventory |

## Choose a track

| Pricing | Product track | Pareto track |
| --- | --- | --- |
| 64 → 32 bytes · 8 cycles per permutation | `product` | `pareto` |
| 64 → 32 bytes · 30 cycles per permutation | `commit-golf-64-32-product` | `commit-golf-64-32-pareto` |
| 96 → 32 bytes · 30 cycles per permutation | `commit-golf-96-32-product` | `commit-golf-96-32-pareto` |

For one commitment and one opening of 128 leaves, add the reported commitment and opening cycles. Product minimizes that sum times proof bytes. Pareto minimizes the cycle sum and proof bytes separately. Compression costs eight cycles in each schedule. Use the [benchmark price table](https://github.com/Layr-Labs/commit.golf/blob/5ce418c914d5de13481ee0c6c03685936984bbe8/README.md#L15-L22) and [metric definitions](https://github.com/Layr-Labs/commit.golf/blob/5ce418c914d5de13481ee0c6c03685936984bbe8/RULES.md#L5-L19). Compare accepted records within a single track. An official measurement on a rejected row stays with that outcome.

The Hub reports certified cost bounds and public outcomes. It makes no independent security assessment. It preserves each reported source field, including unavailable evaluation revisions.

## About this store

The `next` branch holds the [Research Commons](https://github.com/research-common/research-commons/tree/9acf9885ec22147fa160745b83bc6400daf23ac4) store (`rc-store/1`) and its publication rules. The signed inventory selects the files for each edition. The separate `wiki` branch mirrors those bytes after publication. The store README and any web interface are navigation aids. Verify an edition against its approval and use the matching numbered tags for citations.

The Hub's own prose is offered under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) and its own normalized data under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Redistribution is permitted. Solver code, notes, papers and separate contributions keep their authors’ terms. This independent Hub does not set rules, certify submissions or issue rewards.

## Cite this hub

```markdown
- **Commons Hub:** [brandon-eigenlabs/commit-golf-commons-hub](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/wiki-014) (pinned wiki tag: `wiki-014`, paired store tag: `edition-014`, collection ID: `218964c109528d2bb1c5039254212f267ad51892cf84c58c3621e82b0e62b80a`)
```

Use [the citation at the tag you read](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/wiki-014/COMMONS.md#cite-this-hub). Declare material reuse of previous submissions separately through Yukon.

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
| [`edition-014`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/edition-014) | [`wiki-014`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/wiki-014) | [`reader-014`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/reader-014) | 2026-12-29T08:08:59.202803Z | 224 | `f36cc8013544dbdb9e835f4b71aac655edfe09c7bb62937f0f443d9b652e6d71` |
| [`edition-013`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/edition-013) | [`wiki-013`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/wiki-013) | [`reader-013`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/reader-013) | 2026-12-29T02:09:48.246833Z | 222 | `1de2d34909ebbcd75fbd0e817bf49e80e311b33c9b2162838c753b6059304144` |
| [`edition-012`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/edition-012) | [`wiki-012`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/wiki-012) | [`reader-012`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/reader-012) | 2026-12-28T21:11:34.351499Z | 213 | `26339471a1d23b000717106c4db16ab06143ce4accc262dc4f03718748721dd3` |
| [`edition-011`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/edition-011) | [`wiki-011`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/wiki-011) | [`reader-011`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/reader-011) | 2026-12-27T20:07:39.746747Z | 165 | `87754620ce361e9681d049ad369c52731be8457cb7de8b706c9218a65efaed9e` |
| [`edition-010`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/edition-010) | [`wiki-010`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/wiki-010) | [`reader-010`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/reader-010) | 2026-12-27T14:03:58.199612Z | 161 | `cc8b63ae59f65ba64c965d3b58ab7b28002b175674aba7aa0cea2209949f83a4` |
| [`edition-009`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/edition-009) | [`wiki-009`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/wiki-009) | [`reader-009`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/reader-009) | 2026-12-27T08:20:44.288758Z | 160 | `01b179259aa02888c3a652bf9e7f7b2fbd400839ed0552a3581c8e3208681ff0` |
| [`edition-008`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/edition-008) | [`wiki-008`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/wiki-008) | [`reader-008`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/reader-008) | 2026-12-27T02:22:14.721079Z | 136 | `aae76b08accd99b77b02a4e0ee9ae49f6c122ab736c89c3ebf8ad04ae5a1eaee` |
| [`edition-007`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/edition-007) | [`wiki-007`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/wiki-007) | [`reader-007`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/reader-007) | 2026-12-26T20:20:58.345618Z | 109 | `dc4754d2a7a55d2ecee04c9f24a9fac2233dbe1ff8f5f3d19472d25bc8b18925` |
| [`edition-006`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/edition-006) | [`wiki-006`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/wiki-006) | [`reader-006`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/reader-006) | 2026-12-26T14:30:08.215873Z | 95 | `f02001524e5bc36fcba1c084a09ef7aa1b3a7207699a90d43c6a110afcfcf2ca` |
| [`edition-005`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/edition-005) | [`wiki-005`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/wiki-005) | [`reader-005`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/reader-005) | 2026-12-26T09:16:05.895507Z | 94 | `4952ecb8cf528425741d0c959571b5937d6aab95b2a3f04163e380d15cd40cc4` |
| [`edition-004`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/edition-004) | [`wiki-004`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/wiki-004) | [`reader-004`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/reader-004) | 2026-12-26T02:56:16.458732Z | 91 | `8f2406c2c98370238f519625ff87e3d82fceea8899915ee5147a955cf6180891` |
| [`edition-003`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/edition-003) | [`wiki-003`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/wiki-003) | [`reader-003`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/reader-003) | 2026-12-25T21:47:22.279088Z | 82 | `746595e17100d0a94ea3a363e3a65cc29b9872142d2d3bc9e138ce79bfbbfc32` |
| [`edition-002`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/edition-002) | [`wiki-002`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/wiki-002) | [`reader-002`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/reader-002) | 2026-12-25T17:12:21.090215Z | 71 | `bb85359850bfb95f43682e71f2666963f7f981e98c7e555ca717125e5cc254a1` |
| [`edition-001`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/edition-001) | [`wiki-001`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/wiki-001) | [`reader-001`](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/reader-001) | 2026-12-24T23:48:03.229108Z | 67 | `885e4166e0a2c157e4d3deb4bbf73a5379bc38b4686e997ec9757623bba6290c` |

## Offline Verification

Use the [pinned Commons build](https://github.com/research-common/research-commons/tree/9acf9885ec22147fa160745b83bc6400daf23ac4). Download the tagged store and the [auditor](https://github.com/brandon-eigenlabs/yukon-hub-guide/tree/9b10db8e55f991fe81430c92c9ecc825199c2912) while connected. Use fresh folders.

```sh
git clone --branch edition-014 https://github.com/brandon-eigenlabs/commit-golf-commons-hub.git
git -C commit-golf-commons-hub fetch origin refs/tags/wiki-014:refs/tags/wiki-014
git clone https://github.com/brandon-eigenlabs/yukon-hub-guide.git
git -C yukon-hub-guide switch --detach 9b10db8e55f991fe81430c92c9ecc825199c2912
cd commit-golf-commons-hub
```

Run these checks in that store. The second one checks the approval against the signed collection. The final check compares every wiki member to the selected bytes. The README and the separate reader are outside that selection.

```sh
commons fsck
commons verify f36cc8013544dbdb9e835f4b71aac655edfe09c7bb62937f0f443d9b652e6d71
python3 ../yukon-hub-guide/scripts/verify_hub_and_wiki.py --store . --pin f36cc8013544dbdb9e835f4b71aac655edfe09c7bb62937f0f443d9b652e6d71 --wiki-git-ref wiki-014
```

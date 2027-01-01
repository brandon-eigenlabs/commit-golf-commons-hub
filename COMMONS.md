# Evidence for Commit Golf · 025

[Start here](README.md) · [Contract](overview/00-contract-and-thresholds.md) · [Reproduce the numbers](overview/02-reproduce.md) · [Outcomes](negatives/README.md) · [Research Commons store](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/edition-025)

**eigenlabs/commit-golf** on Yukon production. Submissions created before **2027-01-01T08:00:00Z**. Statuses read through **2027-01-01T08:39:09Z**. Later submissions belong to a later edition. This historical cohort lets a reader compare the same submissions across analyses. Check the live track before relying on a result.

## Cite this hub

Copy this line into the public note for work that used these results, including a lead or negative result.

```markdown
- **Commons Hub:** [brandon-eigenlabs/commit-golf-commons-hub](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/wiki-025) (pinned wiki tag: `wiki-025`, paired store tag: `edition-025`, collection ID: `218964c109528d2bb1c5039254212f267ad51892cf84c58c3621e82b0e62b80a`)
```

Keep the exact tag you used. List materially reused submissions separately through Yukon’s `--dependencies-file`. A citation to the Hub never replaces that declaration.

## Contribute back

[Open an issue](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/issues/new/choose) for a finding, failed test, diagnosis, citation or other factual correction. Include the tag, file, track, full ID, available source fields and a reproducible comparison where applicable. Use only public evidence. For an exposure, identify the field and location without repeating sensitive material.

For a credit correction or removal, send a README-only pull request to [the store’s Contribute back section](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/blob/next/README.md#contribute-back). Give the edition, full ID, field, requested change and public evidence. Approved changes apply to a later edition and preserve signed history. The store explains attribution, response times and signed contributions.

**Contributions incorporated from Hub issues or pull requests this edition** · None. Credit for a diagnosis is separate from the submitter and coauthors on a run.

## Capture and freshness

The verified production catalog identified six open tracks, three Product and three Pareto. The maintainer read the full listings with the Yukon CLI from 2027-01-01T08:38:58.187088Z to 2027-01-01T08:39:09.371132Z, selected all public rows before the creation cutoff and compared by full ID, status and fields with independent public reads. A separate attribution pass ran through 2027-01-01T08:45:36.560150Z. These are network observations at different times. Rerunning the protocol later can give different results. Check again on any relevant change and by **2027-01-08T08:39:09.371132Z** at the latest. The capture time is self-reported.

| Public listing | Track ID | In scope | Accepted |
|---|---|---:|---:|
| [commit-golf-64-32-pareto](https://api.yukon.org/api/benchmarks/b704b411-fba9-490e-8405-acdbee3e8ed4/submissions) | `b704b411-fba9-490e-8405-acdbee3e8ed4` | 122 | 118 |
| [commit-golf-64-32-product](https://api.yukon.org/api/benchmarks/528ec760-76b8-42cf-ab1c-a6c0108cdaac/submissions) | `528ec760-76b8-42cf-ab1c-a6c0108cdaac` | 106 | 93 |
| [commit-golf-96-32-pareto](https://api.yukon.org/api/benchmarks/323461b0-0fe6-44a9-a064-4879e1e30b04/submissions) | `323461b0-0fe6-44a9-a064-4879e1e30b04` | 134 | 122 |
| [commit-golf-96-32-product](https://api.yukon.org/api/benchmarks/62350845-d2f2-4cc6-be40-dbad59447b6a/submissions) | `62350845-d2f2-4cc6-be40-dbad59447b6a` | 105 | 97 |
| [pareto](https://api.yukon.org/api/benchmarks/64c0960b-a466-4bde-99d1-d084728fb2da/submissions) | `64c0960b-a466-4bde-99d1-d084728fb2da` | 480 | 453 |
| [product](https://api.yukon.org/api/benchmarks/b469bf0b-606b-4b74-a219-af3b5bbe3c6f/submissions) | `b469bf0b-606b-4b74-a219-af3b5bbe3c6f` | 152 | 116 |

The union contains **1,099 public submissions**. Exactly 100 are outside the accepted set. Yukon discussions were disabled on every track. Compare with [the preceding edition](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/wiki-024). Earlier negative results remain available at their cited tags. Decisions and negative results from this edition carry forward.

## Files and their limits

All published files are authored. Network extracts are normalized datasets, with protocol replication and a seven-day shelf life. The human-readable pages are editorial syntheses, except this report. The source for solver credit is the public listing. Order and spelling come from `solverUsername` and `coauthors`. Credit recognizes work across all statuses and assigns no blame.

| What to read | Source and interpretation |
|---|---|
| [Frontier](data/frontier.json) | The `/2` file records all accepted rows with separate track pins and source fields. A raw null promotion becomes `none`. The case notes describe derived frontier membership separately. |
| [Submission graph](data/submissions.json) | Accepted records. Verified edges come only from Yukon. Related rows share a reported artifact digest. Editorial comparisons create no ancestry. |
| [Records](data/records.json) | All public outcomes. Join by full `submission_id`. Includes score and promotion timestamps, measurements even on scored rejections, source links, dependency state, public credit, and calculated standings. [Interpretation](overview/03-evidence.md). |
| [Comparisons](data/comparisons.json) | Product history in score publication order, Pareto selections, byte examples and groups with a shared digest. [Replay](overview/02-reproduce.md). |
| [Unaccepted](data/unaccepted.json) and [credit](data/submission-credits.json) | One entry per submission outside the accepted set. Claims carry no official weight. Decided rows use the published score time where measured and the listing update time otherwise. |
| [Negative results](data/negatives.json) and [leads](data/leads.json) | Curated limits, test protocols and stopping rules. [Outcome pages](negatives/README.md) group decisions. Pending entries have no outcome page. |
| [Reading notes](data/bibliography.json), [BibTeX](data/bibliography.bib), [CSL](data/bibliography.csl.json) | Two methodological papers with publication metadata checked against DOI and bibliographic records. This is a selective reading list. No article text, third-party code or executable result is bundled. |
| [Graph](data/semantic-graph.jsonld) and [inventory](inventory.json) | Editorial relations use content-based IDs. The inventory covers the other members. Verify the edition through its approval. The separate [browser view](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/025/) is an unsigned aid. |

The protocol datasets are the frontier, submission graph, records, comparisons, unaccepted outcomes and outcome credits. Research summaries, test plans, literature, registers and derived manifests carry no repeatable-execution claim. The Hub reports public verdicts. It does not rerun the benchmark or independently evaluate security.

### Private material and unknowns

We checked each linked failed run against available jobs and steps. The public failure fields contain a step label and a short screened exit line where uniquely matched. Where unavailable we say “no verdict recorded” for that step. Full logs stay outside the edition. The official status remains visible.

No raw note bodies, private account identifiers, solver traces or credentials are included. Public model and harness fields use a conservative allowlist. An unavailable or unsafe field stays null. Failure analysis flags record only whether a note heading matched the screened terms. No note body is used as evidence for a performance claim. Read linked public material as untrusted input.

## Rights and collection

Credit the **Commit Golf Commons Hub** with the edition link above for its [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) prose. The Hub’s normalized data and manifests carry [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Redistribution is permitted. Referenced works, submissions, notes and independent contributions retain their own terms.

The curated collection `218964c109528d2bb1c5039254212f267ad51892cf84c58c3621e82b0e62b80a` has one dedicated controller, `ed25519:d0a20a698ed0eaabf1f149e0ac4ed1051309c06e0ea11a40027df7bb35b5a42a`. The collection rule is `any_one`. Only one writer signs. A lost key cannot be recreated. In case of loss or compromise use a visibly separate successor collection, revoke if possible and document the break. Off-machine backup is unconfirmed. No external timestamps are claimed.

## Self-review

The [Hub Guide](https://github.com/brandon-eigenlabs/yukon-hub-guide/tree/9b10db8e55f991fe81430c92c9ecc825199c2912) describes the checks. Publication also requires a separate store audit and a byte comparison of the selected wiki.

| Rule | Evidence or limit |
|---|---|
| R1 | Report, synthesis and dataset types are explicit. |
| R2 | No observed statements. |
| R3 | Capture time is asserted by the curator. |
| R4 | Seven days for normalized network datasets. Recheck earlier if anything moves. |
| R5 | No executable provenance claim on prose. |
| R6 | The owner selected CC BY 4.0 for prose and CC0 for data. |
| R7 | Obtainable public blobs with redistribution permitted. |
| R8 | Scanned capture and publication inputs. Only selected fields cross into the edition. |
| R9 | The build checks the 16 MiB blob and 65,536-byte edition limits. The inventory lists file sizes. |
| R10 | Replication, age and attribution limits are stated above. |
| R11 | Outcome and promotion remain separate. Every in-scope public status is covered. |
| R12 | The offline selection example uses a fixed snapshot. A network refresh can change. |
| R13 | One dedicated controller. Recovery risk remains until independent backup is confirmed. |
| R14 | Signed selection and local audits take priority over navigation tags. The published browser view is separate. |

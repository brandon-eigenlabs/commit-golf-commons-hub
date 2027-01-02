---
id: 00-contract-and-thresholds
title: "What each track charges"
role: overview
status: verified
cites: []
submissions: []
relations:
  - { rel: derives-from, target: https://github.com/Layr-Labs/commit.golf/blob/040c4f94b0536fd9aa232ff9addf391cfa2203b6/RULES.md }
  - { rel: derives-from, target: data/frontier.json }
  - { rel: related, target: concepts/score-history.md }
  - { rel: related, target: concepts/proof-budget.md }
---

# What each track charges

[Commit Golf · 028](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/028/)

[Yukon challenge](https://github.com/Layr-Labs/commit.golf) · [Scoring rules](https://github.com/Layr-Labs/commit.golf/blob/040c4f94b0536fd9aa232ff9addf391cfa2203b6/RULES.md#L5-L19) · [Prices](https://github.com/Layr-Labs/commit.golf/blob/040c4f94b0536fd9aa232ff9addf391cfa2203b6/README.md#L15-L22) · [Reproduce the comparisons](../overview/02-reproduce.md)

The public benchmark measures **one commitment and one opening of 128 leaves**. Add commitment cycles and opening cycles to obtain the prover cycle count. Use the reported proof length in bytes. The contract charges the whole commitment each time. These are certified worst-case honest-run bounds. They are unsuitable for estimating average wall time. The score excludes verification cycles, commitment bytes, the opened values, indices and private storage.

## Two questions

**Product** asks for a single minimum, measured in cycle-bytes. Multiply the cycle sum by proof bytes. An accepted record can remain marked `promoted` long after a better one appears. Compare exact published scores and timestamps. The listing gives a null `minScoreImprovementBips`, so this Hub infers no fixed percentage hurdle. The [score history](../concepts/score-history.md) compares public observations.

**Pareto** asks for low cycles and low bytes independently. The official pair is `judgment.scores` in the order `[proverCycles, proofBytes]`. The scalar `officialScore` repeats cycles. The catalog’s `currentBestScore` equals its baseline in each Pareto track in this capture. Read all accepted pairs. One dominates another if it is no worse in both coordinates and strictly better in at least one. Preserve every equal ID. [Apply a byte limit](../concepts/proof-budget.md).

## Three price schedules

Compression costs eight cycles and outputs 32 bytes throughout. Base means 64 input bytes with eight cycles per permutation. The two longer names use 30 cycles per permutation. Each row belongs to just one benchmark and pricing rule.

| Track | Benchmark and source | Input bytes | Permutation cycles | Editable directory |
|---|---|---:|---:|---|
| [`product`](../overview/product.md) | [Listing](https://api.yukon.org/api/benchmarks/b469bf0b-606b-4b74-a219-af3b5bbe3c6f/submissions) · [`040c4f94b0`](https://github.com/Layr-Labs/commit.golf/blob/040c4f94b0536fd9aa232ff9addf391cfa2203b6/benchmark.json) | 64 | 8 | `submission` |
| [`pareto`](../overview/pareto.md) | [Listing](https://api.yukon.org/api/benchmarks/64c0960b-a466-4bde-99d1-d084728fb2da/submissions) · [`0585bfb7ab`](https://github.com/Layr-Labs/commit.golf/blob/0585bfb7ab74cad0be5d213dcdb20b433dffebb2/benchmark.json) | 64 | 8 | `submission-pareto` |
| [`commit-golf-64-32-product`](../overview/64-32-product.md) | [Listing](https://api.yukon.org/api/benchmarks/528ec760-76b8-42cf-ab1c-a6c0108cdaac/submissions) · [`040c4f94b0`](https://github.com/Layr-Labs/commit.golf/blob/040c4f94b0536fd9aa232ff9addf391cfa2203b6/benchmark.json) | 64 | 30 | `submission-commit-golf-64-32-product` |
| [`commit-golf-64-32-pareto`](../overview/64-32-pareto.md) | [Listing](https://api.yukon.org/api/benchmarks/b704b411-fba9-490e-8405-acdbee3e8ed4/submissions) · [`ab6bd9fdd6`](https://github.com/Layr-Labs/commit.golf/blob/ab6bd9fdd6c296b942926bfeeaa6e4c1f172a673/benchmark.json) | 64 | 30 | `submission-commit-golf-64-32-pareto` |
| [`commit-golf-96-32-product`](../overview/96-32-product.md) | [Listing](https://api.yukon.org/api/benchmarks/62350845-d2f2-4cc6-be40-dbad59447b6a/submissions) · [`040c4f94b0`](https://github.com/Layr-Labs/commit.golf/blob/040c4f94b0536fd9aa232ff9addf391cfa2203b6/benchmark.json) | 96 | 30 | `submission-commit-golf-96-32-product` |
| [`commit-golf-96-32-pareto`](../overview/96-32-pareto.md) | [Listing](https://api.yukon.org/api/benchmarks/323461b0-0fe6-44a9-a064-4879e1e30b04/submissions) · [`ab6bd9fdd6`](https://github.com/Layr-Labs/commit.golf/blob/ab6bd9fdd6c296b942926bfeeaa6e4c1f172a673/benchmark.json) | 96 | 30 | `submission-commit-golf-96-32-pareto` |

The [base Pareto cost table](https://github.com/Layr-Labs/commit.golf/blob/0585bfb7ab74cad0be5d213dcdb20b433dffebb2/RULES.md#L79-L80) charges eight cycles for each call. The [two named Pareto tracks](https://github.com/Layr-Labs/commit.golf/blob/ab6bd9fdd6c296b942926bfeeaa6e4c1f172a673/README.md#L15-L22) retain eight for compression and use 30 for permutation. The [Product revision](https://github.com/Layr-Labs/commit.golf/blob/040c4f94b0536fd9aa232ff9addf391cfa2203b6/README.md#L15-L22) lists all three prices. Read each track against its own revision.

All six catalog entries were open with no scheduled close and a 33,554,432-byte submission limit at capture. That upload limit is separate from the proof-size objective. The 80 KiB example in this Hub is a reader preference.

## Source and measurement limits

We label the rows with the schedule of the pinned benchmark. Among 1050 measurements, 551 omit `track`, `compressionInputBytes` and `permutationCycles` in the metrics. The Hub leaves their reported price fields null. Older Product rows do not carry an evaluation source. Current prices document the tracks, without reconstructing a missing historical runner configuration.

Check the live contract using `yukon benchmark show <benchmark-id> --json` before relying on any constraint. Compare official fields on the [public record](../data/records.json). This Hub makes no independent security assessment.

---
id: 02-reproduce
title: "Reproduce the tables offline"
role: overview
status: verified
cites: []
submissions: []
relations:
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: concepts/score-history.md }
  - { rel: related, target: concepts/proof-budget.md }
---

# Reproduce the tables offline

[Commit Golf · 026](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/commit-golf-commons-hub/editions/026/)

Start at the root of the verified [wiki-026](https://github.com/brandon-eigenlabs/commit-golf-commons-hub/tree/wiki-026) tree. Save the following example outside the tree and run it from that root with Python 3.11 or newer. It reads [one local data file](../data/records.json) and uses integer arithmetic.

```python
import json
from pathlib import Path
from datetime import datetime
from collections import Counter

data = json.loads(Path("data/records.json").read_text(encoding="utf-8"))
rows = data["records"]
assert len({r["submission_id"] for r in rows}) == len(rows)
print("Outcomes", sorted(Counter(r["status"] for r in rows).items()))
for track, rules in data["track_contracts"].items():
    group = [r for r in rows if r["track"] == track]
    measured = [r for r in group if r["metrics_exact"] is not None]
    scalar = rules["mode"] == "scalar"
    accepted = {}
    for r in measured:
        m = r["metrics_exact"]
        cycles = m["commit_cycles"] + m["opening_cycles"]
        assert cycles == m["prover_cycles"]
        assert m["score"] == cycles * (m["proof_bytes"] if scalar else 1)
        if r["status"] == "accepted":
            accepted[r["submission_id"]] = cycles, m["proof_bytes"]
    if scalar:
        by_time = lambda r: datetime.fromisoformat(r["score_published_at"])
        assert len({by_time(r) for r in measured}) == len(measured)
        best = rules["baseline"]["score"]
        seq = []
        rejected = 0
        for r in sorted(measured, key=by_time):
            score = r["metrics_exact"]["score"]
            assert r["history"]["previous_score"] == best
            created = datetime.fromisoformat(r["created_at"])
            at_creation = min((s for t, s in seq if t < created),
                              default=rules["baseline"]["score"])
            assert r["history"]["when_created_score"] == at_creation
            if r["status"] == "accepted":
                assert score < best
                best = score
                seq.append((by_time(r), score))
            else:
                assert r["status"] == "rejected" and score >= best
                rejected += 1
        print(track, len(seq), best, rejected)
    else:
        def beats(a, b):
            return a != b and a[0] <= b[0] and a[1] <= b[1]
        frontier = {i for i, v in accepted.items()
                    if not any(beats(u, v) for u in accepted.values())}
        assert frontier == {r["submission_id"] for r in group
                            if r.get("on_boundary")}
        fits = {i: c for i, (c, b) in accepted.items() if b <= 81920}
        fastest = min(fits.values(), default=None)
        tied = sorted(i[:8] for i, c in fits.items() if c == fastest)
        print(track, len(accepted), len(frontier), fastest, tied)
```

## Expected output

```text
Outcomes [('accepted', 1011), ('cancelled', 17), ('failed', 56), ('rejected', 27)]
product 120 36067582748208 14
pareto 457 34 492436919 ['c11398f2']
commit-golf-64-32-product 95 79797332606784 5
commit-golf-64-32-pareto 120 10 1184613748 ['f975c880']
commit-golf-96-32-product 97 57984140045621 4
commit-golf-96-32-pareto 122 23 823718126 ['8c865934']
```

Product output shows accepted count, final score and measured rejection count. Pareto output shows accepted count, nondominated IDs, fewest cycles under the 81,920-byte limit and the matching prefixes. Use full IDs from the data for joins. The prefixes are unique within this edition.

This checks arithmetic on published fields. It cannot recertify a submission. The strict-decrease check is a statement about the selected Product history. A future contract or simultaneous timestamps require a new comparison. Keep every unaccepted score out of the next reference.

[Cases](04-cases.md) · [Capture and provenance](../overview/03-evidence.md)

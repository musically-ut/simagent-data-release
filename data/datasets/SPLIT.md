# Train / Test Split

The benchmark is a set of **601 SimPy simulation *modification* tasks** across
**341 unique scenarios**, split **80/20 by scenario** into 482 train / 119 test.

## How the split is produced

Deterministic and fully reproducible — not a random per-record split, not
cross-validation:

1. Each record is keyed by `scenario_hash = sha256(input.scenario)`.
2. All records sharing a scenario hash are grouped (one scenario may appear in
   multiple records).
3. The list of unique scenario groups is shuffled with `random.seed(42)`.
4. The first 20% of groups become **test**; the rest are **train**.

Because grouping is at the scenario level, **no scenario appears in both
splits** (verified at release-build time: 0 overlapping hashes).

## Files

| File | Records | Description |
|---|---|---|
| `train_raw.jsonl` | 482 | Training split (canonical) |
| `test_raw.jsonl`  | 119 | Held-out test split — the evaluation benchmark |
| `all_tasks.jsonl` | 601 | Combined blob; each record tagged with `split` and `scenario_hash` |

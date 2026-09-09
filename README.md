# SimAgent — Experiment Datasets

Raw datasets and evaluation results for the SimAgent paper. This repository is a
**data release**: the benchmark tasks the models were trained and evaluated on,
plus the raw per-task evaluation, LLM-as-judge, and multi-seed rescoring files
that back every table and numeric claim in the paper.

> **Scope:** data only. The reproduction *code* lives in the main SimAgent code
> repository; every path here mirrors the layout that code expects
> (`scripts/reproduce_paper_numbers.py` runs against this tree unchanged and
> regenerates all paper tables — verified at release-build time).

> **Revision note (2026-07):** this release supersedes an earlier draft export.
> All evaluation files here are the *corrected* artifacts: task-pairing
> repaired, judge scores from the blind protocol, real Llama-3-8B rows, and
> stochastic-aware (multi-seed) rescoring included. Superseded artifacts are
> not part of this release.

## License

Except where otherwise noted, the datasets, evaluation results, and documentation
in this release are licensed under the **Creative Commons Attribution 4.0
International (CC BY 4.0)** license. You may share and adapt these materials,
including for commercial purposes, provided you give appropriate credit, link to
the license, and indicate any changes.

See [LICENSE](LICENSE) for the full terms or the
[CC BY 4.0 summary](https://creativecommons.org/licenses/by/4.0/).
This license applies to this data release, not to the separate SimAgent code
repository or third-party models and software, which retain their own licenses.

## Layout

```
data/
├── datasets/                      # The benchmark: input tasks
│   ├── train_raw.jsonl            #   482 modification tasks (training split)
│   ├── test_raw.jsonl             #   119 held-out tasks (evaluation benchmark)
│   ├── all_tasks.jsonl            #   601 combined, tagged split + scenario_hash
│   ├── synthetic_train/           #   raw generated batches + gold_standard.jsonl
│   └── SPLIT.md                   #   the deterministic seed-42 scenario-grouped split
├── evaluation_remote/
│   ├── base/                      #   base-model runs (5 models incl. Sonnet-4.6 reference)
│   ├── finetuned/                 #   LoRA runs (Phi r64/r16, Qwen r16, original Qwen r64)
│   ├── openweight/
│   │   ├── deepseek-v4-pro/       #   frontier open-weight run
│   │   ├── judge-blind/           #   BLIND LLM-as-judge: 3 judges × 2 generators
│   │   ├── ambiguity/             #   ambiguity-detection: 3 judge runs
│   │   └── openended/             #   open-ended QA experiment
│   └── rescored/                  #   Metric v2: K=20 multi-seed verdicts + gold cache
└── evaluation_remote_results/
    └── finetuned/                 #   retrained Qwen r64 + Llama LoRA r64/r16 runs
```

## The benchmark (`data/datasets/`)

601 SimPy simulation **modification** tasks over 341 unique scenarios, split
80/20 by scenario (482 train / 119 test), leakage-free (verified at build
time). See [`SPLIT.md`](data/datasets/SPLIT.md).

**Record schema** (`train_raw` / `test_raw` / `all_tasks`): `task_type`
(always `"modification"`), `input` (`{scenario, question, previous_code}`),
`target` (reference SimPy code), `ground_truth_metric`
(`{metric_key, metric_value, metric_unit}`), `execution_metadata`, `batch_id`;
`all_tasks.jsonl` additionally has `split` and `scenario_hash`.

Known data-quality characteristics (disclosed in the paper): 48/119 test-task
reference programs set no RNG seed (motivating the multi-seed protocol below);
13/119 have a zero-valued gold metric; one task's stored gold value is not
recoverable from its own reference output.

## Evaluation results

**Phase-1 result schema** (`base/*`, `finetuned/*`, `deepseek-v4-pro/*`,
`evaluation_remote_results/finetuned/*`): `success`, `attempts`,
`predicted_value`, `gold_value`, `rel_error`, `logs` (full generated code per
attempt), `batch_id`, `task_type`, `task_idx`. Files produced against a
permuted test-set copy carry repaired pairing: `task_idx` is corrected and the
original index is preserved as `task_idx_runpod`. Llama LoRA files record
context-window-exhaustion failures explicitly (`reason` field); 38 such
records in the r64 file are synthesized from the run's pipeline log and marked
`synthesized_from_pipeline_log: true`.

**Blind judge schema** (`judge-blind/judge-<judge>-on-<generator>.jsonl`):
`task_idx`, `batch_id`, `blind: true`, per-dimension scores
`modification_fidelity` / `code_preservation` / `code_quality`
(each `{score, justification}`), `overall_notes`, `llm_metadata`. Judges
(DeepSeek V4 Pro, Kimi K2.6, MiniMax M2.7 via OpenRouter) saw ONLY the
scenario, request, original code, and generated code — never execution
outcomes or gold values.

**Metric v2 rescoring** (`rescored/`): per-task multi-seed verdicts.
`gold_replications.jsonl` holds K=20 seed-controlled replications of every
reference program (seeds 101–120) with the learned extraction anchors; each
rescored results file holds per-task `seed_matched_correct` /
`dist_correct` verdicts, replication statistics, and the model-side
replication values.

### What each file backs in the paper

| Paper artifact | Files |
|---|---|
| Table 2 — pass / strict accuracy (n=119) | `base/*` (5), `finetuned/{phi4-mini-lora-r64,r16, qwen25-coder-7b-lora-r16}`, `evaluation_remote_results/finetuned/{qwen25-coder-7b-lora-r64, llama3-8b-lora-r64, llama3-8b-lora-r16}`, `openweight/deepseek-v4-pro/` |
| Table 2 footnote (run-to-run variance) | `finetuned/simagent-lora_results.jsonl` (original Qwen r64: 88.2/52.1) |
| Distributional accuracy + RNG-luck analysis | `rescored/` (gold CV: median 1.7%, p90 28.2% across seeds) |
| Tables 5–6 — blind LLM-as-judge | `openweight/judge-blind/` (6 files) |
| §6.5 — ambiguity detection | `openweight/ambiguity/` (3 files) |
| Table 7 — open-ended QA | `openweight/openended/openended_results.jsonl` |

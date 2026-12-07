# Prestilla Labs — FrontierFinance Full 220/220 Public Verification Bundle

**Headline Result:** **70.51% Macro $R_{\text{all}}$** (95% bootstrap CI `[67.13%, 73.81%]`; **75.03% Must-Have Macro**; **64.55% Micro** = `7,451 / 11,543` rubrics) across all **220 public FrontierFinance queries**, single-pass (`pass@1`), graded with Samaya AI's official unmodified 3-judge majority-vote grader — at **`$0.960 / query`** Flex+Batch (`$211.16` total LLM cost; `~$1.92/q` standard synchronous list-price equivalent, excluding third-party connector fees) with **`0 / 220` failed queries** and **`0 / 220` audited temporal leaks**.

![FrontierFinance Pareto Frontier](figures/fig6_pareto_frontier.png)

![FrontierFinance Full 220 Leaderboard](figures/fig1_leaderboard.png)

## Contents

| File | Description | Size | SHA-256 (first 16 hex) |
| :--- | :--- | ---: | :--- |
| `final-220-responses.json` | All 220 raw institutional memos (`query_id`, `system_summary`) — untouched post-grading | 9,265.1 KB | `0cc875801975c22a` |
| `final-220-per_item.json` | All 11,543 per-rubric 3-judge majority-vote outcomes | 2,252.0 KB | `4e628e91a0e8ac88` |
| `final-220-summary.json` | Aggregate metrics by use case, date cohort, rubric type, and data source | 4.5 KB | `e3f6eacdd95ddad9` |
| `final-220-leak-audit.json` | Per-query point-in-time `publishedAt <= query_date` leak audit (`0/220` leaks) + reconciled Hybrid & baseline scores/costs | 89.3 KB | `d15d2c9797f0ca6f` |
| `figures/fig1_leaderboard.png` | Full 220/220 FrontierFinance leaderboard chart (11 systems) | 259.1 KB | `cbc8e35d3590122f` |
| `figures/fig6_pareto_frontier.png` | Accuracy vs. cost-per-query Pareto frontier chart | 241.7 KB | `b75a4a06d0393127` |

Full SHA-256 checksums are listed in [`SHA256SUMS.txt`](SHA256SUMS.txt). Verify locally with `shasum -a 256 -c SHA256SUMS.txt`.

## Independent Re-Grading Instructions

Anyone can independently re-grade `final-220-responses.json` using Samaya AI's official [`frontier-finance`](https://github.com/samaya-ai/frontier-finance) grader and public Hugging Face dataset ([`samaya-ai/FrontierFinance`](https://huggingface.co/datasets/samaya-ai/FrontierFinance)):

```bash
# 1. Clone Samaya AI's official grader and install all 3 judge backends
git clone https://github.com/samaya-ai/frontier-finance
cd frontier-finance
uv sync --extra all

# 2. Download the official 220-query public rubrics (frontier_finance_public.jsonl)
./scripts/download_data.sh

# 3. Export provider API keys for the 3-judge panel
export ANTHROPIC_API_KEY=...
export OPENAI_API_KEY=...
export GEMINI_API_KEY=...

# 4. Create eval.yaml pointing at Prestilla's final-220-responses.json:
cat <<'EOF' > eval.yaml
rubrics_path: frontier_finance_public.jsonl
responses_path: /path/to/final-220-responses.json
output_dir: regrade_results/

judge_models:
  - claude-sonnet-4-6
  - gemini-3.1-pro-preview
  - gpt-5.4

max_rubrics_per_call: 30
concurrency: 8
max_tokens: 64000
EOF

# 5. Run the stock 3-judge majority-vote grader
uv run frontier-finance-grader --config eval.yaml
```

## Summary Metrics & Key Disclosures

| Slice | Queries ($n$) | **Prestilla Hybrid** | **Must-Have Macro** | `gpt-6-sol` Only | Paired Lift |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Earnings & Events | 36 | **85.39%** | **90.90%** | 70.13% | +15.26 pp |
| Financial Data & Modeling | 70 | **79.94%** | **81.07%** | 72.05% | +7.89 pp |
| Coverage & Catalyst Monitoring | 27 | **73.91%** | **75.12%** | 61.29% | +12.62 pp |
| Company Research | 32 | **63.87%** | **77.63%** | 52.35% | +11.52 pp |
| Sector, Industry & Macro | 38 | **53.27%** | **58.02%** | 44.20% | +9.07 pp |
| Screening & Discovery | 17 | **45.81%** | **49.51%** | 41.62% | +4.19 pp |
| **All Public Queries** | **220** | **70.51%** | **75.03%** | **60.39%** | **+10.12 pp** |

- **Held-Out Generalization:** Decoupled synthesis was validated on a 20-query stratified pilot (`wave3a`: `57.35% -> 65.49%`, `+8.14 pp`, `t = 3.23`, `p = 0.0044`) and then applied completely untouched to the remaining **200 unseen queries**, yielding **`60.69% -> 71.01%`** (**`+10.32 pp`**, `t = 10.91`, `148 W / 36 T / 16 L`).
- **Cost & Latency Transparency:** Reported Prestilla costs cover LLM tokens only (excluding third-party data-connector subscriptions). Hybrid uses 50%-off OpenAI `gpt-6-sol` Flex Gather (`$0.530/q`, `205s` median synchronous latency) + 50%-off Google `gemini-4-neon` Batch Synthesis (`$0.429/q`, `thinking=HIGH`, `15–20 min` queue per 100q batch) = **`$0.960/q`** (`~$1.92/q` standard synchronous list-price equivalent). Fully synchronous `gpt-6-sol` Flex scores **`60.39%`** at **`$0.674/q`** (`~$1.35/q` list-price equivalent) in **`265s`** median latency.
- **Temporal Hygiene & Gather Retries:** `0/220` temporal leaks audited across every retrieved source (`publishedAt <= query_date`). Five queries (`e3ab5bfb`, `c1d3968d`, `aa2fca6b`, `f6595199`, `7fd124b1`) triggered 1 internal gather-loop retry (`gather_loop_retries: 1`) before completing normally; **`0/220` queries failed end-to-end**.
- **3-Judge Panel Transparency:** `217/220` queries completed with zero judge errors across all three judges (`claude-sonnet-4-6`, `gemini-3.1-pro-preview`, `gpt-5.4`), scoring **`70.41%` Macro** (within `0.10 pp` of the 220-query headline). Three queries (`4c3a4afd`, `62f42e72`, `ffb477d9`) experienced truncated JSON on `claude-sonnet-4-6` and were scored via Samaya AI's stock `Grader.majority_vote` over the remaining two judges (where exact 1-vs-1 ties defer to the first remaining panel model, `gemini-3.1-pro-preview`).
- **Commercial Privacy & Proprietary Code:** All API calls ran strictly under paid commercial zero-training terms. Proprietary Prestilla prompts and connector source code are not included in this verification bundle.

## Citation

```bibtex
@article{sukla2026prestilla,
  title   = {Decoupled Financial Deep-Research: Architecture and Evaluation on FrontierFinance},
  author  = {Sukla, Ambika},
  journal = {Prestilla Labs Technical Report},
  year    = {2026},
  url     = {https://github.com/prestilla-labs/frontierfinance-eval-2026}
}
```

## License

Evaluation outputs, metrics, and figures in this repository are licensed under [CC-BY-4.0](LICENSE). FrontierFinance queries and evaluation rubrics are created and licensed separately by Samaya AI under CC-BY-4.0.

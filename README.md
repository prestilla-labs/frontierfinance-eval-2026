<div align="center">
  <a href="https://labs.prestilla.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/prestilla-wordmark-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="assets/prestilla-wordmark-light.svg" />
      <img src="assets/prestilla-wordmark-light.svg" alt="Prestilla Labs" height="54" />
    </picture>
  </a>

  <h1>Decoupled Financial Deep-Research: FrontierFinance 220/220 Evaluation</h1>

  <p>
    <strong>Full public verification bundle, automated temporal-leak audit, and benchmark results by Prestilla Labs.</strong>
  </p>

  <p>
    <a href="paper/Prestilla_FrontierFinance_2026.pdf"><img src="assets/badge-report.svg" alt="Technical Report: PDF" /></a>
    <img src="assets/badge-macro.svg" alt="Macro R_all: 70.51%" />
    <img src="assets/badge-must-have.svg" alt="Must-Have Macro: 75.03%" />
    <img src="assets/badge-cost.svg" alt="Cost per Query: $0.96 Flex+Batch" />
    <img src="assets/badge-leaks.svg" alt="Temporal Leaks: 0/220" />
    <img src="assets/badge-coverage.svg" alt="Coverage: 220/220 Queries" />
    <a href="LICENSE"><img src="assets/badge-license.svg" alt="License: CC-BY-4.0" /></a>
  </p>

  <p>
    <a href="paper/Prestilla_FrontierFinance_2026.pdf"><strong>Technical Report (PDF)</strong></a> ·
    <a href="#accuracy-vs-cost-pareto-frontier">Pareto Frontier</a> ·
    <a href="#benchmark-results">Leaderboard</a> ·
    <a href="#controlled-ablations--held-out-generalization">Ablations</a> ·
    <a href="#workflow--data-source-analysis">Breakdowns</a> ·
    <a href="#architecture-overview">Architecture</a> ·
    <a href="#verification-bundle--sha-256-manifest">Artifacts</a> ·
    <a href="#independent-re-grading">Re-Grade</a>
  </p>
</div>

---

## Executive Summary

**Prestilla** reaches **70.51% Macro R<sub>all</sub>** (95% bootstrap CI `[67.13%, 73.81%]`) and **75.03% Must-Have Macro** (**64.55% Micro** = `7,451 / 11,543` rubrics; **67.42% Must-Have Micro** = `5,048 / 7,487`) across all **220 public FrontierFinance queries**, evaluated single-pass (`pass@1`) using Samaya AI's official unmodified 3-judge majority-vote grader (`claude-sonnet-4-6`, `gemini-3.1-pro-preview`, `gpt-5.4`).

- **Zero training or RL post-training:** Built entirely through systems architecture — single-wave parallel gathering (`gpt-6-sol` Flex), zero-turn deterministic Python financial analytics, lossless O(N) fairness-aware context packing, strict point-in-time (`publishedAt <= query_date`) hygiene, and decoupled high-thinking synthesis (`gemini-4-neon` Batch).
- **Audited point-in-time hygiene:** **`0 / 220` failed queries** and **`0 / 220` temporal leaks** verified programmatically across every retrieved document and price series.
- **Controlled & unseen generalization:** Over identical gathered evidence packets, decoupled synthesis lifts full-220 accuracy by **`+10.12 pp`** (`60.39% → 70.51%`, `t = 11.39`, `p < 1e-22`, `163 W / 39 T / 18 L`), generalizing completely untouched from a 20-query pilot (`+8.14 pp`) to the remaining **200 unseen queries (`60.69% → 71.01%`, `+10.32 pp`, `t = 10.91`, `148 W / 36 T / 16 L`)**.
- **Transparent unit economics:** **`$211.16` total LLM cost** across all 220 queries (**`$0.960 / query`** mean, **`$0.947 / query`** median using 50%-off Flex Gather + 50%-off Batch Synthesis; `~$1.92 / query` standard synchronous list-price equivalent, excluding third-party connector fees).

---

## Accuracy vs. Cost Pareto Frontier

<p align="center">
  <img src="figures/fig6_pareto_frontier.png" alt="FrontierFinance Accuracy vs. Cost per Query Pareto Frontier" width="100%" />
</p>

> **Reading the frontier:** Prestilla's synchronous configuration (`gpt-6-sol` Flex, `60.39%`, `$0.67/q`, `265 s` median latency) already matches RL-trained high-effort agents at roughly one-third the token cost. Decoupling final synthesis onto `gemini-4-neon` Batch (`+$0.29/q` incremental cost) shifts the frontier upward by **`+10.12 pp`** to **`70.51%`** at **`$0.96/q`** Flex+Batch (`~$1.92/q` synchronous list-price equivalent).

---

## Benchmark Results

<p align="center">
  <img src="figures/fig1_leaderboard.png" alt="FrontierFinance Full 220/220 Leaderboard (12 Systems)" width="100%" />
</p>

### Full Public FrontierFinance Comparison (220/220 Queries, 11,543 Rubrics)

| Rank | System | Macro R<sub>all</sub> | Must-Have | Leaks | Cost / Query | Latency | Source |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **1** | **Prestilla (Hybrid)** | **70.51%** | **75.03%** | **0 / 220** | **$0.96<sup>†</sup>** | **Async batch<sup>†</sup>** | **Open Bundle** |
| 2 | Gemini 4 Neon | 66.6% | — | Unaudited | — | — | [MiniMax M4 Blog](https://www.minimax.io/blog/m4)\* |
| 3 | MiniMax M4 | 64.1% | — | Unaudited | — | — | [MiniMax M4 Blog](https://www.minimax.io/blog/m4)\* |
| 4 | Samaya Sterling (High) | 60.6% | — | — | $1.83 | 372 s | [Samaya AI](https://samaya.ai) |
| **5** | **Prestilla (`gpt-6-sol` Sync)** | **60.39%** | **67.69%** | **0 / 220** | **$0.67<sup>†</sup>** | **265 s** | **Prestilla Labs** |
| 6 | Samaya Sterling (Std) | 58.9% | — | — | $0.61 | 282 s | [Samaya AI](https://samaya.ai) / [Benchmarks.Finance](https://benchmarks.finance) |
| 7 | Claude Opus 5.5 | 57.2% | — | Unaudited | — | — | [MiniMax M4 Blog](https://www.minimax.io/blog/m4)\* |
| 8 | Legacy Samaya High | 56.0% | — | — | $1.81 | 278 s | [Samaya AI](https://samaya.ai) / [Benchmarks.Finance](https://benchmarks.finance) |
| 9 | Claude Fable 5.1 (FA v2) | 55.9% | — | — | $6.89 | 268 s | [Samaya AI](https://samaya.ai) / [Benchmarks.Finance](https://benchmarks.finance) |
| 10 | Muse Spark Open (FA v2) | 53.7% | — | — | — | — | [Benchmarks.Finance](https://benchmarks.finance) |
| 11 | Claude Opus 5.5 (FA v2) | 50.9% | — | — | $1.87 | 148 s | [Samaya AI](https://samaya.ai) / [Benchmarks.Finance](https://benchmarks.finance) |
| 12 | GPT-6.2 Sol | 47.0% | — | Unaudited | — | — | [MiniMax M4 Blog](https://www.minimax.io/blog/m4)\* |

<sub>
\* Vendor-reported December 2026 scores from <a href="https://www.minimax.io/blog/m4">MiniMax M4 Technical Release</a>; no public raw memos, per-query costs, latencies, or temporal-leak audits are available.<br/>
† Prestilla LLM costs use 50%-off Flex/Batch tiers and exclude third-party connector fees: Hybrid combines <code>gpt-6-sol</code> Flex Gather ($0.530/q, 205 s median synchronous latency) + <code>gemini-4-neon</code> Batch Synthesis ($0.429/q, 15–20 min queue per 100q batch; ~$1.92/q synchronous list-price equivalent); <code>gpt-6-sol</code> Sync runs fully synchronously in 265 s median at $0.674/q (~$1.35/q list-price equivalent).
</sub>

---

## Controlled Ablations & Held-Out Generalization

| Configuration | Scope | Macro R<sub>all</sub> | Paired Delta | W / T / L | Cost / Query | Latency |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Prior Harness (`gpt-6-sol` Flex) | 220 / 220 | 56.69% | — | — | — | — |
| Hardened Harness (`gpt-6-sol` Flex) | 220 / 220 | 60.39% | +3.70 pp | 97 / 54 / 69 | $0.674 | 265 s |
| **Prestilla Hybrid (+Neon Batch Synth)** | **220 / 220** | **70.51%** | **+10.12 pp** | **163 / 39 / 18** | **$0.960** | **Async batch** |
| Pilot Validation (`wave3a`, Neon Synth) | 20 / 20 | 65.49% | +8.14 pp (`p = 0.0044`) | 15 / 3 / 2 | $0.910 | Async batch |
| **Unseen Generalization (excl. `wave3a`)** | **200 / 200** | **71.01%** | **+10.32 pp (`t = 10.91`)** | **148 / 36 / 16** | **$0.965** | **Async batch** |
| Single-Wave vs. 2-Wave Gather Audit | 15 / 15 | 42.40% | +3.41 pp | — | 0.4× cost | — |

<p align="center">
  <img src="figures/fig4_rubrics_and_progression.png" alt="Rubric-Type Qualification Rates and Controlled Full-220 Progression" width="100%" />
</p>

---

## Workflow & Data-Source Analysis

### Performance by Use Case & Date Cohort (Identical 0/220-Leak Packets)

<p align="center">
  <img src="figures/fig2_use_cases.png" alt="FrontierFinance Accuracy Across All Six Institutional Use Cases" width="100%" />
</p>

| Slice | Queries (n) | **Prestilla Hybrid** | **Must-Have Macro** | `gpt-6-sol` Only | Paired Lift |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Earnings & Events | 36 | **85.39%** | **90.90%** | 70.13% | **+15.26 pp** |
| Financial Data & Modeling | 70 | **79.94%** | **81.07%** | 72.05% | **+7.89 pp** |
| Coverage & Catalyst Monitoring | 27 | **73.91%** | **75.12%** | 61.29% | **+12.62 pp** |
| Company Research | 32 | **63.87%** | **77.63%** | 52.35% | **+11.52 pp** |
| Sector, Industry & Macro | 38 | **53.27%** | **58.02%** | 44.20% | **+9.07 pp** |
| Screening & Discovery | 17 | **45.81%** | **49.51%** | 41.62% | **+4.19 pp** |
| *Historical Queries (2024–2025)* | *170* | ***75.31%*** | *—* | *64.86%* | ***+10.45 pp*** |
| *Multi-Step Queries (2026-04-30)* | *50* | ***54.20%*** | *—* | *45.18%* | ***+9.02 pp*** |
| **All Public Queries** | **220** | **70.51%** | **75.03%** | **60.39%** | **+10.12 pp** |

### Open vs. Paywalled Data Boundary & Per-Query Cost Distribution

<p align="center">
  <img src="figures/fig3_sources_and_cost.png" alt="Micro Qualification Rate by Data Source Type and Per-Query Cost Histogram" width="100%" />
</p>

<details>
<summary><strong>Expand full 11,543-rubric breakdown tables (all 10 Data Source Types &amp; all 8 Rubric Types)</strong></summary>

#### By Data Source Type (11,543 Rubrics)

| Data Source Type | Qualified | Total | Micro Rate |
| :--- | ---: | ---: | ---: |
| Academic & Research Publications | 30 | 37 | **81.08%** |
| SEC Filings | 3,506 | 4,538 | **77.26%** |
| Company-Originated Content | 2,011 | 2,897 | **69.42%** |
| General / Unspecified (`na`) | 354 | 510 | **69.41%** |
| News & Media Sources | 143 | 268 | **53.36%** |
| Professional Knowledge | 1,126 | 2,220 | **50.72%** |
| Industry & Market Reports | 39 | 81 | **48.15%** |
| Market Data (Paywalled / Terminal) | 225 | 842 | **26.72%** |
| Regulatory & Legal Data | 16 | 134 | **11.94%** |
| Alternative Data | 1 | 16 | **6.25%** |
| **Total (Micro R<sub>all</sub>)** | **7,451** | **11,543** | **64.55%** |

#### By Rubric Type (11,543 Rubrics)

| Rubric Type | Qualified | Total | Micro Rate |
| :--- | ---: | ---: | ---: |
| Format & Presentation | 103 | 131 | **78.63%** |
| Inquiry & Question Generation | 60 | 78 | **76.92%** |
| Source & Methodology | 82 | 112 | **73.21%** |
| Analysis & Interpretation | 379 | 558 | **67.92%** |
| Factual Data Extraction | 5,493 | 8,547 | **64.27%** |
| Qualitative & Contextual Information | 667 | 1,039 | **64.20%** |
| Forward-Looking Information | 513 | 814 | **63.02%** |
| Comparative Analysis | 154 | 264 | **58.33%** |
| **Total (Micro R<sub>all</sub>)** | **7,451** | **11,543** | **64.55%** |

</details>

---

## Architecture Overview

<p align="center">
  <img src="figures/fig5_architecture.png" alt="Prestilla Decoupled Financial Deep-Research Architecture" width="100%" />
</p>

1. **Single-Wave Parallel Gathering & Point-in-Time Hygiene:** A fast tool-calling model (`gpt-6-sol` Flex) dispatches parallel SEC EDGAR, public market-price, transcript, macro, and web-search connectors under a strict `publishedAt <= query_date` connector-layer temporal gate (`0 / 220` audited leaks).
2. **Zero-Turn Deterministic Python Financial Analytics:** Immediately after retrieval — at `$0` extra LLM turns — Prestilla computes deterministic multi-convention financial tables (annualized, unannualized, and LTM ratios; exact calendar-week and short-window OHLC returns; balance-sheet and cash-flow reconciliations), firing on `61 / 220` queries.
3. **Lossless O(N) Fairness-Aware Context Packing:** Instead of invoking lossy LLM helper models to condense retrieved filings, Prestilla deterministically packs raw primary-source tables with primary-filing precedence and bulk-transcript guards into a structured evidence packet, eliminating 100% of SEC-filing starvation across all `91 / 220` oversized multi-issuer runs.
4. **Decoupled High-Thinking Synthesis:** The packed evidence packet is handed off to a dedicated high-capacity synthesis model (`gemini-4-neon`, `thinking=HIGH`, `max_output_tokens=65536`) to produce citation-grounded institutional memos without re-running retrieval tools.

---

## Verification Bundle & SHA-256 Manifest

All raw evaluation outputs, per-rubric judge verdicts, audit logs, charts, and brand assets in this repository are covered by [`SHA256SUMS.txt`](SHA256SUMS.txt). Verify integrity locally with:

```bash
shasum -a 256 -c SHA256SUMS.txt
```

| File | Description | Size | SHA-256 (first 16 hex) |
| :--- | :--- | ---: | :--- |
| [`paper/Prestilla_FrontierFinance_2026.pdf`](paper/Prestilla_FrontierFinance_2026.pdf) | Full 11-page Prestilla Labs Technical Report (PDF) | 1,079.7 KB | `47417e9be7ce7d1e` |
| [`final-220-responses.json`](final-220-responses.json) | All 220 raw institutional memos (`query_id`, `system_summary`) — untouched post-grading | 9,265.1 KB | `0cc875801975c22a` |
| [`final-220-per_item.json`](final-220-per_item.json) | All 11,543 per-rubric 3-judge majority-vote outcomes | 2,252.0 KB | `4e628e91a0e8ac88` |
| [`final-220-summary.json`](final-220-summary.json) | Aggregate metrics by use case, date cohort, rubric type, and data source | 4.5 KB | `e3f6eacdd95ddad9` |
| [`final-220-leak-audit.json`](final-220-leak-audit.json) | Per-query point-in-time `publishedAt <= query_date` leak audit (`0/220` leaks) + reconciled Hybrid & baseline scores/costs | 89.3 KB | `d15d2c9797f0ca6f` |
| [`figures/fig1_leaderboard.png`](figures/fig1_leaderboard.png) | Full 220/220 FrontierFinance leaderboard (12 systems, Hybrid + Sync) | 276.8 KB | `873be03de6834efe` |
| [`figures/fig2_use_cases.png`](figures/fig2_use_cases.png) | Accuracy across all 6 FrontierFinance use cases + Must-Have rates | 209.5 KB | `b3840cbc041784f1` |
| [`figures/fig3_sources_and_cost.png`](figures/fig3_sources_and_cost.png) | Open vs. paywalled data sources + per-query cost histogram | 215.2 KB | `7d51a037534acf23` |
| [`figures/fig4_rubrics_and_progression.png`](figures/fig4_rubrics_and_progression.png) | Rubric-type qualification rates + controlled full-220 progression | 194.4 KB | `c1ec3253422eb550` |
| [`figures/fig5_architecture.png`](figures/fig5_architecture.png) | Prestilla decoupled gather / analytics / packing / synthesis diagram | 206.3 KB | `8704bb271d1d3973` |
| [`figures/fig6_pareto_frontier.png`](figures/fig6_pareto_frontier.png) | Accuracy vs. cost-per-query Pareto frontier | 241.7 KB | `b75a4a06d0393127` |
| [`assets/prestilla-wordmark-light.svg`](assets/prestilla-wordmark-light.svg) | Official Prestilla Labs wordmark (light background, plum `#442330` + coral `#E14D36`) | 6.3 KB | `18865c741dc7c058` |
| [`assets/prestilla-wordmark-dark.svg`](assets/prestilla-wordmark-dark.svg) | Official Prestilla Labs wordmark (dark background, off-white `#F8F5F6` + coral `#E14D36`) | 6.3 KB | `1a548817dca9a4d3` |
| [`assets/prestilla-mark-light.svg`](assets/prestilla-mark-light.svg) | Official Prestilla Labs signature square mark (light background) | 0.8 KB | `2a48649b46d92f39` |
| [`assets/prestilla-mark-dark.svg`](assets/prestilla-mark-dark.svg) | Official Prestilla Labs signature square mark (dark background) | 0.8 KB | `4e031d7318d115d1` |

---

## Independent Re-Grading

Anyone can independently re-grade [`final-220-responses.json`](final-220-responses.json) using Samaya AI's official [`frontier-finance`](https://github.com/samaya-ai/frontier-finance) grader and the public Hugging Face dataset ([`samaya-ai/FrontierFinance`](https://huggingface.co/datasets/samaya-ai/FrontierFinance)):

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

# 4. Create eval.yaml pointing at Prestilla's final-220-responses.json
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

---

## Methodological Disclosures & Limitations

- **No Official Dev/Test Split:** FrontierFinance releases 220 public queries without a separate official validation split. Earlier harness engineering (`56.69% → 60.39%`) was informed by public failure taxonomy without query-ID hardcoding; decoupled synthesis (`60.39% → 70.51%`) was validated on a 20-query stratified pilot (`wave3a`, `+8.14 pp`) and then applied completely untouched to the remaining **200 unseen queries (`+10.32 pp`)**.
- **Pricing Tier & Latency Disclosure:** Reported Prestilla costs cover LLM tokens only (excluding third-party data-connector fees). Hybrid uses 50%-off `gpt-6-sol` Flex Gather (`$0.530/q`, `205 s` median sync) + 50%-off `gemini-4-neon` Batch Synthesis (`$0.429/q`, `15–20 min` queue per 100q batch) = `$0.960/q` (`~$1.92/q` synchronous list-price equivalent). Fully synchronous `gpt-6-sol` Flex scores `60.39%` at `$0.674/q` (`~$1.35/q` list-price equivalent) in `265 s` median latency.
- **3-Judge Panel Completeness:** `217 / 220` queries completed with zero judge errors across all three judges, scoring **`70.41%` Macro** (within `0.10 pp` of the 220-query headline). Three queries (`4c3a4afd`, `62f42e72`, `ffb477d9`) experienced truncated JSON on `claude-sonnet-4-6` and were scored via Samaya AI's stock `Grader.majority_vote` over the remaining two judges (where exact 1-vs-1 ties defer to `gemini-3.1-pro-preview`).
- **Temporal Hygiene & Gather Retries:** `0 / 220` temporal leaks audited across every retrieved source (`publishedAt <= query_date`). Five queries (`e3ab5bfb`, `c1d3968d`, `aa2fca6b`, `f6595199`, `7fd124b1`) triggered 1 internal gather-loop retry (`gather_loop_retries: 1`) before completing normally; **`0 / 220` queries failed end-to-end**.
- **Rubric-Recall Verbosity Sensitivity:** `gemini-4-neon` memos average `45 KB` vs. `15 KB` on `gpt-6-sol`. While recall-oriented rubric benchmarks naturally reward thoroughness, our prior error audit found that `29.7%` of missed numeric criteria on `gpt-6-sol` were facts already present in the packed packet but omitted during compression.
- **Commercial Privacy & Closed Source:** All API calls ran strictly under paid commercial zero-training terms. Proprietary Prestilla prompts, connector code, and tuning constants are not included in this verification bundle.

---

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

Evaluation outputs, metrics, figures, and brand assets in this repository are licensed under [CC-BY-4.0](LICENSE) (Prestilla brand marks are © Prestilla Labs; please retain attribution when citing results). FrontierFinance queries and evaluation rubrics are created and licensed separately by Samaya AI under CC-BY-4.0.

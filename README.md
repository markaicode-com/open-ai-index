---
license: cc-by-4.0
task_categories:
  - text-classification
  - tabular-classification
language:
  - en
tags:
  - ai-index
  - llm-evaluation
  - developer-tools
  - markaicode
  - benchmark
  - telemetry
pretty_name: Markaicode Open AI Recommendation & Ecosystem Index
size_categories:
  - 1K<n<10K
configs:
  - config_name: ai_index_answers
    data_files:
      - split: train
        path: data/ai-index-2026-12-28.jsonl
  - config_name: ai_index_summary
    data_files:
      - split: train
        path: data/ai-index-2026-12-28-summary.jsonl
  - config_name: ecosystem_telemetry
    data_files:
      - split: train
        path: data/ecosystem-telemetry-2026-12-31.jsonl
---

# Markaicode Open AI Recommendation & Ecosystem Index

Auditable, SHA-256-verified dataset tracking **which developer tools AI assistants actually recommend** (ChatGPT, Gemini, Claude, and Perplexity across Web Search and Memory modes) alongside **objective external developer adoption** (GitHub Stars/Forks + 30-day PyPI and npm downloads).

- **Publisher:** Markaicode Research
- **Release Date:** `2026-12-31` (AI Index snapshot `2026-12-28`, Ecosystem Telemetry `2026-12-31`)
- **Flagship Report Slug:** `/findings/2026-12-31-github-stars-vs-ai-recommendations-and-sdk-installs/`

## Dataset Files

| File | Rows | Description |
| :--- | ---: | :--- |
| `data/ai-index-2026-12-28.jsonl` | 1260 | Redacted answer-level records across 15 categories × 12 buyer questions × 7 LLM modes (ChatGPT/Gemini/Claude Web+Memory + Perplexity Web). |
| `data/ai-index-2026-12-28-summary.csv` | 2074 | Category-level brand mention shares, 95% Wilson confidence intervals, first-place counts, and per-mode splits. |
| `data/ecosystem-telemetry-2026-12-31.csv` | 52 | Live GitHub (stars, forks, open issues, pushed_at, license), PyPI 30d downloads, and npm 30d downloads for 52 core AI & infrastructure tools. |
| `SHA256SUMS.txt` | 4 | SHA-256 cryptographic checksums for independent verification. |

## Quickstart (Python / Hugging Face Datasets)

```python
from datasets import load_dataset

# Load 1,260 auditable LLM recommendation answers
answers = load_dataset("Marksawmy/open-ai-index", "ai_index_answers", split="train")

# Load brand mention shares with 95% Wilson confidence intervals
summary = load_dataset("Marksawmy/open-ai-index", "ai_index_summary", split="train")

# Load objective GitHub + PyPI + npm developer adoption telemetry
eco = load_dataset("Marksawmy/open-ai-index", "ecosystem_telemetry", split="train")
```

## Quickstart (DuckDB / SQL)

```sql
SELECT slug, github_stars, pypi_downloads_30d, npm_downloads_30d, combined_pkg_downloads_30d
FROM read_csv_auto('data/ecosystem-telemetry-2026-12-31.csv')
ORDER BY combined_pkg_downloads_30d DESC
LIMIT 10;
```

## Citation

```bibtex
@dataset{markaicode_open_ai_index_2026,
  author       = {Markaicode Research},
  title        = {Markaicode Open AI Recommendation and Ecosystem Telemetry Index (2026-12)},
  year         = {2026},
  month        = dec,
  publisher    = {Markaicode}
}
```

## License

Released under [CC BY 4.0](LICENSE).

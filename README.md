## Temporal-Causal Language Manifold (TCLM) with Multi-Source Consensus Dynamics

This repository contains a runnable prototype that:
- Ingests text from multiple sources (RSS news, arXiv abstracts)
- Preprocesses and time-bins documents
- Embeds text using SentenceTransformer
- Builds temporal manifolds of concepts/terms
- Estimates causal influence between sources (VAR/Granger)
- Computes consensus dynamics across sources (Kalman-style fusion)
- Forecasts future semantic trajectories
- Provides CLI commands and sample data to run end-to-end

### Quickstart

1) Python 3.10+ recommended

```bash
python -m venv .venv
. .venv/Scripts/activate  # Windows PowerShell: . .venv/Scripts/Activate.ps1
pip install -r requirements.txt
```

2) Run sample pipeline (no API keys required):

```bash
python -m tclm.cli run --concept "privacy" --start 2020-01-01 --end 2020-12-31 --freq M
```

3) Outputs:
- Data: `data/processed/*.parquet`
- Embeddings/trajectories: `artifacts/` 
- Plots: `outputs/plots/*.png`

### Structure

```
tclm/
  cli.py               # CLI entry
  config.py            # Config and paths
  ingest/
    rss.py             # RSS news ingest
    arxiv.py           # arXiv ingest
  preprocess/
    clean.py           # Text cleaning
    timebin.py         # Time binning utilities
  semantic/
    embed.py           # SentenceTransformer embeddings
    manifold.py        # Temporal manifold utilities
    topics.py          # Topic extraction (simple)
  causal/
    influence.py       # VAR/Granger utilities
    consensus.py       # Consensus dynamics
  forecast/
    models.py          # Forecasting (ARIMA/VAR)
  viz/
    plots.py           # Plotting utilities
data/
artifacts/
outputs/plots/
```

### Notes

- The prototype avoids external API keys by using RSS and arXiv.
- You can extend sources (Twitter/news APIs) via new modules under `tclm/ingest/`.
- For first run, models are downloaded automatically by `sentence-transformers`.



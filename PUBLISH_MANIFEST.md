# Publish manifest, GitHub repo `deutsche-bahn-performance-analysis`

**Status: PREPARED, NOT PUBLISHED.** This manifest lists exactly what is to
be uploaded when the repo is created under https://github.com/rashedrana.
Prepared 2026-11-14. Repo description suggestion: "Deutsche Bahn
performance 2010–2024: punctuality, passengers and investment from DB's
own published key figures, two structural breaks (COVID-19,
Deutschlandticket), reproducible dataset, SQL and a journal-format paper."
Topics suggestion: deutsche-bahn, data-analysis, python, sql, sqlite,
transport, econometrics, pandas, matplotlib, open-data.

## Upload these files (22 files)

Root:
- `README.md`
- `requirements.txt`
- `.gitignore`

`data/`
- `data/db_performance.csv`, compiled dataset (8 series, 2010–2024)
- `data/sources.md`, per-series sources, cross-checks, gaps, discrepancies

`src/`
- `src/compile_data.py`
- `src/analysis.py`
- `src/build_db.py`
- `src/figures.py`

`sql/`
- `sql/queries.sql`

`outputs/`
- `outputs/results.json`
- `outputs/db_yearly.csv`
- `outputs/sql_results.md`
- `outputs/figures/fig1_ld_punctuality.png`
- `outputs/figures/fig2_regional_punctuality.png`
- `outputs/figures/fig3_passengers_stacked.png`
- `outputs/figures/fig4_passengers_indexed.png`
- `outputs/figures/fig5_capex_punctuality.png`
- `outputs/figures/fig6_scatter_punct_demand.png`
- `outputs/figures/fig7_break_model.png`
- `outputs/figures/fig8_infra_delays.png`

`paper/`, Markdown and Word sources only (**no PDF**, standing rule:
paper PDFs are never uploaded to GitHub)
- `paper/paper.md`
- `paper/paper_twocol.md`
- `paper/paper.docx`
- `paper/paper_twocol.docx`
- `paper/build_journal.py`

## Do NOT upload

- `paper/paper.pdf` (single-column paper PDF, kept locally only)
- `paper/paper_twocol.pdf` (two-column paper PDF, kept locally only)
- `.venv/` (virtual environment)
- `bahn.db` (SQLite build artifact; regenerable via `src/build_db.py`,
  already covered by `.gitignore`)
- `__pycache__/`, `.DS_Store`
- `PUBLISH_MANIFEST.md` (this file, internal publishing note)

## Local-only deliverables (not for the repo)

- `paper/paper_twocol.pdf`, main paper, two-column journal format, 7 pages
- `paper/paper.pdf`, single-column version, 11 pages

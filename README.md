# ESG and Financial Stability of Pharmaceutical Firms — Replication Package

Data and code for:

> G. Sreenivasulu, "Does ESG Performance Make Pharmaceutical Firms Financially More Stable?
> A PRISMA-Guided Systematic Review, Direction-of-Effect Synthesis and Exploratory
> Meta-Analysis of Global Evidence" (manuscript under review, 2026).

Archived version (DOI): **https://doi.org/10.5281/zenodo.XXXXXXX** ← replace after Zenodo release
Code repository: **https://github.com/<USERNAME>/esg-pharma-review** ← replace after upload

## Contents

| Path | What it is | Manuscript item |
|---|---|---|
| `data/search_log.csv` | The ten database queries, fields, filters, date and record counts | Table 1, Table S1 |
| `data/included_studies.csv` | The 49 included studies: full citation, DOI, country, market, design, sample, ESG measure, outcome, coded direction, reporting completeness | Table 4, Table S3 |
| `data/meta_analysis_inputs.csv` | t-statistics, N and number of other regressors for the three poolable studies | Table S5 |
| `data/Supplementary_Data.xlsx` | Full supplementary workbook (Tables S1–S6, incl. the 116-report screening log S2 and PRISMA checklist S6) with live formulas | Tables S1–S6 |
| `code/01_vote_count.py` | Direction-of-effect synthesis: Wilson CI, exact sign test, Fisher test | Table 5, Section 3.3 |
| `code/02_meta_analysis.py` | DerSimonian–Laird random-effects pooling of partial correlations, Q, I², τ², HKSJ, prediction interval, leave-one-out, forest plot | Section 3.4, Figure 2 |
| `code/03_rerun_database_search.py` | Re-runs the Table 1 queries through the OpenAlex and Semantic Scholar APIs | Table 1, Figure 1 |
| `results/` | Outputs written by the scripts | — |

## How to reproduce

```bash
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python code/01_vote_count.py       # -> results/table5_vote_count.csv
python code/02_meta_analysis.py    # -> results/meta_analysis_results.csv, results/figure2_forest_plot.png
python code/03_rerun_database_search.py --email you@example.org   # optional, needs internet
```

Tested with Python 3.11+, NumPy 2.x, SciPy 1.1x, pandas 2–3, Matplotlib 3.x. Scripts 01 and 02
run offline in a few seconds.

## Expected results

| Quantity | Value |
|---|---|
| All studies: favourable / codable | 29 / 34 = 85.3% (Wilson 95% CI 69.9–93.6), sign test p < 0.0001 |
| Stability outcomes | 6 / 6 = 100% (61.0–100), p = 0.031 |
| Performance outcomes | 23 / 28 = 82.1% (64.4–92.1), p = 0.0009 |
| Emerging vs developed | 85.7% vs 75.0%, Fisher exact p = 0.51 |
| Pooled partial r (DL) | −0.101 (95% CI −0.231 to 0.032) |
| HKSJ 95% CI | −0.528 to 0.366 |
| Heterogeneity | Q = 6.91 (df = 2, p = 0.032), I² = 71.1%, τ² = 0.0085 |
| 95% prediction interval | −0.915 to 0.876 |
| Leave-one-out | without [15]: −0.147; without [14] or [34]: +0.099 |

## Notes and limitations

* **Search counts drift.** OpenAlex and Semantic Scholar are live indexes, so re-running script 03
  today will not return exactly the counts recorded on 16 November 2026. The recorded counts in
  `data/search_log.csv` are the ones the review used.
* **Assumption for study [34].** N = 330 was inferred from 33 firms × 10 years and p = 4 other
  regressors was assumed, because the article does not state them (see the `note` column).
* **Direction codes** (`+`, `-`, `Mixed`, `Unclear`) and reporting-completeness codes
  (`Complete`, `Partial`, `NR`) follow Section 2.5 of the manuscript. `market` is `Emerging`,
  `Developed/Global` (USA, Europe, global samples) or `NS` (country not stated).
* The primary studies themselves are copyrighted and are **not** redistributed; each is
  identified by its DOI.

## Licence

Code: MIT (see `LICENSE`). Data files: CC BY 4.0.

## Citation

See `CITATION.cff`. Please cite the article and the archived dataset DOI.

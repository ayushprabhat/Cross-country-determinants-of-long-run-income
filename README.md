# Python Scripts — Cross-Country Determinants Assignment

This folder contains the Python scripts and supporting files used to build
`Assignment_02_Cross-Country_Determinants.html`.

## Files

| File | Purpose |
|------|---------|
| `Weil_Lab_Data_2012_Final.xlsx` | Source dataset (190 economies × 114 variables) |
| `datasets_chart_data.json` | Pre-computed scatter datasets for the 17 Chart.js plots |
| `01_gen_html_part1.py` | Builds CSS, hero, methodology section, Q1, Q2 |
| `02_gen_html_part2.py` | Builds Q3, Q4, synthesis, references, footer, JS |
| `03_postprocess_v3_citations.py` | Adds hyperlinks to citations, widens prose containers |
| `04_postprocess_v4_format.py` | Renames sections, fixes table alignment, restructures references |
| `05_postprocess_v5_synthesis.py` | Reorganises references by question, rewrites synthesis closing |
| `06_audit_recompute_statistics.py` | Recomputes every regression statistic from the raw data |

## Build sequence

The HTML was built incrementally over six versions (v1–v7). To rebuild:

```bash
# Generate the v2 base
python 01_gen_html_part1.py    # produces partial HTML
python 02_gen_html_part2.py    # appends the rest

# Apply the post-processing chain
python 03_postprocess_v3_citations.py  # v2 → v3
python 04_postprocess_v4_format.py     # v3 → v4
python 05_postprocess_v5_synthesis.py  # v4 → v5
# v5 → v6: factual audit fixes (Burundi income, Bahamas/Mongolia, lifeex/infmor correlation, Fogel softening)
# v6 → v7: citation pruning (47 body cites → 35; 22 references → 16)
```

Note: the post-processing scripts assume specific HTML produced by the
generators above; running them out of order will fail.

## Reproducing the audit

The cleanest way to verify every statistic in the HTML is to run:

```bash
python 06_audit_recompute_statistics.py
```

This reads the source Excel file directly, recomputes each Pearson r, OLS
slope, t-statistic, p-value, and R-squared, and reports them alongside the
values claimed in the HTML report. All numbers should match within rounding
tolerance.

## Dependencies

```
pandas
numpy
scipy
openpyxl       # for reading .xlsx
playwright     # for rendering verification (optional)
```

Install with:

```bash
pip install pandas numpy scipy openpyxl
# Optional, for chart-rendering verification:
pip install playwright && playwright install chromium
```

## Methodology notes

- **OECD-24 subset** is hand-coded from the 24 pre-1975 OECD members,
  because the Weil dataset has no `oecd` column. The list is in the
  audit script.
- **Productivity growth** (`prodgrowth`) is the Solow-residual TFP growth
  series in the dataset, not raw GDP-per-capita growth.
- **Test-score data** (`testscores09`) is the Hanushek–Woessmann composite of
  PISA, TIMSS, and PIRLS scores, scaled so 500 ≈ OECD average.
- **Instability** (`instability`) is the WGI Political-Stability indicator,
  sign-flipped so higher = more unstable.
- All regressions are bivariate OLS by `scipy.stats.linregress`. The
  conditional-convergence specifications mentioned in the report (full MRW
  augmented-Solow) are referenced but not estimated.
- Listwise deletion is used throughout. Sample sizes in the regression
  panels reflect this.

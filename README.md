# Scripts for the cross-country determinants assignment

These are the scripts I used to build the HTML report for ECO904E
Assignment 2. Most of them are utility scripts I'd run once and not
touch again - the audit script (`06_...`) is the one worth keeping
around because it lets me re-verify the regression numbers any time.

## Files

- `Weil_Lab_Data_2012_Final.xlsx` - the source dataset
- `datasets_chart_data.json` - pre-computed scatter datasets for the
  Chart.js plots, written out so I don't have to ship pandas to the browser
- `01_gen_html_part1.py` / `02_gen_html_part2.py` - generate the base HTML
  in two passes (the file got too big for one script to be readable)
- `03_postprocess_v3_citations.py` - hyperlink the citations, rewrite
  the awkward "Strong drop" endings into proper sentences, swap in the
  first version of the bibliography
- `04_postprocess_v4_format.py` - cosmetic fixes: link colours, table
  alignment, chart-grid breakpoints, expand "MRW" to the full citation,
  rename a few section headers, force horizontal x-axis labels in the JS
- `05_postprocess_v5_synthesis.py` - tidy the methodology subtitle,
  drop one redundant Q1 paragraph, regroup the references under each Q
- `06_audit_recompute_statistics.py` - re-runs every regression in the
  report from the raw data so the numbers can be checked

## Running them

To rebuild the HTML from scratch:

```
python 01_gen_html_part1.py
python 02_gen_html_part2.py
python 03_postprocess_v3_citations.py
python 04_postprocess_v4_format.py
python 05_postprocess_v5_synthesis.py
```

Each post-processor reads the previous version's HTML and writes the
next one, so they have to run in order.

To verify the statistics in the report:

```
python 06_audit_recompute_statistics.py
```

## Dependencies

```
pandas
numpy
scipy
openpyxl
```

`pip install pandas numpy scipy openpyxl`. The audit script doesn't
need anything else.

## A few notes

- The OECD-24 list (in the audit script) is hand-coded because the
  dataset doesn't have an `oecd` column. I used the pre-1975 OECD
  members - if your professor uses a different cutoff, the OECD subset
  numbers will shift slightly.
- `prodgrowth` is the Solow-residual TFP growth in the dataset, not raw
  GDP-per-capita growth. Worth pointing out because Q4 is specifically
  about productivity, not income.
- All regressions are bivariate OLS via `scipy.stats.linregress`.
  Listwise deletion throughout.
- `infmor09` loads as object dtype because of mixed types in the
  source spreadsheet - the audit script forces it to numeric on import.

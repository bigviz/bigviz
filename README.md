# BigViz

**[bigviz.fyi](https://bigviz.fyi)**: instant charts for huge CSV, JSON, Parquet and Excel files, entirely in your browser.

Drop a file and BigViz detects which columns are dates, numbers and categories, summarises every column and draws charts straight away. The file is never uploaded: it is split at line boundaries and scanned in parallel by Web Workers, and only the aggregates needed for the charts are kept in memory. A 1 GB CSV with 19 million rows takes one to two seconds on a recent laptop.

Free, no sign-up, no cookies, no analytics.

## What it opens

| Format | Page |
|---|---|
| CSV and TSV of any size | [CSV viewer](https://bigviz.fyi/csv-viewer), [TSV viewer](https://bigviz.fyi/tsv-viewer), [CSV too big for Excel](https://bigviz.fyi/csv-too-big-for-excel) |
| JSON arrays, NDJSON / JSON Lines logs | [JSON viewer](https://bigviz.fyi/json-viewer), [NDJSON viewer](https://bigviz.fyi/ndjson-viewer) |
| Apache Parquet | [Parquet viewer](https://bigviz.fyi/parquet-viewer) |
| Excel (.xlsx, .xls) | [Excel to chart](https://bigviz.fyi/excel-to-chart) |
| Gzip-compressed files (.csv.gz, .ndjson.gz) | [CSV.GZ viewer](https://bigviz.fyi/csv-gz-viewer) |
| Terraform, YAML, XML and other config files, as a tree with a reference graph | [Terraform visualizer](https://bigviz.fyi/terraform-visualizer) |

## How it works

[Charting a 1 GB CSV in about a second, in the browser](https://dev.to/ivan_i_f3e0fa074d9e6e8f97/charting-a-1-gb-csv-in-about-a-second-in-the-browser-2gk2): splitting a file across Web Workers, parsing fields straight from bytes, and quoted fields that cross chunk boundaries.

## Contact

Bug reports and files that do not chart well: hello@bigviz.fyi. A few anonymised rows that show the problem are enough.

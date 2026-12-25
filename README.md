# BigViz

**[bigviz.fyi](https://bigviz.fyi)**: instant charts for huge CSV, JSON, Parquet, Excel and other data files, entirely in your browser.

Drop a file and BigViz works out which columns are dates, numbers and categories, summarises every column and draws a chart before you click anything. The file is never uploaded: the page's Content Security Policy blocks all network connections, the file is read in pieces by Web Workers on every CPU core, and only the totals and samples needed for the charts are kept in memory, so files larger than the memory of the tab work.

Free, no sign-up, no cookies, no analytics.

## How fast

Measured on a Raspberry Pi 5 (4 cores) in Chromium, time to every row read, a summary of each column and the main chart ([details](https://bigviz.fyi/csv-viewer-benchmark)):

| CSV file | BigViz | DuckDB-WASM in the same browser |
|---|---|---|
| 67 MB, 2 million rows | 0.84 s | 1.3 s count, 1.2 s group by, 2.9 s summarize |
| 1 GB, 30 million rows | 8.1 s | 10.9 s count, 15.8 s group by, 38.0 s summarize |
| 10 GB, 300 million rows | 77 s | not run |

On a 14-thread laptop a 1 GB CSV with 19 million rows takes 1.1 to 1.2 seconds.

## What it opens

| Format | Page |
|---|---|
| CSV and TSV of any size, several files with the same header as one table | [CSV viewer](https://bigviz.fyi/csv-viewer), [TSV viewer](https://bigviz.fyi/tsv-viewer), [CSV too big for Excel](https://bigviz.fyi/csv-too-big-for-excel) |
| JSON arrays, NDJSON / JSON Lines logs | [JSON viewer](https://bigviz.fyi/json-viewer), [NDJSON viewer](https://bigviz.fyi/ndjson-viewer) |
| Apache Parquet, Arrow IPC and Feather | [Parquet viewer](https://bigviz.fyi/parquet-viewer), [Arrow and Feather viewer](https://bigviz.fyi/arrow-feather-viewer) |
| Excel (.xlsx, .xls) and OpenDocument (.ods) | [Excel to chart](https://bigviz.fyi/excel-to-chart) |
| SQLite databases | [SQLite viewer](https://bigviz.fyi/sqlite-viewer) |
| XML files of repeated records, such as an Apple Health export | [XML viewer](https://bigviz.fyi/xml-viewer), [Apple Health export](https://bigviz.fyi/apple-health-export-charts) |
| Any of these compressed with gzip, Zstandard, bzip2 or xz, or inside .zip and .tar archives | [CSV.GZ viewer](https://bigviz.fyi/csv-gz-viewer) |
| Terraform modules, YAML, other XML and config files, as a tree with a reference graph | [Terraform visualizer](https://bigviz.fyi/terraform-visualizer) |

## What you can do with it

- Charts chosen automatically: time series, bars, histograms, stacked and 100% bars, heatmaps, box plots, small multiples, scatter and density, a correlation matrix, maps of points and of countries or US states.
- Change X, Y, aggregate and split by hand; group dates by day, week, month, quarter, year, weekday or hour.
- Filter rows on several conditions, add computed columns from a formula such as `[price] * qty`, and see count, sum, mean, minimum and maximum of every group side by side as a [pivot table](https://bigviz.fyi/csv-pivot-table).
- Scroll, sort and filter every row of the file in a table, and save the matching rows as CSV, JSON or Excel ([Parquet to CSV](https://bigviz.fyi/parquet-to-csv), [JSON to Excel](https://bigviz.fyi/json-to-excel)).
- Export a chart as PNG or SVG and its numbers as CSV; the chart settings are kept in the page address, never the data.

## Limits

No SQL or joins, and cells cannot be edited. Excel, JSON, XML and Parquet need much more work per byte than CSV, so they are slower per megabyte. Nothing is stored, so there is nothing to share except a link to the chart settings and exported files. The full list is on the [comparison page](https://bigviz.fyi/large-csv-viewer-comparison#weaker).

## Guides

[More than a million rows in a CSV](https://bigviz.fyi/csv-more-than-a-million-rows) · [Open a Parquet file](https://bigviz.fyi/open-parquet-file) · [Open a Feather or Arrow file](https://bigviz.fyi/open-feather-file) · [Pivot table from a large CSV](https://bigviz.fyi/pivot-table-large-csv) · [Sort a large CSV](https://bigviz.fyi/sort-large-csv-file) · [Filter a large CSV](https://bigviz.fyi/filter-large-csv-file) · [Analyse JSON Lines logs](https://bigviz.fyi/analyse-ndjson-logs) · [Chart an Apple Health export](https://bigviz.fyi/apple-health-export-charts) · [Garbled characters in a CSV](https://bigviz.fyi/csv-encoding-garbled-characters) · [Excel opens a CSV in one column](https://bigviz.fyi/excel-csv-one-column)

## How it works

[Charting a 1 GB CSV in about a second, in the browser](https://dev.to/ivan_i_f3e0fa074d9e6e8f97/charting-a-1-gb-csv-in-about-a-second-in-the-browser-2gk2): splitting a file across Web Workers, parsing fields straight from bytes, and quoted fields that cross chunk boundaries.

## Contact

Bug reports and files that do not chart well: hello@bigviz.fyi. A few anonymised rows that show the problem are enough.

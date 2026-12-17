# Which Airlines Get You There On Time?

A short Quarto report that briefs a (fictional) airline operations team on flight delays,
using the `nycflights13` dataset: all 336,776 domestic flights that left New York City
(JFK, LGA, EWR) in 2013.

Made for the *Communication* exercise in **Advanced Statistical Methods & Optimization**
(WS 2026/27), 14 December 2026.

**Language:** the whole analysis is written in **R** (`dplyr` for data wrangling, `ggplot2`
for the chart, `knitr` for the table). The R code lives inside the Quarto file.

## Why Quarto is needed

The report is a Quarto document (`.qmd`). A `.qmd` file mixes normal text (Markdown) with
chunks of R code. Quarto is the program that turns it into the finished report:

1. It runs every R code chunk (through `knitr`), so the numbers, chart and table are
   calculated fresh from the data each time.
2. It puts the results (chart, table, inline numbers like "76%") into the text.
3. It converts everything with Pandoc into one self-contained HTML page.

Without Quarto you would only have separate R scripts plus numbers copied into a document by
hand. With Quarto the text and the analysis stay in one file, so the report is
**reproducible**: anyone can render it again and get the same results, and a change in the
data or code updates the whole report automatically. Quarto also handles the layout:
table of contents, numbered figure and table captions, hidden code (`echo: false`) and the
theme.

## What the report shows

- **Question:** which airlines are the most reliable partners for flights out of New York?
- **Main result:** of the 11 airlines with at least 1,000 flights, **Virgin America** had
  the most flights arrive on time (about 81%) and **AirTran Airways** the fewest (about 64%).
  About 76% of all flights that landed arrived on time.
- **Recommendation:** use the top airlines for time-critical trips, and plan extra buffer
  time for connections on the airlines at the bottom.
- **Limitations:** NYC departures in 2013 only, no data on *why* flights were late, and
  airlines fly different routes. The report describes what happened. It doesn't prove that
  one airline is better run than another.

## Methods

- **On time** means arriving less than 15 minutes late (the US DOT definition).
  Cancelled flights count as *not* on time.
- Data wrangling with `dplyr` (`mutate` + `case_when`, `group_by` + `summarise`, `filter`,
  `left_join`, `arrange`).
- The report shows both the median and the mean delay, because a few very late flights
  push the mean up.
- All numbers in the text are computed with inline R, not typed in by hand.
- One sorted bar chart (`ggplot2`, best and worst airline highlighted, no grid lines to
  keep the data-ink ratio high) and one summary table (`knitr::kable`), both with captions.
- No code is shown in the report (`echo: false`). The HTML is a single self-contained file.

## Files

| File | What it is |
|---|---|
| `flight_delays_report.qmd` | The Quarto source: text plus R code |

The rendered HTML is not stored in the repo. Render the `.qmd` (see below) to create
`flight_delays_report.html`, then open it in any browser.

## How to reproduce

You need R, Quarto and these packages:

```r
install.packages(c("dplyr", "ggplot2", "knitr", "rmarkdown", "nycflights13"))
```

Then render:

```bash
quarto render flight_delays_report.qmd
```

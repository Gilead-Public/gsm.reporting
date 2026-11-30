# Get started with gsm.reporting

gsm.reporting takes the output of the gsm metric workflows (for example,
the KRIs in gsm.kri) and turns it into the **reporting data model**: a
small set of tables that reports, charts and downstream tools read.

``` r

library(gsm.reporting)
```

## The reporting tables

| Table | One row per | Built by |
|----|----|----|
| `Reporting_Groups` | group (study, site, country) and attribute | [`dplyr::bind_rows()`](https://dplyr.tidyverse.org/reference/bind_rows.html) of the mapped group metadata |
| `Reporting_Metrics` | metric | [`MakeMetric()`](https://gilead-public.github.io/gsm.reporting/dev/reference/MakeMetric.md) |
| `Reporting_Results` | metric, group and snapshot | [`BindResults()`](https://gilead-public.github.io/gsm.reporting/dev/reference/BindResults.md), [`CalculateChange()`](https://gilead-public.github.io/gsm.reporting/dev/reference/CalculateChange.md), [`FilterByLatestSnapshotDate()`](https://gilead-public.github.io/gsm.reporting/dev/reference/FilterByLatestSnapshotDate.md) |
| `Reporting_Bounds` | metric, threshold and denominator | [`MakeBounds()`](https://gilead-public.github.io/gsm.reporting/dev/reference/MakeBounds.md) |
| `Reporting_Distributions` | metric, group, variable and category | [`BindResults()`](https://gilead-public.github.io/gsm.reporting/dev/reference/BindResults.md) |

`MetricID` links `Reporting_Metrics`, `Reporting_Results`,
`Reporting_Bounds` and `Reporting_Distributions`. `GroupID` and
`GroupLevel` link results to `Reporting_Groups`.

gsm.core ships sample versions of these tables, built from simulated
data:

``` r

dfResults <- gsm.core::reportingResults
dfMetrics <- gsm.core::reportingMetrics

head(dfResults[, c("GroupID", "MetricID", "Numerator", "Denominator", "Metric", "Score", "Flag")])
#>   GroupID         MetricID Numerator Denominator     Metric      Score Flag
#> 1   0X031 Analysis_kri0001         2          27 0.07407407         NA   NA
#> 2   0X103 Analysis_kri0001         1          11 0.09090909         NA   NA
#> 3  0X1091 Analysis_kri0001         6          22 0.27272727         NA   NA
#> 4   0X126 Analysis_kri0001        10         178 0.05617978 -0.8118433    0
#> 5  0X1284 Analysis_kri0001        23         337 0.06824926 -0.5836927    0
#> 6  0X1347 Analysis_kri0001        38         361 0.10526316  1.0888241    0
head(dfMetrics[, c("MetricID", "Abbreviation", "Metric", "AnalysisType", "Threshold")])
#>           MetricID Abbreviation                                Metric
#> 1 Analysis_kri0001           AE                    Adverse Event Rate
#> 2 Analysis_kri0002          SAE            Serious Adverse Event Rate
#> 3 Analysis_kri0003           PD Non-Important Protocol Deviation Rate
#> 4 Analysis_kri0004          IPD     Important Protocol Deviation Rate
#> 5 Analysis_kri0005           LB         Grade 3+ Lab Abnormality Rate
#> 6 Analysis_kri0006         SDSC            Study Discontinuation Rate
#>   AnalysisType Threshold
#> 1         rate -2,-1,2,3
#> 2         rate -2,-1,2,3
#> 3         rate -3,-2,2,3
#> 4         rate -3,-2,2,3
#> 5       binary       2,3
#> 6       binary       2,3
```

## Building a table

Each function works on its own. For example,
[`MakeBounds()`](https://gilead-public.github.io/gsm.reporting/dev/reference/MakeBounds.md)
computes the threshold lines that charts draw, for one snapshot:

``` r

dfLatest <- dfResults[dfResults$SnapshotDate == max(dfResults$SnapshotDate), ]
dfBounds <- MakeBounds(dfResults = dfLatest, dfMetrics = dfMetrics)
#> Warning: Warning: Failed to parse strThreshold ('NA') to a numeric
#> vector.
head(dfBounds)
#> # A tibble: 6 × 8
#>   Threshold Denominator LogDenominator Numerator  Metric MetricID        StudyID
#>       <dbl>       <dbl>          <dbl>     <dbl>   <dbl> <chr>           <chr>  
#> 1        -2        107.           4.67     0.120 0.00112 Analysis_kri00… AA-AA-…
#> 2        -2        110.           4.70     0.249 0.00226 Analysis_kri00… AA-AA-…
#> 3        -2        113.           4.73     0.380 0.00336 Analysis_kri00… AA-AA-…
#> 4        -2        116.           4.76     0.513 0.00441 Analysis_kri00… AA-AA-…
#> 5        -2        119.           4.78     0.648 0.00543 Analysis_kri00… AA-AA-…
#> 6        -2        123.           4.81     0.784 0.00640 Analysis_kri00… AA-AA-…
#> # ℹ 1 more variable: SnapshotDate <date>
```

## Running the reporting workflows

In a full pipeline, the YAML workflows in `inst/workflow/3_reporting`
build all the tables in one call to
[`workr::RunWorkflows()`](https://gilead-public.github.io/workr/reference/RunWorkflows.html),
from three inputs:

- `lWorkflows`: the metric workflows, whose `meta` sections describe
  each metric.
- `lAnalyzed`: the metric workflows’ output.
- `Mapped_STUDY`, `Mapped_SITE` and `Mapped_COUNTRY`: group metadata
  from gsm.mapping.

``` r

lReporting <- workr::RunWorkflows(
  workr::MakeWorkflowList(strPath = "workflow/3_reporting", strPackage = "gsm.reporting"),
  lData = c(
    lMapped,
    list(
      lAnalyzed = lAnalyzed,
      lWorkflows = lMetricWorkflows,
      Reporting_Results_Longitudinal = dfPreviousResults,
      dSnapshotDate = as.Date("2025-04-01")
    )
  )
)
```

`Reporting_Results_Longitudinal` (results from earlier snapshots) is
optional. Without it, the change columns are `NA`.

## Next steps

- [Reporting Data
  Model](https://gilead-public.github.io/gsm.reporting/dev/articles/DataReporting.md):
  builds each table step by step, runs the workflows, and lists the
  columns of every table.
- [Bounds](https://gilead-public.github.io/gsm.reporting/articles/Bounds.html):
  how
  [`MakeBounds()`](https://gilead-public.github.io/gsm.reporting/dev/reference/MakeBounds.md)
  computes threshold lines for each analysis type.
- The [gsm.kri](https://gilead-public.github.io/gsm.kri/) reports and
  charts read these tables.

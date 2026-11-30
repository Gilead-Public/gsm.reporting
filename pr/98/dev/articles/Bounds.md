# Bounds

The scatter plots in gsm.kri reports show each site’s metric value
against its denominator, with lines where a site’s flag would change.
Those lines come from `Reporting_Bounds`, which
[`MakeBounds()`](https://gilead-public.github.io/gsm.reporting/dev/reference/MakeBounds.md)
builds. This article explains what the bounds are, how they are computed
for each analysis type, and which metrics get none.

``` r

library(gsm.reporting)
library(dplyr)
```

## What bounds are

For one metric at one snapshot, the bounds are the **predicted metric
value at each threshold across the range of denominators**. A site that
sits exactly on a bound has a score equal to that threshold.

[`MakeBounds()`](https://gilead-public.github.io/gsm.reporting/dev/reference/MakeBounds.md)
runs once per metric in `dfResults` and stacks the output:

``` r

dfResults <- gsm.core::reportingResults |>
  filter(SnapshotDate == max(SnapshotDate))
dfMetrics <- gsm.core::reportingMetrics

dfBounds <- MakeBounds(dfResults = dfResults, dfMetrics = dfMetrics)
#> Warning: Warning: Failed to parse strThreshold ('NA') to a numeric
#> vector.
dfBounds |>
  filter(MetricID == "Analysis_kri0001") |>
  head()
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

| Column | Meaning |
|----|----|
| `Threshold` | The score the line represents. `0` is the expected value. |
| `Denominator` | A point on the denominator grid. |
| `LogDenominator` | `log(Denominator)`. |
| `Metric` | The predicted metric value at that threshold and denominator. |
| `Numerator` | `Metric * Denominator`. |
| `MetricID`, `StudyID`, `SnapshotDate` | Copied from the inputs. |

Plotted against the observed results, each threshold is one line:

``` r

dfSite <- filter(dfResults, MetricID == "Analysis_kri0001")
dfLines <- filter(dfBounds, MetricID == "Analysis_kri0001")

plot(
  dfSite$Denominator, dfSite$Metric,
  pch = 19, col = "grey50",
  xlab = "Denominator (days on study)", ylab = "Metric (AE rate)"
)
for (t in unique(dfLines$Threshold)) {
  line <- filter(dfLines, Threshold == t)
  lines(line$Denominator, line$Metric, lty = ifelse(t == 0, 1, 2))
}
```

![](Bounds_files/figure-html/plot-1.png)

## Inputs

- **`dfResults`**: results for **one snapshot and one study**, usually
  `Reporting_Results`. If `SnapshotDate` or `StudyID` has more than one
  value,
  [`MakeBounds()`](https://gilead-public.github.io/gsm.reporting/dev/reference/MakeBounds.md)
  warns and returns `NULL`. Run it once per snapshot. The reporting
  workflow does this automatically, because it runs once per snapshot.
- **`dfMetrics`**: metric metadata from
  [`MakeMetric()`](https://gilead-public.github.io/gsm.reporting/dev/reference/MakeMetric.md).
  [`MakeBounds()`](https://gilead-public.github.io/gsm.reporting/dev/reference/MakeBounds.md)
  uses two columns: `Threshold` and `AnalysisType`. A `MetricID` in
  `dfResults` that isn’t in `dfMetrics` is skipped with a warning.

`Threshold` is the comma-separated string from the metric workflow’s
`meta`, such as `"-2,-1,2,3"`, parsed with
[`gsm.core::ParseThreshold()`](https://gilead-public.github.io/gsm.core/reference/ParseThreshold.html).
A `0` threshold is always added, so every metric gets an expected-value
line.

## How bounds are computed

The denominator grid runs from just below the smallest observed
denominator to just above the largest, in 250 steps (on the log scale
for Poisson). Points with no meaningful prediction, such as a negative
numerator, are dropped.

The calculation depends on the metric’s `AnalysisType`:

| `AnalysisType` | Method | Function |
|----|----|----|
| `binary` (or missing) | Normal approximation for a proportion | `gsm.core::Analyze_NormalApprox_PredictBounds(strType = "binary")` |
| `rate` | Normal approximation for a rate | `gsm.core::Analyze_NormalApprox_PredictBounds(strType = "rate")` |
| `poisson` | Poisson regression | [`gsm.core::Analyze_Poisson_PredictBounds()`](https://gilead-public.github.io/gsm.core/reference/Analyze_Poisson_PredictBounds.html) |
| `identity` | None: no bounds |  |

### Normal approximation (`binary` and `rate`)

Let $`\mu = \sum \text{Numerator} / \sum \text{Denominator}`$ be the
overall proportion or rate across all groups, $`n`$ a denominator and
$`t`$ a threshold. The overdispersion factor $`\phi`$ is the mean
squared z-score of the observed groups, so the bounds widen when groups
vary more than the model expects.

For `binary` metrics:

``` math
\text{Metric} = \mu + t\sqrt{\frac{\phi\,\mu(1-\mu)}{n}}
```

For `rate` metrics:

``` math
\text{Metric} = \mu + t\sqrt{\frac{\phi\,\mu}{n}}
```

These invert the adjusted z-score that
[`gsm.core::Analyze_NormalApprox()`](https://gilead-public.github.io/gsm.core/reference/Analyze_NormalApprox.html)
assigns, with the same $`\mu`$ and $`\phi`$, so a group’s score equals
$`t`$ exactly on the line.

### Poisson

For `poisson` metrics, a Poisson GLM of `Numerator` with offset
`log(Denominator)` gives the expected count, and each bound is the count
whose residual equals the threshold (solved with the Lambert W function
from the lamW package).

## Metrics without bounds

- **Identity metrics** (`AnalysisType: identity`), such as `srs0001` and
  the repeat-measure metrics `kri0020a`–`f`, report a value without a
  model, so they get no bounds.
- **Unparseable thresholds.** If `Threshold` is a string that can’t be
  parsed,
  [`ParseThreshold()`](https://gilead-public.github.io/gsm.core/reference/ParseThreshold.html)
  warns and the default thresholds are used (`-3,-2,2,3` for the normal
  approximation, `-5,5` for Poisson).
- **Missing thresholds.** A non-identity metric with no `Threshold` (for
  example, a comparative metric that is never flagged) currently stops
  [`MakeBounds()`](https://gilead-public.github.io/gsm.reporting/dev/reference/MakeBounds.md)
  with an error for the whole study. Gilead-Public/gsm.reporting#95
  changes this so that the metric is skipped and every other metric
  still gets bounds.

Metrics without bounds still appear in `Reporting_Results`. Their charts
are drawn without threshold lines.

## In the reporting workflow

`inst/workflow/3_reporting/Bounds.yaml` calls
[`MakeBounds()`](https://gilead-public.github.io/gsm.reporting/dev/reference/MakeBounds.md)
with `Reporting_Results` and `Reporting_Metrics`, after the Results and
Metrics workflows have run. See the [Reporting Data
Model](https://gilead-public.github.io/gsm.reporting/dev/articles/DataReporting.md)
article for the full sequence.

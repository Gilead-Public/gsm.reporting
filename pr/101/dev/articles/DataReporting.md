# Reporting Data Model

``` r

library(gsm.reporting)
library(dplyr)
```

## Introduction

The `{gsm}` suite of packages monitors clinical trials with Key Risk
Indicators (KRIs).
[gsm.reporting](https://gilead-public.github.io/gsm.reporting/) sits
between analysis and reporting: it takes the output of metric workflows
and produces the tables of the reporting data model.

![](data_model_detailed.png)

| Table | Function | Contents |
|----|----|----|
| `Reporting_Groups` | [`dplyr::bind_rows()`](https://dplyr.tidyverse.org/reference/bind_rows.html) | Long-format metadata for each study, site, and country |
| `Reporting_Metrics` | [`MakeMetric()`](https://gilead-public.github.io/gsm.reporting/dev/reference/MakeMetric.md) | One row of metadata per metric |
| `Reporting_Results` | [`BindResults()`](https://gilead-public.github.io/gsm.reporting/dev/reference/BindResults.md), [`CalculateChange()`](https://gilead-public.github.io/gsm.reporting/dev/reference/CalculateChange.md), [`FilterByLatestSnapshotDate()`](https://gilead-public.github.io/gsm.reporting/dev/reference/FilterByLatestSnapshotDate.md) | Stacked results for every metric and group |
| `Reporting_Bounds` | [`MakeBounds()`](https://gilead-public.github.io/gsm.reporting/dev/reference/MakeBounds.md) | Predicted bounds used to draw flag thresholds in charts |
| `Reporting_Distributions` | [`BindResults()`](https://gilead-public.github.io/gsm.reporting/dev/reference/BindResults.md) | Stacked category breakdowns of each metric’s numerator and denominator, for metrics that define them |

Each table has a YAML workflow in `inst/workflow/3_reporting`. This
vignette builds each table step by step and then runs the workflows. The
inputs are sample data from
[gsm.core](https://gilead-public.github.io/gsm.core) and mapped data
from [gsm.mapping](https://github.com/Gilead-Public/gsm.mapping).

For the full pipeline, from metric calculation through charts and HTML
reports, see the [gsm.kri](https://github.com/Gilead-Public/gsm.kri)
documentation.

## Inputs

The reporting workflows need three inputs:

- `lWorkflows`: metric workflows, whose `meta` sections describe each
  metric.
- `lAnalyzed`: analysis output, with one element per metric containing
  an `Analysis_Summary` data frame.
- `Mapped_STUDY`, `Mapped_SITE`, `Mapped_COUNTRY`: group metadata from
  [gsm.mapping](https://github.com/Gilead-Public/gsm.mapping).

In practice, `lWorkflows` and `lAnalyzed` come from metric workflows
such as those in [gsm.kri](https://github.com/Gilead-Public/gsm.kri).
Here they are reconstructed from
[gsm.core](https://gilead-public.github.io/gsm.core) sample data, so the
vignette depends on no metric package.

``` r

lWorkflows <- gsm.core::reportingMetrics |>
  select(-MetricID) |>
  split(~ID) |>
  purrr::map(\(meta) list(meta = as.list(meta)))

dfLatest <- gsm.core::reportingResults |>
  filter(SnapshotDate == max(SnapshotDate))

lAnalyzed <- dfLatest |>
  select(GroupID, GroupLevel, Numerator, Denominator, Metric, Score, Flag, MetricID) |>
  split(~MetricID) |>
  purrr::map(\(df) list(Analysis_Summary = select(df, -MetricID)))

names(lAnalyzed)
#>  [1] "Analysis_kri0001"   "Analysis_kri0002"   "Analysis_kri0003"  
#>  [4] "Analysis_kri0004"   "Analysis_kri0005"   "Analysis_kri0006"  
#>  [7] "Analysis_kri0007"   "Analysis_kri0007-2" "Analysis_kri0008"  
#> [10] "Analysis_kri0009"   "Analysis_kri0010"   "Analysis_kri0011"  
#> [13] "Analysis_kri0012"   "Analysis_kri0013"   "Analysis_kri0014"  
#> [16] "Analysis_kri0015"   "Analysis_kri0019"   "Analysis_kri0020a" 
#> [19] "Analysis_kri0020b"  "Analysis_kri0020c"  "Analysis_kri0020d" 
#> [22] "Analysis_kri0020e"  "Analysis_kri0020f"  "Analysis_srs0001"
```

Group metadata comes from the
[gsm.mapping](https://github.com/Gilead-Public/gsm.mapping) workflows:

``` r

mappings_wf <- workr::MakeWorkflowList(
  strPath = "workflow/1_mappings",
  strPackage = "gsm.mapping"
)
# These domains are not present in gsm.core::lSource
mappings_wf <- mappings_wf[
  setdiff(names(mappings_wf), c("AntiCancer", "Baseline", "Consents"))
]
lRaw <- gsm.mapping::Ingest(
  gsm.core::lSource,
  gsm.mapping::CombineSpecs(mappings_wf)
)
mapped <- workr::RunWorkflows(mappings_wf, lRaw)
```

## Step by step

### Groups

`Reporting_Groups` stacks the long-format study, site, and country
metadata. Each row is one `Param`/`Value` pair for a group.

``` r

dfGroups <- bind_rows(
  mapped$Mapped_STUDY,
  mapped$Mapped_SITE,
  mapped$Mapped_COUNTRY
)
dfGroups
#> # A tibble: 1,665 × 4
#>    GroupID        Param          Value            GroupLevel
#>    <chr>          <chr>          <chr>            <chr>     
#>  1 AA-AA-000-0000 studyid        AA-AA-000-0000   Study     
#>  2 AA-AA-000-0000 nickname       OAK-99           Study     
#>  3 AA-AA-000-0000 protocol_title Protocol Title L Study     
#>  4 AA-AA-000-0000 status         Active           Study     
#>  5 AA-AA-000-0000 num_plan_site  150              Study     
#>  6 AA-AA-000-0000 num_plan_subj  1000             Study     
#>  7 AA-AA-000-0000 act_fpfv       2012-02-11       Study     
#>  8 AA-AA-000-0000 est_fpfv       2012-02-22       Study     
#>  9 AA-AA-000-0000 est_lplv       2012-05-29       Study     
#> 10 AA-AA-000-0000 est_lpfv       2012-04-05       Study     
#> # ℹ 1,655 more rows
```

### Metrics

[`MakeMetric()`](https://gilead-public.github.io/gsm.reporting/dev/reference/MakeMetric.md)
collects the `meta` section of each workflow into one row per metric and
adds `MetricID` (`{Type}_{ID}`).

``` r

dfMetrics <- MakeMetric(lWorkflows)
dfMetrics |>
  select(MetricID, Abbreviation, Metric, Model, Threshold)
#> # A tibble: 24 × 5
#>    MetricID           Abbreviation Metric                        Model Threshold
#>    <chr>              <chr>        <chr>                         <chr> <chr>    
#>  1 Analysis_kri0001   AE           Adverse Event Rate            Norm… -2,-1,2,3
#>  2 Analysis_kri0002   SAE          Serious Adverse Event Rate    Norm… -2,-1,2,3
#>  3 Analysis_kri0003   PD           Non-Important Protocol Devia… Norm… -3,-2,2,3
#>  4 Analysis_kri0004   IPD          Important Protocol Deviation… Norm… -3,-2,2,3
#>  5 Analysis_kri0005   LB           Grade 3+ Lab Abnormality Rate Norm… 2,3      
#>  6 Analysis_kri0006   SDSC         Study Discontinuation Rate    Norm… 2,3      
#>  7 Analysis_kri0007   TDSC         Treatment Discontinuation Ra… Norm… 2,3      
#>  8 Analysis_kri0007-2 PTDC         Premature Treatment Disconti… Norm… 2,3      
#>  9 Analysis_kri0008   QRY          Query Rate                    Norm… 2,3      
#> 10 Analysis_kri0009   OQRY         Delayed Query Resolution Rate Norm… 2,3      
#> # ℹ 14 more rows
```

### Results

[`BindResults()`](https://gilead-public.github.io/gsm.reporting/dev/reference/BindResults.md)
stacks the `Analysis_Summary` of each metric. It adds `MetricID` from
the list names, along with the snapshot date and study ID.

``` r

dfResults <- BindResults(
  lAnalysis = lAnalyzed,
  strName = "Analysis_Summary",
  dSnapshotDate = max(dfLatest$SnapshotDate),
  strStudyID = unique(dfLatest$StudyID)
)
dfResults
#>      GroupID GroupLevel Numerator Denominator       Metric         Score Flag
#> 1      0X100       Site         4          54 7.407407e-02 -0.1894912555    0
#> 2     0X1190       Site         2          32 6.250000e-02 -0.3068615036    0
#> 3     0X1284       Site        45         545 8.256881e-02 -0.1143638747    0
#> 4     0X1347       Site        29         414 7.004831e-02 -0.7260912764    0
#> 5     0X1437       Site        54         605 8.925620e-02  0.2839646054    0
#> 6     0X1496       Site         1          28 3.571429e-02            NA   NA
#> 7     0X1629       Site         3          64 4.687500e-02 -0.7413299635    0
#> 8     0X1675       Site        25         265 9.433962e-02  0.3914148858    0
#> 9     0X1691       Site         2          38 5.263158e-02 -0.4839768005    0
#> 10    0X1781       Site         2          22 9.090909e-02            NA   NA
#> 11    0X1799       Site         2           4 5.000000e-01            NA   NA
#> 12    0X1803       Site         9          49 1.836735e-01  1.7059507633    0
#> 13    0X1823       Site         4          80 5.000000e-02 -0.7601038046    0
#> 14    0X1907       Site         0          20 0.000000e+00            NA   NA
#> 15    0X1946       Site         4          49 8.163265e-02 -0.0504050270    0
#> 16    0X2137       Site         3          25 1.200000e-01            NA   NA
#> 17    0X2164       Site         1          28 3.571429e-02            NA   NA
#> 18    0X2330       Site         3          32 9.375000e-02  0.1278143777    0
#> 19    0X2353       Site         3          18 1.666667e-01            NA   NA
#> 20    0X2373       Site         6          23 2.608696e-01            NA   NA
#> 21    0X2477       Site        28         308 9.090909e-02  0.2739385462    0
#> 22    0X2479       Site         5          62 8.064516e-02 -0.0758177178    0
#> 23    0X2483       Site         2          11 1.818182e-01            NA   NA
#> 24    0X2516       Site        65         702 9.259259e-02  0.5232462328    0
#> 25    0X2628       Site        64         672 9.523810e-02  0.6805731145    0
#> 26    0X2689       Site         0           5 0.000000e+00            NA   NA
#> 27    0X2775       Site        34         416 8.173077e-02 -0.1419456991    0
#> 28    0X2801       Site        32         426 7.511737e-02 -0.4792787875    0
#> 29    0X2807       Site         6         141 4.255319e-02 -1.2265379870   -1
#> 30    0X2811       Site         3          45 6.666667e-02 -0.2951646877    0
#> 31    0X3017       Site        81         658 1.231003e-01  2.4308400172    1
#> 32    0X3315       Site        14         229 6.113537e-02 -0.8716680449    0
#> 33     0X347       Site        11         164 6.707317e-02 -0.5506815121    0
#> 34    0X3497       Site         1          45 2.222222e-02 -1.0282664631   -1
#> 35    0X3560       Site        23         306 7.516340e-02 -0.4042241300    0
#> 36    0X3599       Site        45         643 6.998445e-02 -0.9088733928    0
#> 37    0X3606       Site         6           9 6.666667e-01            NA   NA
#> 38    0X3651       Site        10          96 1.041667e-01  0.4723412332    0
#> 39    0X3685       Site         4         136 2.941176e-02 -1.5814306750   -1
#> 40    0X3706       Site         1          44 2.272727e-02 -1.0085394731   -1
#> 41    0X3816       Site         6          65 9.230769e-02  0.1535708180    0
#> 42    0X3849       Site         5          12 4.166667e-01            NA   NA
#> 43    0X3869       Site        48         540 8.888889e-02  0.2472890508    0
#> 44    0X3912       Site         1          15 6.666667e-02            NA   NA
#> 45    0X3931       Site        37         355 1.042254e-01  0.9110295260    0
#> 46    0X3944       Site         8          81 9.876543e-02  0.3143433581    0
#> 47    0X3960       Site        11          55 2.000000e-01  2.1051066821    1
#> 48    0X4081       Site         6          91 6.593407e-02 -0.4369227017    0
#> 49    0X4119       Site         1          17 5.882353e-02            NA   NA
#> 50     0X412       Site        69         658 1.048632e-01  1.2805460774    0
#> 51    0X4126       Site        16         252 6.349206e-02 -0.8224039535    0
#> 52    0X4180       Site         9          94 9.574468e-02  0.2666158019    0
#> 53    0X4326       Site        16         178 8.988764e-02  0.1747418409    0
#> 54    0X4334       Site        33         399 8.270677e-02 -0.0910775714    0
#> 55    0X4349       Site        37         501 7.385230e-02 -0.5893860065    0
#> 56    0X4537       Site        26         218 1.192661e-01  1.2599706858    0
#> 57    0X4618       Site        44         461 9.544469e-02  0.5745972551    0
#> 58    0X4731       Site         5          82 6.097561e-02 -0.5251605666    0
#> 59    0X4903       Site        65         782 8.312020e-02 -0.0990768374    0
#> 60    0X4936       Site         2          49 4.081633e-02 -0.7529473431    0
#> 61    0X4982       Site         4          77 5.194805e-02 -0.7036830639    0
#> 62    0X5156       Site         3          29 1.034483e-01            NA   NA
#> 63    0X5157       Site         1          29 3.448276e-02            NA   NA
#> 64    0X5236       Site         1          25 4.000000e-02            NA   NA
#> 65    0X5551       Site        50         749 6.675567e-02 -1.1982114416   -1
#> 66    0X5565       Site        27         371 7.277628e-02 -0.5581486929    0
#> 67    0X5617       Site         5          45 1.111111e-01  0.4379370878    0
#> 68    0X5650       Site         2          42 4.761905e-02 -0.5886891515    0
#> 69     0X583       Site         4          52 7.692308e-02 -0.1354323371    0
#> 70    0X5873       Site        23         279 8.243728e-02 -0.0872284776    0
#> 71    0X5899       Site        17         247 6.882591e-02 -0.6080798153    0
#> 72    0X5900       Site        33         406 8.128079e-02 -0.1625237451    0
#> 73    0X5934       Site         0           8 0.000000e+00            NA   NA
#> 74    0X5988       Site         7          66 1.060606e-01  0.4294783402    0
#> 75    0X5993       Site        32         461 6.941432e-02 -0.7996703711    0
#> 76    0X6289       Site        64         666 9.609610e-02  0.7319739529    0
#> 77    0X6329       Site         7          26 2.692308e-01            NA   NA
#> 78    0X6353       Site         0          18 0.000000e+00            NA   NA
#> 79    0X6370       Site        20         253 7.905138e-02 -0.2154909066    0
#> 80    0X6457       Site         1          20 5.000000e-02            NA   NA
#> 81    0X6509       Site         4         109 3.669725e-02 -1.2287436991   -1
#> 82    0X6555       Site         3          40 7.500000e-02 -0.1486886271    0
#> 83    0X6577       Site         3          33 9.090909e-02  0.0896674374    0
#> 84    0X6634       Site         2          19 1.052632e-01            NA   NA
#> 85    0X6662       Site         1          21 4.761905e-02            NA   NA
#> 86    0X6711       Site        46         549 8.378871e-02 -0.0444997215    0
#> 87    0X6717       Site         7          28 2.500000e-01            NA   NA
#> 88    0X6725       Site         3           5 6.000000e-01            NA   NA
#> 89    0X6747       Site        42         502 8.366534e-02 -0.0493489495    0
#> 90    0X6786       Site         2          32 6.250000e-02 -0.3068615036    0
#> 91    0X6811       Site         4          41 9.756098e-02  0.2046784532    0
#> 92    0X6847       Site        26         441 5.895692e-02 -1.3221189412   -1
#> 93    0X6907       Site        25         354 7.062147e-02 -0.6449009347    0
#> 94    0X7039       Site         3          27 1.111111e-01            NA   NA
#> 95    0X7044       Site        21         197 1.065990e-01  0.7605781241    0
#> 96    0X7081       Site        52         603 8.623549e-02  0.1011018835    0
#> 97     0X712       Site         1          25 4.000000e-02            NA   NA
#> 98    0X7203       Site        15         136 1.102941e-01  0.7379058294    0
#> 99    0X7219       Site         3          35 8.571429e-02  0.0167756397    0
#> 100   0X7225       Site        32         445 7.191011e-02 -0.6562124834    0
#> 101   0X7261       Site        22         332 6.626506e-02 -0.8197215201    0
#> 102    0X728       Site        11          90 1.222222e-01  0.8785271873    0
#> 103   0X7281       Site         9          93 9.677419e-02  0.2896064228    0
#> 104   0X7507       Site        15         131 1.145038e-01  0.8426895075    0
#> 105   0X7589       Site         4          22 1.818182e-01            NA   NA
#> 106   0X7633       Site        25         271 9.225092e-02  0.3112735982    0
#> 107   0X7654       Site         8         109 7.339450e-02 -0.2866648035    0
#> 108   0X7680       Site        26         338 7.692308e-02 -0.3452860648    0
#> 109    0X775       Site         1           5 2.000000e-01            NA   NA
#> 110   0X7759       Site         6          96 6.250000e-02 -0.5314997152    0
#> 111   0X7772       Site        20         381 5.249344e-02 -1.5391116427   -1
#> 112   0X7835       Site        10          70 1.428571e-01  1.1993024829    0
#> 113   0X7847       Site         4          28 1.428571e-01            NA   NA
#> 114   0X7893       Site        58         604 9.602649e-02  0.6928645918    0
#> 115   0X7942       Site         2          34 5.882353e-02 -0.3690177913    0
#> 116   0X8026       Site         6          41 1.463415e-01  0.9727091880    0
#> 117   0X8090       Site        42         465 9.032258e-02  0.3054936403    0
#> 118   0X8109       Site         8         140 5.714286e-02 -0.7977079992    0
#> 119   0X8116       Site        21         359 5.849582e-02 -1.2143668098   -1
#> 120   0X8275       Site         2          30 6.666667e-02 -0.2410009583    0
#> 121   0X8279       Site         3          20 1.500000e-01            NA   NA
#> 122    0X838       Site        21         324 6.481481e-02 -0.8739732377    0
#> 123   0X8506       Site        14         140 1.000000e-01  0.4491809188    0
#> 124   0X8581       Site         4          22 1.818182e-01            NA   NA
#> 125   0X8676       Site         5          15 3.333333e-01            NA   NA
#> 126   0X8746       Site         6          23 2.608696e-01            NA   NA
#> 127   0X8868       Site        21         258 8.139535e-02 -0.1250331683    0
#> 128   0X8881       Site        10         131 7.633588e-02 -0.2314851178    0
#> 129   0X9034       Site         1          20 5.000000e-02            NA   NA
#> 130   0X9152       Site         2           9 2.222222e-01            NA   NA
#> 131   0X9166       Site        37         472 7.838983e-02 -0.3296742726    0
#> 132   0X9252       Site        46         536 8.582090e-02  0.0717179428    0
#> 133   0X9289       Site         8          28 2.857143e-01            NA   NA
#> 134    0X933       Site        10         199 5.025126e-02 -1.1901059679   -1
#> 135   0X9377       Site        39         316 1.234177e-01  1.6984363175    0
#> 136   0X9392       Site        29         408 7.107843e-02 -0.6696471471    0
#> 137   0X9451       Site         2          39 5.128205e-02 -0.5110266586    0
#> 138   0X9490       Site        74         783 9.450830e-02  0.6844203867    0
#> 139   0X9587       Site         4          84 4.761905e-02 -0.8325321820    0
#> 140   0X9626       Site        14         155 9.032258e-02  0.1763768354    0
#> 141   0X9817       Site         1           5 2.000000e-01            NA   NA
#> 142   0X9890       Site         3          50 6.000000e-02 -0.4270444677    0
#> 143   0X9942       Site         4          20 2.000000e-01            NA   NA
#> 144    0X100       Site         0          54 0.000000e+00 -0.7116187123    0
#> 145   0X1190       Site         0          32 0.000000e+00 -0.5478043401    0
#> 146   0X1284       Site        12         545 2.201835e-02  1.6569469873    0
#> 147   0X1347       Site         4         414 9.661836e-03 -0.4720599082    0
#> 148   0X1437       Site         8         605 1.322314e-02  0.0969684991    0
#> 149   0X1496       Site         1          28 3.571429e-02            NA   NA
#> 150   0X1629       Site         0          64 0.000000e+00 -0.7747123273    0
#> 151   0X1675       Site         6         265 2.264151e-02  1.2327183741    0
#> 152   0X1691       Site         0          38 0.000000e+00 -0.5969559399    0
#> 153   0X1781       Site         0          22 0.000000e+00            NA   NA
#> 154   0X1799       Site         0           4 0.000000e+00            NA   NA
#> 155   0X1803       Site         1          49 2.040816e-02  0.4109254541    0
#> 156   0X1823       Site         0          80 0.000000e+00 -0.8661547135    0
#> 157   0X1907       Site         0          20 0.000000e+00            NA   NA
#> 158   0X1946       Site         0          49 0.000000e+00 -0.6778732864    0
#> 159   0X2137       Site         2          25 8.000000e-02            NA   NA
#> 160   0X2164       Site         0          28 0.000000e+00            NA   NA
#> 161   0X2330       Site         0          32 0.000000e+00 -0.5478043401    0
#> 162   0X2353       Site         0          18 0.000000e+00            NA   NA
#> 163   0X2373       Site         2          23 8.695652e-02            NA   NA
#> 164   0X2477       Site         6         308 1.948052e-02  0.9061645037    0
#> 165   0X2479       Site         0          62 0.000000e+00 -0.7625113707    0
#> 166   0X2483       Site         1          11 9.090909e-02            NA   NA
#> 167   0X2516       Site         6         702 8.547009e-03 -0.8398272236    0
#> 168   0X2628       Site         8         672 1.190476e-02 -0.1582807514    0
#> 169   0X2689       Site         0           5 0.000000e+00            NA   NA
#> 170   0X2775       Site         5         416 1.201923e-02 -0.1067403792    0
#> 171   0X2801       Site         3         426 7.042254e-03 -0.8909333855    0
#> 172   0X2807       Site         2         141 1.418440e-02  0.1338076321    0
#> 173   0X2811       Site         0          45 0.000000e+00 -0.6496160351    0
#> 174   0X3017       Site        14         658 2.127660e-02  1.6756201295    0
#> 175   0X3315       Site         3         229 1.310044e-02  0.0455061614    0
#> 176    0X347       Site         4         164 2.439024e-02  1.1404403133    0
#> 177   0X3497       Site         0          45 0.000000e+00 -0.6496160351    0
#> 178   0X3560       Site         1         306 3.267974e-03 -1.2582939993   -1
#> 179   0X3599       Site         6         643 9.331260e-03 -0.6521933274    0
#> 180   0X3606       Site         0           9 0.000000e+00            NA   NA
#> 181   0X3651       Site         0          96 0.000000e+00 -0.9488249497    0
#> 182   0X3685       Site         1         136 7.352941e-03 -0.4757815260    0
#> 183   0X3706       Site         0          44 0.000000e+00 -0.6423575276    0
#> 184   0X3816       Site         0          65 0.000000e+00 -0.7807413080    0
#> 185   0X3849       Site         1          12 8.333333e-02            NA   NA
#> 186   0X3869       Site         4         540 7.407407e-03 -0.9384117020    0
#> 187   0X3912       Site         1          15 6.666667e-02            NA   NA
#> 188   0X3931       Site         7         355 1.971831e-02  1.0069970793    0
#> 189   0X3944       Site         0          81 0.000000e+00 -0.8715513683    0
#> 190   0X3960       Site         2          55 3.636364e-02  1.3372127423    0
#> 191   0X4081       Site         2          91 2.197802e-02  0.6741341203    0
#> 192   0X4119       Site         0          17 0.000000e+00            NA   NA
#> 193    0X412       Site         9         658 1.367781e-02  0.1900173361    0
#> 194   0X4126       Site         2         252 7.936508e-03 -0.5770418851    0
#> 195   0X4180       Site         1          94 1.063830e-02 -0.1527822285    0
#> 196   0X4326       Site         0         178 0.000000e+00 -1.2919939522   -1
#> 197   0X4334       Site         6         399 1.503759e-02  0.3549824945    0
#> 198   0X4349       Site         3         501 5.988024e-03 -1.1460283424   -1
#> 199   0X4537       Site         6         218 2.752294e-02  1.6673844366    0
#> 200   0X4618       Site         9         461 1.952278e-02  1.1155336299    0
#> 201   0X4731       Site         0          82 0.000000e+00 -0.8769148119    0
#> 202   0X4903       Site        10         782 1.278772e-02  0.0174430428    0
#> 203   0X4936       Site         1          49 2.040816e-02  0.4109254541    0
#> 204   0X4982       Site         1          77 1.298701e-02  0.0188017894    0
#> 205   0X5156       Site         0          29 0.000000e+00            NA   NA
#> 206   0X5157       Site         0          29 0.000000e+00            NA   NA
#> 207   0X5236       Site         0          25 0.000000e+00            NA   NA
#> 208   0X5551       Site        12         749 1.602136e-02  0.6915648331    0
#> 209   0X5565       Site         1         371 2.695418e-03 -1.4695583583   -1
#> 210   0X5617       Site         0          45 0.000000e+00 -0.6496160351    0
#> 211   0X5650       Site         0          42 0.000000e+00 -0.6275887137    0
#> 212    0X583       Site         0          52 0.000000e+00 -0.6983162550    0
#> 213   0X5873       Site         1         279 3.584229e-03 -1.1612381541   -1
#> 214   0X5899       Site         1         247 4.048583e-03 -1.0369947591   -1
#> 215   0X5900       Site         4         406 9.852217e-03 -0.4382397299    0
#> 216   0X5934       Site         0           8 0.000000e+00            NA   NA
#> 217   0X5988       Site         0          66 0.000000e+00 -0.7867240875    0
#> 218   0X5993       Site         7         461 1.518438e-02  0.4055878487    0
#> 219   0X6289       Site        11         666 1.651652e-02  0.7495144691    0
#> 220   0X6329       Site         0          26 0.000000e+00            NA   NA
#> 221   0X6353       Site         0          18 0.000000e+00            NA   NA
#> 222   0X6370       Site         4         253 1.581028e-02  0.3763420892    0
#> 223   0X6457       Site         0          20 0.000000e+00            NA   NA
#> 224   0X6509       Site         0         109 0.000000e+00 -1.0110292692   -1
#> 225   0X6555       Site         1          40 2.500000e-02  0.5926155053    0
#> 226   0X6577       Site         2          33 6.060606e-02  2.0971995185    1
#> 227   0X6634       Site         0          19 0.000000e+00            NA   NA
#> 228   0X6662       Site         0          21 0.000000e+00            NA   NA
#> 229   0X6711       Site         5         549 9.107468e-03 -0.6426033384    0
#> 230   0X6717       Site         0          28 0.000000e+00            NA   NA
#> 231   0X6725       Site         0           5 0.000000e+00            NA   NA
#> 232   0X6747       Site         5         502 9.960159e-03 -0.4688719246    0
#> 233   0X6786       Site         0          32 0.000000e+00 -0.5478043401    0
#> 234   0X6811       Site         0          41 0.000000e+00 -0.6200724100    0
#> 235   0X6847       Site         4         441 9.070295e-03 -0.5818882053    0
#> 236   0X6907       Site         2         354 5.649718e-03 -1.0118496799   -1
#> 237   0X7039       Site         1          27 3.703704e-02            NA   NA
#> 238   0X7044       Site         4         197 2.030457e-02  0.8128628423    0
#> 239   0X7081       Site         6         603 9.950249e-03 -0.5157340160    0
#> 240    0X712       Site         1          25 4.000000e-02            NA   NA
#> 241   0X7203       Site         4         136 2.941176e-02  1.4848566307    0
#> 242   0X7219       Site         0          35 0.000000e+00 -0.5729074922    0
#> 243   0X7225       Site         6         445 1.348315e-02  0.1249666273    0
#> 244   0X7261       Site         1         332 3.012048e-03 -1.3462021422   -1
#> 245    0X728       Site         3          90 3.333333e-02  1.4914629462    0
#> 246   0X7281       Site         1          93 1.075269e-02 -0.1435597012    0
#> 247   0X7507       Site         4         131 3.053435e-02  1.5552325701    0
#> 248   0X7589       Site         1          22 4.545455e-02            NA   NA
#> 249   0X7633       Site         4         271 1.476015e-02  0.2577429617    0
#> 250   0X7654       Site         2         109 1.834862e-02  0.4490028049    0
#> 251   0X7680       Site         5         338 1.479290e-02  0.2924354366    0
#> 252    0X775       Site         0           5 0.000000e+00            NA   NA
#> 253   0X7759       Site         0          96 0.000000e+00 -0.9488249497    0
#> 254   0X7772       Site         2         381 5.249344e-03 -1.1092907803   -1
#> 255   0X7835       Site         1          70 1.428571e-02  0.1007408377    0
#> 256   0X7847       Site         0          28 0.000000e+00            NA   NA
#> 257   0X7893       Site         8         604 1.324503e-02  0.1009890625    0
#> 258   0X7942       Site         0          34 0.000000e+00 -0.5646637891    0
#> 259   0X8026       Site         1          41 2.439024e-02  0.5702201567    0
#> 260   0X8090       Site         8         465 1.720430e-02  0.7393192330    0
#> 261   0X8109       Site         2         140 1.428571e-02  0.1424690589    0
#> 262   0X8116       Site         2         359 5.571031e-03 -1.0303335115   -1
#> 263   0X8275       Site         0          30 0.000000e+00 -0.5304092716    0
#> 264   0X8279       Site         0          20 0.000000e+00            NA   NA
#> 265    0X838       Site         7         324 2.160494e-02  1.2208493903    0
#> 266   0X8506       Site         4         140 2.857143e-02  1.4307531022    0
#> 267   0X8581       Site         2          22 9.090909e-02            NA   NA
#> 268   0X8676       Site         0          15 0.000000e+00            NA   NA
#> 269   0X8746       Site         3          23 1.304348e-01            NA   NA
#> 270   0X8868       Site         2         258 7.751938e-03 -0.6064662371    0
#> 271   0X8881       Site         5         131 3.816794e-02  2.2211340837    1
#> 272   0X9034       Site         1          20 5.000000e-02            NA   NA
#> 273   0X9152       Site         0           9 0.000000e+00            NA   NA
#> 274   0X9166       Site         3         472 6.355932e-03 -1.0514459802   -1
#> 275   0X9252       Site         7         536 1.305970e-02  0.0624323046    0
#> 276   0X9289       Site         1          28 3.571429e-02            NA   NA
#> 277    0X933       Site         1         199 5.025126e-03 -0.8258025085    0
#> 278   0X9377       Site         8         316 2.531646e-02  1.7085355648    0
#> 279   0X9392       Site         3         408 7.352941e-03 -0.8240777764    0
#> 280   0X9451       Site         0          39 0.000000e+00 -0.6047596167    0
#> 281   0X9490       Site         9         783 1.149425e-02 -0.2584022924    0
#> 282   0X9587       Site         2          84 2.380952e-02  0.7756230778    0
#> 283   0X9626       Site         4         155 2.580645e-02  1.2430874056    0
#> 284   0X9817       Site         0           5 0.000000e+00            NA   NA
#> 285   0X9890       Site         1          50 2.000000e-02  0.3931003367    0
#> 286   0X9942       Site         0          20 0.000000e+00            NA   NA
#> 287    0X100       Site         2          54 3.703704e-02 -0.1147505808    0
#> 288   0X1190       Site         3          32 9.375000e-02  1.1948521638    0
#> 289   0X1284       Site        32         545 5.871560e-02  1.6596877121    0
#> 290   0X1347       Site        13         414 3.140097e-02 -0.7764094468    0
#> 291   0X1437       Site        25         605 4.132231e-02  0.0374966226    0
#> 292   0X1496       Site         1          28 3.571429e-02            NA   NA
#> 293   0X1629       Site         1          64 1.562500e-02 -0.8100667269    0
#> 294   0X1675       Site         7         265 2.641509e-02 -0.9458104870    0
#> 295   0X1691       Site         1          38 2.631579e-02 -0.3606050943    0
#> 296   0X1781       Site         1          22 4.545455e-02            NA   NA
#> 297   0X1799       Site         0           4 0.000000e+00            NA   NA
#> 298   0X1803       Site         1          49 2.040816e-02 -0.5748882328    0
#> 299   0X1823       Site         0          80 0.000000e+00 -1.4646639911    0
#> 300   0X1907       Site         2          20 1.000000e-01            NA   NA
#> 301   0X1946       Site         2          49 4.081633e-02 -0.0034955786    0
#> 302   0X2137       Site         2          25 8.000000e-02            NA   NA
#> 303   0X2164       Site         0          28 0.000000e+00            NA   NA
#> 304   0X2330       Site         0          32 0.000000e+00 -0.9263348438    0
#> 305   0X2353       Site         1          18 5.555556e-02            NA   NA
#> 306   0X2373       Site         1          23 4.347826e-02            NA   NA
#> 307   0X2477       Site         5         308 1.623377e-02 -1.7343441400    0
#> 308   0X2479       Site         3          62 4.838710e-02  0.2345021998    0
#> 309   0X2483       Site         1          11 9.090909e-02            NA   NA
#> 310   0X2516       Site        35         702 4.985755e-02  0.9449079345    0
#> 311   0X2628       Site        27         672 4.017857e-02 -0.0790709582    0
#> 312   0X2689       Site         1           5 2.000000e-01            NA   NA
#> 313   0X2775       Site        12         416 2.884615e-02 -0.9867020788    0
#> 314   0X2801       Site        21         426 4.929577e-02  0.6897044995    0
#> 315   0X2807       Site         4         141 2.836879e-02 -0.5971175314    0
#> 316   0X2811       Site         0          45 0.000000e+00 -1.0984979933    0
#> 317   0X3017       Site        25         658 3.799392e-02 -0.3023872157    0
#> 318   0X3315       Site        18         229 7.860262e-02  2.2795409435    1
#> 319    0X347       Site        15         164 9.146341e-02  2.5878386723    1
#> 320   0X3497       Site         2          45 4.444444e-02  0.0939966354    0
#> 321   0X3560       Site         8         306 2.614379e-02 -1.0353290448    0
#> 322   0X3599       Site        29         643 4.510109e-02  0.4219124503    0
#> 323   0X3606       Site         2           9 2.222222e-01            NA   NA
#> 324   0X3651       Site         7          96 7.291667e-02  1.2530993953    0
#> 325   0X3685       Site         6         136 4.411765e-02  0.1481654640    0
#> 326   0X3706       Site         1          44 2.272727e-02 -0.4832391015    0
#> 327   0X3816       Site         2          65 3.076923e-02 -0.3280147734    0
#> 328   0X3849       Site         2          12 1.666667e-01            NA   NA
#> 329   0X3869       Site         9         540 1.666667e-02 -2.2562127093   -1
#> 330   0X3912       Site         1          15 6.666667e-02            NA   NA
#> 331   0X3931       Site        13         355 3.661972e-02 -0.3256695709    0
#> 332   0X3944       Site         4          81 4.938272e-02  0.3038763234    0
#> 333   0X3960       Site         1          55 1.818182e-02 -0.6751092372    0
#> 334   0X4081       Site         3          91 3.296703e-02 -0.3042547982    0
#> 335   0X4119       Site         0          17 0.000000e+00            NA   NA
#> 336    0X412       Site        26         658 3.951368e-02 -0.1464607820    0
#> 337   0X4126       Site        10         252 3.968254e-02 -0.0799159349    0
#> 338   0X4180       Site         3          94 3.191489e-02 -0.3500302340    0
#> 339   0X4326       Site         6         178 3.370787e-02 -0.3859933746    0
#> 340   0X4334       Site        15         399 3.759398e-02 -0.2674235820    0
#> 341   0X4349       Site        20         501 3.992016e-02 -0.0914080490    0
#> 342   0X4537       Site        10         218 4.587156e-02  0.2911666376    0
#> 343   0X4618       Site        19         461 4.121475e-02  0.0234940609    0
#> 344   0X4731       Site         7          82 8.536585e-02  1.6090291041    0
#> 345   0X4903       Site        22         782 2.813299e-02 -1.4325956633    0
#> 346   0X4936       Site         1          49 2.040816e-02 -0.5748882328    0
#> 347   0X4982       Site         5          77 6.493506e-02  0.8421291316    0
#> 348   0X5156       Site         2          29 6.896552e-02            NA   NA
#> 349   0X5157       Site         4          29 1.379310e-01            NA   NA
#> 350   0X5236       Site         1          25 4.000000e-02            NA   NA
#> 351   0X5551       Site        36         749 4.806409e-02  0.7797062154    0
#> 352   0X5565       Site         8         371 2.156334e-02 -1.4928799394    0
#> 353   0X5617       Site         2          45 4.444444e-02  0.0939966354    0
#> 354   0X5650       Site         5          42 1.190476e-01  2.0246231387    1
#> 355    0X583       Site         2          52 3.846154e-02 -0.0715192003    0
#> 356   0X5873       Site        17         279 6.093190e-02  1.3355596805    0
#> 357   0X5899       Site        14         247 5.668016e-02  0.9893681013    0
#> 358   0X5900       Site        14         406 3.448276e-02 -0.5205013370    0
#> 359   0X5934       Site         0           8 0.000000e+00            NA   NA
#> 360   0X5988       Site         6          66 9.090909e-02  1.6236629615    0
#> 361   0X5993       Site        22         461 4.772234e-02  0.5823546508    0
#> 362   0X6289       Site        25         666 3.753754e-02 -0.3513284261    0
#> 363   0X6329       Site         3          26 1.153846e-01            NA   NA
#> 364   0X6353       Site         0          18 0.000000e+00            NA   NA
#> 365   0X6370       Site         7         253 2.766798e-02 -0.8444391097    0
#> 366   0X6457       Site         1          20 5.000000e-02            NA   NA
#> 367   0X6509       Site         4         109 3.669725e-02 -0.1772205285    0
#> 368   0X6555       Site         0          40 0.000000e+00 -1.0356738403    0
#> 369   0X6577       Site         0          33 0.000000e+00 -0.9406974808    0
#> 370   0X6634       Site         3          19 1.578947e-01            NA   NA
#> 371   0X6662       Site         0          21 0.000000e+00            NA   NA
#> 372   0X6711       Site        25         549 4.553734e-02  0.4307391987    0
#> 373   0X6717       Site         1          28 3.571429e-02            NA   NA
#> 374   0X6725       Site         0           5 0.000000e+00            NA   NA
#> 375   0X6747       Site        26         502 5.179283e-02  0.9724794168    0
#> 376   0X6786       Site         1          32 3.125000e-02 -0.2192725079    0
#> 377   0X6811       Site         1          41 2.439024e-02 -0.4238840649    0
#> 378   0X6847       Site        17         441 3.854875e-02 -0.2009509538    0
#> 379   0X6907       Site        11         354 3.107345e-02 -0.7425942600    0
#> 380   0X7039       Site         3          27 1.111111e-01            NA   NA
#> 381   0X7044       Site         4         197 2.030457e-02 -1.1585215572    0
#> 382   0X7081       Site        30         603 4.975124e-02  0.8653077140    0
#> 383    0X712       Site         1          25 4.000000e-02            NA   NA
#> 384   0X7203       Site         6         136 4.411765e-02  0.1481654640    0
#> 385   0X7219       Site         0          35 0.000000e+00 -0.9687841687    0
#> 386   0X7225       Site         9         445 2.022472e-02 -1.7479467134    0
#> 387   0X7261       Site         7         332 2.108434e-02 -1.4471443450    0
#> 388    0X728       Site         3          90 3.333333e-02 -0.2886792026    0
#> 389   0X7281       Site         9          93 9.677419e-02  2.1536010970    1
#> 390   0X7507       Site         8         131 6.106870e-02  0.9214223304    0
#> 391   0X7589       Site         1          22 4.545455e-02            NA   NA
#> 392   0X7633       Site        10         271 3.690037e-02 -0.2660636203    0
#> 393   0X7654       Site         4         109 3.669725e-02 -0.1772205285    0
#> 394   0X7680       Site         6         338 1.775148e-02 -1.7052423914    0
#> 395    0X775       Site         2           5 4.000000e-01            NA   NA
#> 396   0X7759       Site         9          96 9.375000e-02  2.0695446552    1
#> 397   0X7772       Site        15         381 3.937008e-02 -0.1226587069    0
#> 398   0X7835       Site         5          70 7.142857e-02  1.0202392556    0
#> 399   0X7847       Site         1          28 3.571429e-02            NA   NA
#> 400   0X7893       Site        18         604 2.980132e-02 -1.0950415086    0
#> 401   0X7942       Site         2          34 5.882353e-02  0.4170583431    0
#> 402   0X8026       Site         2          41 4.878049e-02  0.2007717173    0
#> 403   0X8090       Site        16         465 3.440860e-02 -0.5634346201    0
#> 404   0X8109       Site         4         140 2.857143e-02 -0.5854065256    0
#> 405   0X8116       Site        17         359 4.735376e-02  0.4859739415    0
#> 406   0X8275       Site         2          30 6.666667e-02  0.5635818250    0
#> 407   0X8279       Site         0          20 0.000000e+00            NA   NA
#> 408    0X838       Site         9         324 2.777778e-02 -0.9477051339    0
#> 409   0X8506       Site         9         140 6.428571e-02  1.1047957392    0
#> 410   0X8581       Site         0          22 0.000000e+00            NA   NA
#> 411   0X8676       Site         2          15 1.333333e-01            NA   NA
#> 412   0X8746       Site         2          23 8.695652e-02            NA   NA
#> 413   0X8868       Site        10         258 3.875969e-02 -0.1401506399    0
#> 414   0X8881       Site         6         131 4.580153e-02  0.2225030186    0
#> 415   0X9034       Site         2          20 1.000000e-01            NA   NA
#> 416   0X9152       Site         0           9 0.000000e+00            NA   NA
#> 417   0X9166       Site        16         472 3.389831e-02 -0.6120028571    0
#> 418   0X9252       Site        27         536 5.037313e-02  0.8734075450    0
#> 419   0X9289       Site         1          28 3.571429e-02            NA   NA
#> 420    0X933       Site         9         199 4.522613e-02  0.2417716718    0
#> 421   0X9377       Site        17         316 5.379747e-02  0.9140963147    0
#> 422   0X9392       Site        17         408 4.166667e-02  0.0586130502    0
#> 423   0X9451       Site         2          39 5.128205e-02  0.2582987336    0
#> 424   0X9490       Site        33         783 4.214559e-02  0.1348002180    0
#> 425   0X9587       Site         6          84 7.142857e-02  1.1176161087    0
#> 426   0X9626       Site         7         155 4.516129e-02  0.2101467653    0
#> 427   0X9817       Site         1           5 2.000000e-01            NA   NA
#> 428   0X9890       Site         6          50 1.200000e-01  2.2359806573    1
#> 429   0X9942       Site         1          20 5.000000e-02            NA   NA
#> 430    0X100       Site         3          54 5.555556e-02  0.3390503105    0
#> 431   0X1190       Site         1          32 3.125000e-02 -0.2181790171    0
#> 432   0X1284       Site        27         545 4.954128e-02  0.5877962269    0
#> 433   0X1347       Site        22         414 5.314010e-02  0.7675033125    0
#> 434   0X1437       Site        22         605 3.636364e-02 -0.5103163532    0
#> 435   0X1496       Site         2          28 7.142857e-02            NA   NA
#> 436   0X1629       Site         1          64 1.562500e-02 -0.7441921934    0
#> 437   0X1675       Site        12         265 4.528302e-02  0.1682878699    0
#> 438   0X1691       Site         0          38 0.000000e+00 -0.9091221227    0
#> 439   0X1781       Site         1          22 4.545455e-02            NA   NA
#> 440   0X1799       Site         2           4 5.000000e-01            NA   NA
#> 441   0X1803       Site         3          49 6.122449e-02  0.4612708839    0
#> 442   0X1823       Site         2          80 2.500000e-02 -0.5397956561    0
#> 443   0X1907       Site         0          20 0.000000e+00            NA   NA
#> 444   0X1946       Site         4          49 8.163265e-02  0.9591457049    0
#> 445   0X2137       Site         4          25 1.600000e-01            NA   NA
#> 446   0X2164       Site         0          28 0.000000e+00            NA   NA
#> 447   0X2330       Site         2          32 6.250000e-02  0.3979096416    0
#> 448   0X2353       Site         1          18 5.555556e-02            NA   NA
#> 449   0X2373       Site         4          23 1.739130e-01            NA   NA
#> 450   0X2477       Site        13         308 4.220779e-02 -0.0066637745    0
#> 451   0X2479       Site         3          62 4.838710e-02  0.1665820168    0
#> 452   0X2483       Site         1          11 9.090909e-02            NA   NA
#> 453   0X2516       Site        45         702 6.410256e-02  2.0116883955    1
#> 454   0X2628       Site        28         672 4.166667e-02 -0.0587308899    0
#> 455   0X2689       Site         0           5 0.000000e+00            NA   NA
#> 456   0X2775       Site        15         416 3.605769e-02 -0.4449111336    0
#> 457   0X2801       Site        21         426 4.929577e-02  0.5020167730    0
#> 458   0X2807       Site         5         141 3.546099e-02 -0.2837152496    0
#> 459   0X2811       Site         1          45 2.222222e-02 -0.4697881888    0
#> 460   0X3017       Site        28         658 4.255319e-02  0.0211382671    0
#> 461   0X3315       Site         8         229 3.493450e-02 -0.3893358143    0
#> 462    0X347       Site         4         164 2.439024e-02 -0.8000840057    0
#> 463   0X3497       Site         2          45 4.444444e-02  0.0497433851    0
#> 464   0X3560       Site        11         306 3.594771e-02 -0.3882864078    0
#> 465   0X3599       Site        26         643 4.043546e-02 -0.1662562149    0
#> 466   0X3606       Site         0           9 0.000000e+00            NA   NA
#> 467   0X3651       Site         5          96 5.208333e-02  0.3335007631    0
#> 468   0X3685       Site         5         136 3.676471e-02 -0.2256523946    0
#> 469   0X3706       Site         1          44 2.272727e-02 -0.4528633901    0
#> 470   0X3816       Site         4          65 6.153846e-02  0.5400912185    0
#> 471   0X3849       Site         1          12 8.333333e-02            NA   NA
#> 472   0X3869       Site        20         540 3.703704e-02 -0.4275872474    0
#> 473   0X3912       Site         3          15 2.000000e-01            NA   NA
#> 474   0X3931       Site         9         355 2.535211e-02 -1.1139783659    0
#> 475   0X3944       Site         2          81 2.469136e-02 -0.5528398007    0
#> 476   0X3960       Site         3          55 5.454545e-02  0.3160678204    0
#> 477   0X4081       Site         6          91 6.593407e-02  0.7851806428    0
#> 478   0X4119       Site         8          17 4.705882e-01            NA   NA
#> 479    0X412       Site        30         658 4.559271e-02  0.2928668051    0
#> 480   0X4126       Site        10         252 3.968254e-02 -0.1457362581    0
#> 481   0X4180       Site         2          94 2.127660e-02 -0.7109366217    0
#> 482   0X4326       Site         7         178 3.932584e-02 -0.1390688963    0
#> 483   0X4334       Site        18         399 4.511278e-02  0.1946471331    0
#> 484   0X4349       Site        20         501 3.992016e-02 -0.1869517057    0
#> 485   0X4537       Site         7         218 3.211009e-02 -0.5252060098    0
#> 486   0X4618       Site        19         461 4.121475e-02 -0.0824606827    0
#> 487   0X4731       Site         3          82 3.658537e-02 -0.1808772921    0
#> 488   0X4903       Site        38         782 4.859335e-02  0.6117114458    0
#> 489   0X4936       Site         3          49 6.122449e-02  0.4612708839    0
#> 490   0X4982       Site         3          77 3.896104e-02 -0.1026235651    0
#> 491   0X5156       Site         0          29 0.000000e+00            NA   NA
#> 492   0X5157       Site         3          29 1.034483e-01            NA   NA
#> 493   0X5236       Site         1          25 4.000000e-02            NA   NA
#> 494   0X5551       Site        30         749 4.005340e-02 -0.2158780265    0
#> 495   0X5565       Site        16         371 4.312668e-02  0.0543700053    0
#> 496   0X5617       Site         1          45 2.222222e-02 -0.4697881888    0
#> 497   0X5650       Site         7          42 1.666667e-01  2.8085901907    1
#> 498    0X583       Site         1          52 1.923077e-02 -0.5801870830    0
#> 499   0X5873       Site        13         279 4.659498e-02  0.2490493706    0
#> 500   0X5899       Site        12         247 4.858300e-02  0.3432216428    0
#> 501   0X5900       Site        12         406 2.955665e-02 -0.8960557274    0
#> 502   0X5934       Site         1           8 1.250000e-01            NA   NA
#> 503   0X5988       Site         3          66 4.545455e-02  0.0888415029    0
#> 504   0X5993       Site        18         461 3.904555e-02 -0.2447790780    0
#> 505   0X6289       Site        31         666 4.654655e-02  0.3804307463    0
#> 506   0X6329       Site         4          26 1.538462e-01            NA   NA
#> 507   0X6353       Site         1          18 5.555556e-02            NA   NA
#> 508   0X6370       Site         1         253 3.952569e-03 -2.1266905614   -1
#> 509   0X6457       Site         1          20 5.000000e-02            NA   NA
#> 510   0X6509       Site         7         109 6.422018e-02  0.7969733652    0
#> 511   0X6555       Site         0          40 0.000000e+00 -0.9327396172    0
#> 512   0X6577       Site         0          33 0.000000e+00 -0.8472028297    0
#> 513   0X6634       Site         2          19 1.052632e-01            NA   NA
#> 514   0X6662       Site         2          21 9.523810e-02            NA   NA
#> 515   0X6711       Site        15         549 2.732240e-02 -1.2244235204    0
#> 516   0X6717       Site         3          28 1.071429e-01            NA   NA
#> 517   0X6725       Site         1           5 2.000000e-01            NA   NA
#> 518   0X6747       Site        22         502 4.382470e-02  0.1177496509    0
#> 519   0X6786       Site         0          32 0.000000e+00 -0.8342676758    0
#> 520   0X6811       Site         2          41 4.878049e-02  0.1442428833    0
#> 521   0X6847       Site        11         441 2.494331e-02 -1.2715197268    0
#> 522   0X6907       Site        15         354 4.237288e-02  0.0036811764    0
#> 523   0X7039       Site         0          27 0.000000e+00            NA   NA
#> 524   0X7044       Site         5         197 2.538071e-02 -0.8284436379    0
#> 525   0X7081       Site        28         603 4.643449e-02  0.3524009400    0
#> 526    0X712       Site         0          25 0.000000e+00            NA   NA
#> 527   0X7203       Site        10         136 7.352941e-02  1.2685820845    0
#> 528   0X7219       Site         3          35 8.571429e-02  0.8947822781    0
#> 529   0X7225       Site        17         445 3.820225e-02 -0.3024925870    0
#> 530   0X7261       Site        17         332 5.120482e-02  0.5644104721    0
#> 531    0X728       Site         2          90 2.222222e-02 -0.6643808280    0
#> 532   0X7281       Site         4          93 4.301075e-02  0.0233252220    0
#> 533   0X7507       Site        12         131 9.160305e-02  1.9659848525    0
#> 534   0X7589       Site         2          22 9.090909e-02            NA   NA
#> 535   0X7633       Site         8         271 2.952030e-02 -0.7341625833    0
#> 536   0X7654       Site         3         109 2.752294e-02 -0.5382838876    0
#> 537   0X7680       Site        15         338 4.437870e-02  0.1321161706    0
#> 538    0X775       Site         0           5 0.000000e+00            NA   NA
#> 539   0X7759       Site         2          96 2.083333e-02 -0.7335960957    0
#> 540   0X7772       Site        12         381 3.149606e-02 -0.7360972723    0
#> 541   0X7835       Site         5          70 7.142857e-02  0.8488612721    0
#> 542   0X7847       Site         0          28 0.000000e+00            NA   NA
#> 543   0X7893       Site        34         604 5.629139e-02  1.1969543025    0
#> 544   0X7942       Site         2          34 5.882353e-02  0.3354441464    0
#> 545   0X8026       Site         2          41 4.878049e-02  0.1442428833    0
#> 546   0X8090       Site        21         465 4.516129e-02  0.2137755257    0
#> 547   0X8109       Site         4         140 2.857143e-02 -0.5668091742    0
#> 548   0X8116       Site        17         359 4.735376e-02  0.3326128027    0
#> 549   0X8275       Site         2          30 6.666667e-02  0.4648110576    0
#> 550   0X8279       Site         0          20 0.000000e+00            NA   NA
#> 551    0X838       Site         7         324 2.160494e-02 -1.2992975874    0
#> 552   0X8506       Site         5         140 3.571429e-02 -0.2722624579    0
#> 553   0X8581       Site         2          22 9.090909e-02            NA   NA
#> 554   0X8676       Site         0          15 0.000000e+00            NA   NA
#> 555   0X8746       Site         4          23 1.739130e-01            NA   NA
#> 556   0X8868       Site        13         258 5.038760e-02  0.4518014198    0
#> 557   0X8881       Site         6         131 4.580153e-02  0.1390047991    0
#> 558   0X9034       Site         0          20 0.000000e+00            NA   NA
#> 559   0X9152       Site         0           9 0.000000e+00            NA   NA
#> 560   0X9166       Site        22         472 4.661017e-02  0.3250823025    0
#> 561   0X9252       Site        15         536 2.798507e-02 -1.1563713431    0
#> 562   0X9289       Site         0          28 0.000000e+00            NA   NA
#> 563    0X933       Site        11         199 5.527638e-02  0.6371441110    0
#> 564   0X9377       Site         9         316 2.848101e-02 -0.8571637670    0
#> 565   0X9392       Site        17         408 4.166667e-02 -0.0457627407    0
#> 566   0X9451       Site         3          39 7.692308e-02  0.7531927177    0
#> 567   0X9490       Site        25         783 3.192848e-02 -1.0130758753    0
#> 568   0X9587       Site         6          84 7.142857e-02  0.9298809338    0
#> 569   0X9626       Site         5         155 3.225806e-02 -0.4364403941    0
#> 570   0X9817       Site         1           5 2.000000e-01            NA   NA
#> 571   0X9890       Site         4          50 8.000000e-02  0.9286491130    0
#> 572   0X9942       Site         0          20 0.000000e+00            NA   NA
#> 573    0X100       Site         7         551 1.270417e-02            NA   NA
#> 574   0X1190       Site         7         366 1.912568e-02            NA   NA
#> 575   0X1284       Site        45        3314 1.357876e-02 -0.7297738758    0
#> 576   0X1347       Site        32        1993 1.605620e-02  0.3632285478    0
#> 577   0X1437       Site        25        2206 1.133273e-02 -1.4816511013    0
#> 578   0X1496       Site         1         198 5.050505e-03            NA   NA
#> 579   0X1629       Site         9         756 1.190476e-02            NA   NA
#> 580   0X1675       Site        21        1509 1.391650e-02 -0.3822220329    0
#> 581   0X1691       Site         5         190 2.631579e-02            NA   NA
#> 582   0X1781       Site         0         180 0.000000e+00            NA   NA
#> 583   0X1803       Site         9         750 1.200000e-02            NA   NA
#> 584   0X1823       Site         1         180 5.555556e-03            NA   NA
#> 585   0X1907       Site         4         187 2.139037e-02            NA   NA
#> 586   0X1946       Site         6         514 1.167315e-02            NA   NA
#> 587   0X2137       Site         6         502 1.195219e-02            NA   NA
#> 588   0X2164       Site         4         181 2.209945e-02            NA   NA
#> 589   0X2330       Site         2         411 4.866180e-03            NA   NA
#> 590   0X2373       Site         1         192 5.208333e-03            NA   NA
#> 591   0X2477       Site        18        1259 1.429706e-02 -0.2356861572    0
#> 592   0X2479       Site        13         748 1.737968e-02  0.5266153419    0
#> 593   0X2483       Site         6         204 2.941176e-02            NA   NA
#> 594   0X2516       Site        73        4857 1.502985e-02 -0.0338770489    0
#> 595   0X2628       Site        78        4394 1.775148e-02  1.4834083033    0
#> 596   0X2689       Site         3         184 1.630435e-02            NA   NA
#> 597   0X2775       Site        25        1848 1.352814e-02 -0.5632387254    0
#> 598   0X2801       Site        40        2924 1.367989e-02 -0.6395463585    0
#> 599   0X2807       Site        19        1107 1.716350e-02  0.5802192189    0
#> 600   0X3017       Site        53        4007 1.322685e-02 -0.9895977283    0
#> 601   0X3315       Site        15         577 2.599653e-02  2.2014078491    1
#> 602    0X347       Site        12        1094 1.096892e-02 -1.1444940918    0
#> 603   0X3497       Site        13         536 2.425373e-02  1.7827805979    0
#> 604   0X3560       Site        16        1417 1.129146e-02 -1.2005356742    0
#> 605   0X3599       Site        57        3489 1.633706e-02  0.6199655212    0
#> 606   0X3606       Site         4         187 2.139037e-02            NA   NA
#> 607   0X3651       Site        23        1108 2.075812e-02  1.5856927792    0
#> 608   0X3685       Site        16        1097 1.458523e-02 -0.1398167152    0
#> 609   0X3816       Site         2         186 1.075269e-02            NA   NA
#> 610   0X3849       Site         3         179 1.675978e-02            NA   NA
#> 611   0X3869       Site        52        3920 1.326531e-02 -0.9585697246    0
#> 612   0X3912       Site         4         193 2.072539e-02            NA   NA
#> 613   0X3931       Site        28        1659 1.687764e-02  0.6124804409    0
#> 614   0X3944       Site        12         734 1.634877e-02  0.2870240472    0
#> 615   0X3960       Site         7         550 1.272727e-02            NA   NA
#> 616   0X4081       Site         5         555 9.009009e-03            NA   NA
#> 617   0X4119       Site        10         568 1.760563e-02  0.5041395582    0
#> 618    0X412       Site        55        3667 1.499864e-02 -0.0453171787    0
#> 619   0X4126       Site        13        1106 1.175407e-02 -0.9313907967    0
#> 620   0X4180       Site         9         378 2.380952e-02            NA   NA
#> 621   0X4326       Site         8         551 1.451906e-02            NA   NA
#> 622   0X4334       Site        21        1452 1.446281e-02 -0.2000470623    0
#> 623   0X4349       Site        42        3122 1.345291e-02 -0.7673897287    0
#> 624   0X4537       Site        12        1079 1.112141e-02 -1.0945404958    0
#> 625   0X4618       Site        32        2936 1.089918e-02 -1.9066666608    0
#> 626   0X4731       Site         9         560 1.607143e-02            NA   NA
#> 627   0X4903       Site        73        4088 1.785714e-02  1.4875801898    0
#> 628   0X4936       Site         5         380 1.315789e-02            NA   NA
#> 629   0X4982       Site         8         363 2.203857e-02            NA   NA
#> 630   0X5156       Site         1         181 5.524862e-03            NA   NA
#> 631   0X5157       Site         3         195 1.538462e-02            NA   NA
#> 632   0X5236       Site         4         195 2.051282e-02            NA   NA
#> 633   0X5551       Site        60        3255 1.843318e-02  1.6034921391    0
#> 634   0X5565       Site        27        1509 1.789264e-02  0.9153799582    0
#> 635   0X5617       Site         7         363 1.928375e-02            NA   NA
#> 636   0X5650       Site         4         362 1.104972e-02            NA   NA
#> 637    0X583       Site         6         341 1.759531e-02            NA   NA
#> 638   0X5873       Site        25        1664 1.502404e-02 -0.0218217911    0
#> 639   0X5899       Site        25        1478 1.691475e-02  0.5900908723    0
#> 640   0X5900       Site        41        2385 1.719078e-02  0.8628412239    0
#> 641   0X5934       Site         2         184 1.086957e-02            NA   NA
#> 642   0X5988       Site         8         536 1.492537e-02            NA   NA
#> 643   0X5993       Site        49        2216 2.211191e-02  2.7778994598    1
#> 644   0X6289       Site        67        4050 1.654321e-02  0.7781675044    0
#> 645   0X6329       Site         6         342 1.754386e-02            NA   NA
#> 646   0X6370       Site        10         723 1.383126e-02 -0.2838254919    0
#> 647   0X6457       Site         3         177 1.694915e-02            NA   NA
#> 648   0X6509       Site        21         940 2.234043e-02  1.8680958219    0
#> 649   0X6555       Site         3         359 8.356546e-03            NA   NA
#> 650   0X6577       Site         6         165 3.636364e-02            NA   NA
#> 651   0X6662       Site         2         189 1.058201e-02            NA   NA
#> 652   0X6711       Site        37        3038 1.217907e-02 -1.3468529569    0
#> 653   0X6717       Site         2         172 1.162791e-02            NA   NA
#> 654   0X6725       Site         4         180 2.222222e-02            NA   NA
#> 655   0X6747       Site        42        3083 1.362309e-02 -0.6831982595    0
#> 656   0X6786       Site         4         184 2.173913e-02            NA   NA
#> 657   0X6811       Site         2         187 1.069519e-02            NA   NA
#> 658   0X6847       Site        31        2249 1.378390e-02 -0.5194505697    0
#> 659   0X6907       Site        23        1491 1.542589e-02  0.1097017586    0
#> 660   0X7039       Site         1         186 5.376344e-03            NA   NA
#> 661   0X7044       Site         6         535 1.121495e-02            NA   NA
#> 662   0X7081       Site        50        3334 1.499700e-02 -0.0440041354    0
#> 663   0X7203       Site        20        1281 1.561280e-02  0.1578851147    0
#> 664   0X7225       Site        48        2715 1.767956e-02  1.1345626875    0
#> 665   0X7261       Site        40        2208 1.811594e-02  1.1954264235    0
#> 666    0X728       Site         8         523 1.529637e-02            NA   NA
#> 667   0X7281       Site         4         565 7.079646e-03            NA   NA
#> 668   0X7507       Site        23        1093 2.104300e-02  1.6540459756    0
#> 669   0X7633       Site        21        1651 1.271956e-02 -0.8083841741    0
#> 670   0X7654       Site         4         354 1.129944e-02            NA   NA
#> 671   0X7680       Site        32        2201 1.453885e-02 -0.2163284035    0
#> 672    0X775       Site         1         168 5.952381e-03            NA   NA
#> 673   0X7759       Site         9         542 1.660517e-02            NA   NA
#> 674   0X7772       Site        38        1977 1.922104e-02  1.5439668790    0
#> 675   0X7835       Site         4         564 7.092199e-03            NA   NA
#> 676   0X7847       Site         5         184 2.717391e-02            NA   NA
#> 677   0X7893       Site        32        3232 9.900990e-03 -2.4772153114    0
#> 678   0X7942       Site         2         174 1.149425e-02            NA   NA
#> 679   0X8026       Site        11         733 1.500682e-02 -0.0183992954    0
#> 680   0X8090       Site        49        3179 1.541365e-02  0.1543881764    0
#> 681   0X8109       Site        12         931 1.288937e-02 -0.5635160403    0
#> 682   0X8116       Site        24        2037 1.178203e-02 -1.2534053028    0
#> 683   0X8275       Site         2         189 1.058201e-02            NA   NA
#> 684   0X8279       Site         6         183 3.278689e-02            NA   NA
#> 685    0X838       Site        28        1841 1.520913e-02  0.0437641234    0
#> 686   0X8506       Site         7         534 1.310861e-02            NA   NA
#> 687   0X8581       Site         3         167 1.796407e-02            NA   NA
#> 688   0X8746       Site         8         389 2.056555e-02            NA   NA
#> 689   0X8868       Site        19        1327 1.431801e-02 -0.2355560608    0
#> 690   0X8881       Site         7         705 9.929078e-03            NA   NA
#> 691   0X9034       Site         5         187 2.673797e-02            NA   NA
#> 692   0X9166       Site        42        2324 1.807229e-02  1.2087467553    0
#> 693   0X9252       Site        36        2511 1.433692e-02 -0.3160683149    0
#> 694   0X9289       Site         4         170 2.352941e-02            NA   NA
#> 695    0X933       Site        15         944 1.588983e-02  0.2070417023    0
#> 696   0X9377       Site        36        2369 1.519629e-02  0.0443944822    0
#> 697   0X9392       Site        37        2150 1.720930e-02  0.8264470477    0
#> 698   0X9451       Site         3         385 7.792208e-03            NA   NA
#> 699   0X9490       Site        73        4273 1.708402e-02  1.0962947731    0
#> 700   0X9587       Site         8         957 8.359457e-03            NA   NA
#> 701   0X9626       Site        17        1329 1.279157e-02 -0.7032280141    0
#> 702   0X9817       Site         2         194 1.030928e-02            NA   NA
#> 703   0X9890       Site         5         345 1.449275e-02            NA   NA
#> 704   0X9942       Site         4         388 1.030928e-02            NA   NA
#> 705    0X100       Site         0           3 0.000000e+00            NA   NA
#> 706   0X1190       Site         0           2 0.000000e+00            NA   NA
#> 707   0X1284       Site         1          11 9.090909e-02            NA   NA
#> 708   0X1347       Site         0           8 0.000000e+00            NA   NA
#> 709   0X1437       Site         0          10 0.000000e+00            NA   NA
#> 710   0X1496       Site         0           1 0.000000e+00            NA   NA
#> 711   0X1629       Site         1           4 2.500000e-01            NA   NA
#> 712   0X1675       Site         0           4 0.000000e+00            NA   NA
#> 713   0X1691       Site         0           3 0.000000e+00            NA   NA
#> 714   0X1781       Site         0           1 0.000000e+00            NA   NA
#> 715   0X1799       Site         0           1 0.000000e+00            NA   NA
#> 716   0X1803       Site         0           4 0.000000e+00            NA   NA
#> 717   0X1823       Site         0           4 0.000000e+00            NA   NA
#> 718   0X1907       Site         0           1 0.000000e+00            NA   NA
#> 719   0X1946       Site         1           3 3.333333e-01            NA   NA
#> 720   0X2137       Site         1           3 3.333333e-01            NA   NA
#> 721   0X2164       Site         0           1 0.000000e+00            NA   NA
#> 722   0X2330       Site         0           2 0.000000e+00            NA   NA
#> 723   0X2353       Site         1           2 5.000000e-01            NA   NA
#> 724   0X2373       Site         0           2 0.000000e+00            NA   NA
#> 725   0X2477       Site         2           9 2.222222e-01            NA   NA
#> 726   0X2479       Site         0           5 0.000000e+00            NA   NA
#> 727   0X2483       Site         0           1 0.000000e+00            NA   NA
#> 728   0X2516       Site         3          16 1.875000e-01  2.3057373094    1
#> 729   0X2628       Site         1          14 7.142857e-02            NA   NA
#> 730   0X2689       Site         0           1 0.000000e+00            NA   NA
#> 731   0X2775       Site         0           9 0.000000e+00            NA   NA
#> 732   0X2801       Site         0           8 0.000000e+00            NA   NA
#> 733   0X2807       Site         1           5 2.000000e-01            NA   NA
#> 734   0X2811       Site         0           2 0.000000e+00            NA   NA
#> 735   0X3017       Site         0          14 0.000000e+00            NA   NA
#> 736   0X3315       Site         1           8 1.250000e-01            NA   NA
#> 737    0X347       Site         0           5 0.000000e+00            NA   NA
#> 738   0X3497       Site         0           4 0.000000e+00            NA   NA
#> 739   0X3560       Site         0           7 0.000000e+00            NA   NA
#> 740   0X3599       Site         0          11 0.000000e+00            NA   NA
#> 741   0X3606       Site         0           2 0.000000e+00            NA   NA
#> 742   0X3651       Site         1           4 2.500000e-01            NA   NA
#> 743   0X3685       Site         0           3 0.000000e+00            NA   NA
#> 744   0X3706       Site         0           2 0.000000e+00            NA   NA
#> 745   0X3816       Site         0           4 0.000000e+00            NA   NA
#> 746   0X3849       Site         0           2 0.000000e+00            NA   NA
#> 747   0X3869       Site         0          12 0.000000e+00            NA   NA
#> 748   0X3912       Site         0           2 0.000000e+00            NA   NA
#> 749   0X3931       Site         1           9 1.111111e-01            NA   NA
#> 750   0X3944       Site         0           4 0.000000e+00            NA   NA
#> 751   0X3960       Site         2           4 5.000000e-01            NA   NA
#> 752   0X4081       Site         1           6 1.666667e-01            NA   NA
#> 753   0X4119       Site         0           3 0.000000e+00            NA   NA
#> 754    0X412       Site         2          10 2.000000e-01            NA   NA
#> 755   0X4126       Site         0           7 0.000000e+00            NA   NA
#> 756   0X4180       Site         0           4 0.000000e+00            NA   NA
#> 757   0X4326       Site         1           6 1.666667e-01            NA   NA
#> 758   0X4334       Site         0           7 0.000000e+00            NA   NA
#> 759   0X4349       Site         0          12 0.000000e+00            NA   NA
#> 760   0X4537       Site         0           6 0.000000e+00            NA   NA
#> 761   0X4618       Site         0           8 0.000000e+00            NA   NA
#> 762   0X4731       Site         0           4 0.000000e+00            NA   NA
#> 763   0X4903       Site         0          15 0.000000e+00            NA   NA
#> 764   0X4936       Site         1           3 3.333333e-01            NA   NA
#> 765   0X4982       Site         0           3 0.000000e+00            NA   NA
#> 766   0X5156       Site         0           2 0.000000e+00            NA   NA
#> 767   0X5157       Site         1           3 3.333333e-01            NA   NA
#> 768   0X5236       Site         0           1 0.000000e+00            NA   NA
#> 769   0X5551       Site         0          12 0.000000e+00            NA   NA
#> 770   0X5565       Site         0          12 0.000000e+00            NA   NA
#> 771   0X5617       Site         1           3 3.333333e-01            NA   NA
#> 772   0X5650       Site         0           3 0.000000e+00            NA   NA
#> 773    0X583       Site         0           3 0.000000e+00            NA   NA
#> 774   0X5873       Site         2           6 3.333333e-01            NA   NA
#> 775   0X5899       Site         2           9 2.222222e-01            NA   NA
#> 776   0X5900       Site         0          10 0.000000e+00            NA   NA
#> 777   0X5934       Site         0           1 0.000000e+00            NA   NA
#> 778   0X5988       Site         0           3 0.000000e+00            NA   NA
#> 779   0X5993       Site         0           7 0.000000e+00            NA   NA
#> 780   0X6289       Site         0          11 0.000000e+00            NA   NA
#> 781   0X6329       Site         0           4 0.000000e+00            NA   NA
#> 782   0X6353       Site         0           1 0.000000e+00            NA   NA
#> 783   0X6370       Site         0           6 0.000000e+00            NA   NA
#> 784   0X6457       Site         0           1 0.000000e+00            NA   NA
#> 785   0X6509       Site         0           5 0.000000e+00            NA   NA
#> 786   0X6555       Site         0           2 0.000000e+00            NA   NA
#> 787   0X6577       Site         0           2 0.000000e+00            NA   NA
#> 788   0X6634       Site         0           2 0.000000e+00            NA   NA
#> 789   0X6662       Site         0           1 0.000000e+00            NA   NA
#> 790   0X6711       Site         0          12 0.000000e+00            NA   NA
#> 791   0X6717       Site         0           4 0.000000e+00            NA   NA
#> 792   0X6725       Site         0           1 0.000000e+00            NA   NA
#> 793   0X6747       Site         0           9 0.000000e+00            NA   NA
#> 794   0X6786       Site         0           2 0.000000e+00            NA   NA
#> 795   0X6811       Site         0           2 0.000000e+00            NA   NA
#> 796   0X6847       Site         0          10 0.000000e+00            NA   NA
#> 797   0X6907       Site         0           9 0.000000e+00            NA   NA
#> 798   0X7039       Site         0           2 0.000000e+00            NA   NA
#> 799   0X7044       Site         0           6 0.000000e+00            NA   NA
#> 800   0X7081       Site         1          10 1.000000e-01            NA   NA
#> 801    0X712       Site         0           1 0.000000e+00            NA   NA
#> 802   0X7203       Site         2           8 2.500000e-01            NA   NA
#> 803   0X7219       Site         0           2 0.000000e+00            NA   NA
#> 804   0X7225       Site         1           9 1.111111e-01            NA   NA
#> 805   0X7261       Site         0           7 0.000000e+00            NA   NA
#> 806    0X728       Site         0           5 0.000000e+00            NA   NA
#> 807   0X7281       Site         0           4 0.000000e+00            NA   NA
#> 808   0X7507       Site         0           5 0.000000e+00            NA   NA
#> 809   0X7589       Site         0           2 0.000000e+00            NA   NA
#> 810   0X7633       Site         1           6 1.666667e-01            NA   NA
#> 811   0X7654       Site         0           5 0.000000e+00            NA   NA
#> 812   0X7680       Site         1           9 1.111111e-01            NA   NA
#> 813    0X775       Site         0           1 0.000000e+00            NA   NA
#> 814   0X7759       Site         0           6 0.000000e+00            NA   NA
#> 815   0X7772       Site         0          10 0.000000e+00            NA   NA
#> 816   0X7835       Site         1           6 1.666667e-01            NA   NA
#> 817   0X7847       Site         0           1 0.000000e+00            NA   NA
#> 818   0X7893       Site         0          10 0.000000e+00            NA   NA
#> 819   0X7942       Site         0           2 0.000000e+00            NA   NA
#> 820   0X8026       Site         0           4 0.000000e+00            NA   NA
#> 821   0X8090       Site         0          12 0.000000e+00            NA   NA
#> 822   0X8109       Site         0           4 0.000000e+00            NA   NA
#> 823   0X8116       Site         0          11 0.000000e+00            NA   NA
#> 824   0X8275       Site         0           2 0.000000e+00            NA   NA
#> 825   0X8279       Site         0           1 0.000000e+00            NA   NA
#> 826    0X838       Site         1           8 1.250000e-01            NA   NA
#> 827   0X8506       Site         0           4 0.000000e+00            NA   NA
#> 828   0X8581       Site         0           2 0.000000e+00            NA   NA
#> 829   0X8676       Site         0           2 0.000000e+00            NA   NA
#> 830   0X8746       Site         0           4 0.000000e+00            NA   NA
#> 831   0X8868       Site         0           8 0.000000e+00            NA   NA
#> 832   0X8881       Site         0           3 0.000000e+00            NA   NA
#> 833   0X9034       Site         0           1 0.000000e+00            NA   NA
#> 834   0X9152       Site         0           1 0.000000e+00            NA   NA
#> 835   0X9166       Site         1          10 1.000000e-01            NA   NA
#> 836   0X9252       Site         1          11 9.090909e-02            NA   NA
#> 837   0X9289       Site         0           2 0.000000e+00            NA   NA
#> 838    0X933       Site         0           5 0.000000e+00            NA   NA
#> 839   0X9377       Site         1          12 8.333333e-02            NA   NA
#> 840   0X9392       Site         2          12 1.666667e-01            NA   NA
#> 841   0X9451       Site         0           3 0.000000e+00            NA   NA
#> 842   0X9490       Site         3          15 2.000000e-01  2.4500481934    1
#> 843   0X9587       Site         0           3 0.000000e+00            NA   NA
#> 844   0X9626       Site         1           7 1.428571e-01            NA   NA
#> 845   0X9817       Site         0           2 0.000000e+00            NA   NA
#> 846   0X9890       Site         0           2 0.000000e+00            NA   NA
#> 847   0X9942       Site         0           2 0.000000e+00            NA   NA
#> 848    0X100       Site         1           3 3.333333e-01            NA   NA
#> 849   0X1190       Site         0           2 0.000000e+00            NA   NA
#> 850   0X1284       Site         0          11 0.000000e+00            NA   NA
#> 851   0X1347       Site         0           8 0.000000e+00            NA   NA
#> 852   0X1437       Site         1          10 1.000000e-01            NA   NA
#> 853   0X1496       Site         0           1 0.000000e+00            NA   NA
#> 854   0X1629       Site         1           4 2.500000e-01            NA   NA
#> 855   0X1675       Site         1           4 2.500000e-01            NA   NA
#> 856   0X1691       Site         1           3 3.333333e-01            NA   NA
#> 857   0X1781       Site         1           1 1.000000e+00            NA   NA
#> 858   0X1799       Site         0           1 0.000000e+00            NA   NA
#> 859   0X1803       Site         0           4 0.000000e+00            NA   NA
#> 860   0X1823       Site         0           4 0.000000e+00            NA   NA
#> 861   0X1907       Site         0           1 0.000000e+00            NA   NA
#> 862   0X1946       Site         0           3 0.000000e+00            NA   NA
#> 863   0X2137       Site         0           3 0.000000e+00            NA   NA
#> 864   0X2164       Site         0           1 0.000000e+00            NA   NA
#> 865   0X2330       Site         0           2 0.000000e+00            NA   NA
#> 866   0X2353       Site         0           2 0.000000e+00            NA   NA
#> 867   0X2373       Site         0           2 0.000000e+00            NA   NA
#> 868   0X2477       Site         1           9 1.111111e-01            NA   NA
#> 869   0X2479       Site         0           5 0.000000e+00            NA   NA
#> 870   0X2483       Site         0           1 0.000000e+00            NA   NA
#> 871   0X2516       Site         1          16 6.250000e-02            NA   NA
#> 872   0X2628       Site         0          14 0.000000e+00            NA   NA
#> 873   0X2689       Site         0           1 0.000000e+00            NA   NA
#> 874   0X2775       Site         0           9 0.000000e+00            NA   NA
#> 875   0X2801       Site         1           8 1.250000e-01            NA   NA
#> 876   0X2807       Site         0           5 0.000000e+00            NA   NA
#> 877   0X2811       Site         0           2 0.000000e+00            NA   NA
#> 878   0X3017       Site         1          14 7.142857e-02            NA   NA
#> 879   0X3315       Site         1           8 1.250000e-01            NA   NA
#> 880    0X347       Site         0           5 0.000000e+00            NA   NA
#> 881   0X3497       Site         0           4 0.000000e+00            NA   NA
#> 882   0X3560       Site         0           7 0.000000e+00            NA   NA
#> 883   0X3599       Site         0          11 0.000000e+00            NA   NA
#> 884   0X3606       Site         0           2 0.000000e+00            NA   NA
#> 885   0X3651       Site         0           4 0.000000e+00            NA   NA
#> 886   0X3685       Site         0           3 0.000000e+00            NA   NA
#> 887   0X3706       Site         0           2 0.000000e+00            NA   NA
#> 888   0X3816       Site         0           4 0.000000e+00            NA   NA
#> 889   0X3849       Site         0           2 0.000000e+00            NA   NA
#> 890   0X3869       Site         2          12 1.666667e-01            NA   NA
#> 891   0X3912       Site         0           2 0.000000e+00            NA   NA
#> 892   0X3931       Site         1           9 1.111111e-01            NA   NA
#> 893   0X3944       Site         0           4 0.000000e+00            NA   NA
#> 894   0X3960       Site         0           4 0.000000e+00            NA   NA
#> 895   0X4081       Site         0           6 0.000000e+00            NA   NA
#> 896   0X4119       Site         0           3 0.000000e+00            NA   NA
#> 897    0X412       Site         1          10 1.000000e-01            NA   NA
#> 898   0X4126       Site         0           7 0.000000e+00            NA   NA
#> 899   0X4180       Site         0           4 0.000000e+00            NA   NA
#> 900   0X4326       Site         0           6 0.000000e+00            NA   NA
#> 901   0X4334       Site         0           7 0.000000e+00            NA   NA
#> 902   0X4349       Site         0          12 0.000000e+00            NA   NA
#> 903   0X4537       Site         0           6 0.000000e+00            NA   NA
#> 904   0X4618       Site         2           8 2.500000e-01            NA   NA
#> 905   0X4731       Site         0           4 0.000000e+00            NA   NA
#> 906   0X4903       Site         0          15 0.000000e+00            NA   NA
#> 907   0X4936       Site         0           3 0.000000e+00            NA   NA
#> 908   0X4982       Site         0           3 0.000000e+00            NA   NA
#> 909   0X5156       Site         0           2 0.000000e+00            NA   NA
#> 910   0X5157       Site         0           3 0.000000e+00            NA   NA
#> 911   0X5236       Site         0           1 0.000000e+00            NA   NA
#> 912   0X5551       Site         0          12 0.000000e+00            NA   NA
#> 913   0X5565       Site         0          12 0.000000e+00            NA   NA
#> 914   0X5617       Site         0           3 0.000000e+00            NA   NA
#> 915   0X5650       Site         0           3 0.000000e+00            NA   NA
#> 916    0X583       Site         0           3 0.000000e+00            NA   NA
#> 917   0X5873       Site         2           6 3.333333e-01            NA   NA
#> 918   0X5899       Site         0           9 0.000000e+00            NA   NA
#> 919   0X5900       Site         0          10 0.000000e+00            NA   NA
#> 920   0X5934       Site         0           1 0.000000e+00            NA   NA
#> 921   0X5988       Site         0           3 0.000000e+00            NA   NA
#> 922   0X5993       Site         0           7 0.000000e+00            NA   NA
#> 923   0X6289       Site         3          11 2.727273e-01  3.6765929256    2
#> 924   0X6329       Site         0           4 0.000000e+00            NA   NA
#> 925   0X6353       Site         0           1 0.000000e+00            NA   NA
#> 926   0X6370       Site         0           6 0.000000e+00            NA   NA
#> 927   0X6457       Site         0           1 0.000000e+00            NA   NA
#> 928   0X6509       Site         0           5 0.000000e+00            NA   NA
#> 929   0X6555       Site         0           2 0.000000e+00            NA   NA
#> 930   0X6577       Site         0           2 0.000000e+00            NA   NA
#> 931   0X6634       Site         0           2 0.000000e+00            NA   NA
#> 932   0X6662       Site         0           1 0.000000e+00            NA   NA
#> 933   0X6711       Site         1          12 8.333333e-02            NA   NA
#> 934   0X6717       Site         0           4 0.000000e+00            NA   NA
#> 935   0X6725       Site         1           1 1.000000e+00            NA   NA
#> 936   0X6747       Site         1           9 1.111111e-01            NA   NA
#> 937   0X6786       Site         0           2 0.000000e+00            NA   NA
#> 938   0X6811       Site         0           2 0.000000e+00            NA   NA
#> 939   0X6847       Site         1          10 1.000000e-01            NA   NA
#> 940   0X6907       Site         0           9 0.000000e+00            NA   NA
#> 941   0X7039       Site         0           2 0.000000e+00            NA   NA
#> 942   0X7044       Site         0           6 0.000000e+00            NA   NA
#> 943   0X7081       Site         1          10 1.000000e-01            NA   NA
#> 944    0X712       Site         0           1 0.000000e+00            NA   NA
#> 945   0X7203       Site         0           8 0.000000e+00            NA   NA
#> 946   0X7219       Site         0           2 0.000000e+00            NA   NA
#> 947   0X7225       Site         0           9 0.000000e+00            NA   NA
#> 948   0X7261       Site         0           7 0.000000e+00            NA   NA
#> 949    0X728       Site         0           5 0.000000e+00            NA   NA
#> 950   0X7281       Site         0           4 0.000000e+00            NA   NA
#> 951   0X7507       Site         0           5 0.000000e+00            NA   NA
#> 952   0X7589       Site         0           2 0.000000e+00            NA   NA
#> 953   0X7633       Site         0           6 0.000000e+00            NA   NA
#> 954   0X7654       Site         0           5 0.000000e+00            NA   NA
#> 955   0X7680       Site         0           9 0.000000e+00            NA   NA
#> 956    0X775       Site         0           1 0.000000e+00            NA   NA
#> 957   0X7759       Site         0           6 0.000000e+00            NA   NA
#> 958   0X7772       Site         0          10 0.000000e+00            NA   NA
#> 959   0X7835       Site         0           6 0.000000e+00            NA   NA
#> 960   0X7847       Site         0           1 0.000000e+00            NA   NA
#> 961   0X7893       Site         0          10 0.000000e+00            NA   NA
#> 962   0X7942       Site         0           2 0.000000e+00            NA   NA
#> 963   0X8026       Site         1           4 2.500000e-01            NA   NA
#> 964   0X8090       Site         2          12 1.666667e-01            NA   NA
#> 965   0X8109       Site         0           4 0.000000e+00            NA   NA
#> 966   0X8116       Site         0          11 0.000000e+00            NA   NA
#> 967   0X8275       Site         0           2 0.000000e+00            NA   NA
#> 968   0X8279       Site         0           1 0.000000e+00            NA   NA
#> 969    0X838       Site         1           8 1.250000e-01            NA   NA
#> 970   0X8506       Site         0           4 0.000000e+00            NA   NA
#> 971   0X8581       Site         0           2 0.000000e+00            NA   NA
#> 972   0X8676       Site         0           2 0.000000e+00            NA   NA
#> 973   0X8746       Site         0           4 0.000000e+00            NA   NA
#> 974   0X8868       Site         0           8 0.000000e+00            NA   NA
#> 975   0X8881       Site         0           3 0.000000e+00            NA   NA
#> 976   0X9034       Site         0           1 0.000000e+00            NA   NA
#> 977   0X9152       Site         0           1 0.000000e+00            NA   NA
#> 978   0X9166       Site         0          10 0.000000e+00            NA   NA
#> 979   0X9252       Site         0          11 0.000000e+00            NA   NA
#> 980   0X9289       Site         0           2 0.000000e+00            NA   NA
#> 981    0X933       Site         0           5 0.000000e+00            NA   NA
#> 982   0X9377       Site         0          12 0.000000e+00            NA   NA
#> 983   0X9392       Site         0          12 0.000000e+00            NA   NA
#> 984   0X9451       Site         0           3 0.000000e+00            NA   NA
#> 985   0X9490       Site         0          15 0.000000e+00            NA   NA
#> 986   0X9587       Site         0           3 0.000000e+00            NA   NA
#> 987   0X9626       Site         1           7 1.428571e-01            NA   NA
#> 988   0X9817       Site         0           2 0.000000e+00            NA   NA
#> 989   0X9890       Site         0           2 0.000000e+00            NA   NA
#> 990   0X9942       Site         0           2 0.000000e+00            NA   NA
#> 991    0X100       Site         1           3 3.333333e-01            NA   NA
#> 992   0X1190       Site         1           2 5.000000e-01            NA   NA
#> 993   0X1284       Site         3          10 3.000000e-01  0.1811768604    0
#> 994   0X1347       Site         1           8 1.250000e-01            NA   NA
#> 995   0X1437       Site         3          10 3.000000e-01  0.1811768604    0
#> 996   0X1496       Site         0           1 0.000000e+00            NA   NA
#> 997   0X1629       Site         0           3 0.000000e+00            NA   NA
#> 998   0X1675       Site         1           4 2.500000e-01            NA   NA
#> 999   0X1691       Site         0           3 0.000000e+00            NA   NA
#> 1000  0X1781       Site         0           1 0.000000e+00            NA   NA
#> 1001  0X1799       Site         1           1 1.000000e+00            NA   NA
#> 1002  0X1803       Site         1           4 2.500000e-01            NA   NA
#> 1003  0X1823       Site         3           4 7.500000e-01  2.0524800160    1
#> 1004  0X1907       Site         0           1 0.000000e+00            NA   NA
#> 1005  0X1946       Site         0           2 0.000000e+00            NA   NA
#> 1006  0X2137       Site         1           2 5.000000e-01            NA   NA
#> 1007  0X2164       Site         0           1 0.000000e+00            NA   NA
#> 1008  0X2330       Site         0           2 0.000000e+00            NA   NA
#> 1009  0X2353       Site         1           1 1.000000e+00            NA   NA
#> 1010  0X2373       Site         0           2 0.000000e+00            NA   NA
#> 1011  0X2477       Site         3           7 4.285714e-01  0.8840384111    0
#> 1012  0X2479       Site         1           4 2.500000e-01            NA   NA
#> 1013  0X2483       Site         1           1 1.000000e+00            NA   NA
#> 1014  0X2516       Site         4          12 3.333333e-01  0.4471011854    0
#> 1015  0X2628       Site         3          13 2.307692e-01 -0.3309016063    0
#> 1016  0X2689       Site         1           1 1.000000e+00            NA   NA
#> 1017  0X2775       Site         1           7 1.428571e-01            NA   NA
#> 1018  0X2801       Site         3           8 3.750000e-01  0.6188154378    0
#> 1019  0X2807       Site         1           5 2.000000e-01            NA   NA
#> 1020  0X2811       Site         0           2 0.000000e+00            NA   NA
#> 1021  0X3017       Site         2          12 1.666667e-01            NA   NA
#> 1022  0X3315       Site         3           7 4.285714e-01  0.8840384111    0
#> 1023   0X347       Site         1           4 2.500000e-01            NA   NA
#> 1024  0X3497       Site         1           4 2.500000e-01            NA   NA
#> 1025  0X3560       Site         2           6 3.333333e-01            NA   NA
#> 1026  0X3599       Site         4           9 4.444444e-01  1.1049393951    0
#> 1027  0X3606       Site         0           2 0.000000e+00            NA   NA
#> 1028  0X3651       Site         0           3 0.000000e+00            NA   NA
#> 1029  0X3685       Site         0           3 0.000000e+00            NA   NA
#> 1030  0X3706       Site         1           2 5.000000e-01            NA   NA
#> 1031  0X3816       Site         1           4 2.500000e-01            NA   NA
#> 1032  0X3849       Site         0           2 0.000000e+00            NA   NA
#> 1033  0X3869       Site         3          11 2.727273e-01 -0.0047457516    0
#> 1034  0X3912       Site         2           2 1.000000e+00            NA   NA
#> 1035  0X3931       Site         3           8 3.750000e-01  0.6188154378    0
#> 1036  0X3944       Site         3           4 7.500000e-01  2.0524800160    1
#> 1037  0X3960       Site         0           2 0.000000e+00            NA   NA
#> 1038  0X4081       Site         0           5 0.000000e+00            NA   NA
#> 1039  0X4119       Site         0           3 0.000000e+00            NA   NA
#> 1040   0X412       Site         1           8 1.250000e-01            NA   NA
#> 1041  0X4126       Site         4           7 5.714286e-01  1.6978772713    0
#> 1042  0X4180       Site         2           4 5.000000e-01            NA   NA
#> 1043  0X4326       Site         2           6 3.333333e-01            NA   NA
#> 1044  0X4334       Site         1           6 1.666667e-01            NA   NA
#> 1045  0X4349       Site         5          12 4.166667e-01  1.0686808822    0
#> 1046  0X4537       Site         1           6 1.666667e-01            NA   NA
#> 1047  0X4618       Site         2           7 2.857143e-01            NA   NA
#> 1048  0X4731       Site         1           4 2.500000e-01            NA   NA
#> 1049  0X4903       Site         7          14 5.000000e-01  1.8256900875    0
#> 1050  0X4936       Site         0           2 0.000000e+00            NA   NA
#> 1051  0X4982       Site         2           3 6.666667e-01            NA   NA
#> 1052  0X5156       Site         2           2 1.000000e+00            NA   NA
#> 1053  0X5157       Site         1           2 5.000000e-01            NA   NA
#> 1054  0X5236       Site         0           1 0.000000e+00            NA   NA
#> 1055  0X5551       Site         4          10 4.000000e-01  0.8620833028    0
#> 1056  0X5565       Site         4          11 3.636364e-01  0.6444730680    0
#> 1057  0X5617       Site         1           3 3.333333e-01            NA   NA
#> 1058  0X5650       Site         0           3 0.000000e+00            NA   NA
#> 1059   0X583       Site         1           3 3.333333e-01            NA   NA
#> 1060  0X5873       Site         4           5 8.000000e-01  2.5354792005    1
#> 1061  0X5899       Site         2           7 2.857143e-01            NA   NA
#> 1062  0X5900       Site         3           9 3.333333e-01  0.3872009846    0
#> 1063  0X5934       Site         0           1 0.000000e+00            NA   NA
#> 1064  0X5988       Site         0           3 0.000000e+00            NA   NA
#> 1065  0X5993       Site         4           7 5.714286e-01  1.6978772713    0
#> 1066  0X6289       Site         1          11 9.090909e-02            NA   NA
#> 1067  0X6329       Site         1           4 2.500000e-01            NA   NA
#> 1068  0X6370       Site         1           6 1.666667e-01            NA   NA
#> 1069  0X6457       Site         0           1 0.000000e+00            NA   NA
#> 1070  0X6509       Site         0           5 0.000000e+00            NA   NA
#> 1071  0X6555       Site         1           2 5.000000e-01            NA   NA
#> 1072  0X6577       Site         0           2 0.000000e+00            NA   NA
#> 1073  0X6634       Site         1           2 5.000000e-01            NA   NA
#> 1074  0X6662       Site         1           1 1.000000e+00            NA   NA
#> 1075  0X6711       Site         2          10 2.000000e-01            NA   NA
#> 1076  0X6717       Site         0           4 0.000000e+00            NA   NA
#> 1077  0X6725       Site         0           1 0.000000e+00            NA   NA
#> 1078  0X6747       Site         3           8 3.750000e-01  0.6188154378    0
#> 1079  0X6786       Site         2           2 1.000000e+00            NA   NA
#> 1080  0X6811       Site         0           2 0.000000e+00            NA   NA
#> 1081  0X6847       Site         2          10 2.000000e-01            NA   NA
#> 1082  0X6907       Site         3           8 3.750000e-01  0.6188154378    0
#> 1083  0X7039       Site         0           2 0.000000e+00            NA   NA
#> 1084  0X7044       Site         0           6 0.000000e+00            NA   NA
#> 1085  0X7081       Site         4          10 4.000000e-01  0.8620833028    0
#> 1086   0X712       Site         1           1 1.000000e+00            NA   NA
#> 1087  0X7203       Site         1           6 1.666667e-01            NA   NA
#> 1088  0X7219       Site         0           1 0.000000e+00            NA   NA
#> 1089  0X7225       Site         0           8 0.000000e+00            NA   NA
#> 1090  0X7261       Site         1           7 1.428571e-01            NA   NA
#> 1091   0X728       Site         0           5 0.000000e+00            NA   NA
#> 1092  0X7281       Site         1           2 5.000000e-01            NA   NA
#> 1093  0X7507       Site         0           4 0.000000e+00            NA   NA
#> 1094  0X7589       Site         1           2 5.000000e-01            NA   NA
#> 1095  0X7633       Site         2           4 5.000000e-01            NA   NA
#> 1096  0X7654       Site         1           5 2.000000e-01            NA   NA
#> 1097  0X7680       Site         4           7 5.714286e-01  1.6978772713    0
#> 1098   0X775       Site         0           1 0.000000e+00            NA   NA
#> 1099  0X7759       Site         0           6 0.000000e+00            NA   NA
#> 1100  0X7772       Site         0           9 0.000000e+00            NA   NA
#> 1101  0X7835       Site         0           5 0.000000e+00            NA   NA
#> 1102  0X7847       Site         0           1 0.000000e+00            NA   NA
#> 1103  0X7893       Site         2          10 2.000000e-01            NA   NA
#> 1104  0X7942       Site         0           2 0.000000e+00            NA   NA
#> 1105  0X8026       Site         0           4 0.000000e+00            NA   NA
#> 1106  0X8090       Site         6          12 5.000000e-01  1.6902605790    0
#> 1107  0X8109       Site         2           4 5.000000e-01            NA   NA
#> 1108  0X8116       Site         4          10 4.000000e-01  0.8620833028    0
#> 1109  0X8275       Site         1           2 5.000000e-01            NA   NA
#> 1110  0X8279       Site         0           1 0.000000e+00            NA   NA
#> 1111   0X838       Site         1           7 1.428571e-01            NA   NA
#> 1112  0X8506       Site         0           4 0.000000e+00            NA   NA
#> 1113  0X8581       Site         0           2 0.000000e+00            NA   NA
#> 1114  0X8676       Site         1           2 5.000000e-01            NA   NA
#> 1115  0X8746       Site         0           3 0.000000e+00            NA   NA
#> 1116  0X8868       Site         0           8 0.000000e+00            NA   NA
#> 1117  0X8881       Site         1           3 3.333333e-01            NA   NA
#> 1118  0X9034       Site         0           1 0.000000e+00            NA   NA
#> 1119  0X9152       Site         1           1 1.000000e+00            NA   NA
#> 1120  0X9166       Site         2           9 2.222222e-01            NA   NA
#> 1121  0X9252       Site         2           9 2.222222e-01            NA   NA
#> 1122  0X9289       Site         1           2 5.000000e-01            NA   NA
#> 1123   0X933       Site         2           5 4.000000e-01            NA   NA
#> 1124  0X9377       Site         1           9 1.111111e-01            NA   NA
#> 1125  0X9392       Site         3          10 3.000000e-01  0.1811768604    0
#> 1126  0X9451       Site         1           3 3.333333e-01            NA   NA
#> 1127  0X9490       Site         3          11 2.727273e-01 -0.0047457516    0
#> 1128  0X9587       Site         2           3 6.666667e-01            NA   NA
#> 1129  0X9626       Site         1           6 1.666667e-01            NA   NA
#> 1130  0X9817       Site         0           2 0.000000e+00            NA   NA
#> 1131  0X9890       Site         1           2 5.000000e-01            NA   NA
#> 1132  0X9942       Site         0           2 0.000000e+00            NA   NA
#> 1133   0X100       Site        48         768 6.250000e-02  0.0000000000    0
#> 1134  0X1190       Site        32         512 6.250000e-02  0.0000000000    0
#> 1135  0X1284       Site       384        6144 6.250000e-02  0.0000000000    0
#> 1136  0X1347       Site       288        4608 6.250000e-02  0.0000000000    0
#> 1137  0X1437       Site       384        6144 6.250000e-02  0.0000000000    0
#> 1138  0X1496       Site        16         256 6.250000e-02            NA   NA
#> 1139  0X1629       Site        64        1024 6.250000e-02  0.0000000000    0
#> 1140  0X1675       Site       176        2816 6.250000e-02  0.0000000000    0
#> 1141  0X1691       Site        48         768 6.250000e-02  0.0000000000    0
#> 1142  0X1781       Site        16         256 6.250000e-02            NA   NA
#> 1143  0X1799       Site        16         256 6.250000e-02            NA   NA
#> 1144  0X1803       Site        64        1024 6.250000e-02  0.0000000000    0
#> 1145  0X1823       Site        64        1024 6.250000e-02  0.0000000000    0
#> 1146  0X1907       Site        16         256 6.250000e-02            NA   NA
#> 1147  0X1946       Site        48         768 6.250000e-02  0.0000000000    0
#> 1148  0X2137       Site        48         768 6.250000e-02  0.0000000000    0
#> 1149  0X2164       Site        16         256 6.250000e-02            NA   NA
#> 1150  0X2330       Site        32         512 6.250000e-02  0.0000000000    0
#> 1151  0X2353       Site        32         512 6.250000e-02  0.0000000000    0
#> 1152  0X2373       Site        32         512 6.250000e-02  0.0000000000    0
#> 1153  0X2477       Site       224        3584 6.250000e-02  0.0000000000    0
#> 1154  0X2479       Site        80        1280 6.250000e-02  0.0000000000    0
#> 1155  0X2483       Site        16         256 6.250000e-02            NA   NA
#> 1156  0X2516       Site       528        8448 6.250000e-02  0.0000000000    0
#> 1157  0X2628       Site       480        7680 6.250000e-02  0.0000000000    0
#> 1158  0X2689       Site        16         256 6.250000e-02            NA   NA
#> 1159  0X2775       Site       304        4864 6.250000e-02  0.0000000000    0
#> 1160  0X2801       Site       304        4864 6.250000e-02  0.0000000000    0
#> 1161  0X2807       Site       128        2048 6.250000e-02  0.0000000000    0
#> 1162  0X2811       Site        32         512 6.250000e-02  0.0000000000    0
#> 1163  0X3017       Site       480        7680 6.250000e-02  0.0000000000    0
#> 1164  0X3315       Site       176        2816 6.250000e-02  0.0000000000    0
#> 1165   0X347       Site       144        2304 6.250000e-02  0.0000000000    0
#> 1166  0X3497       Site        64        1024 6.250000e-02  0.0000000000    0
#> 1167  0X3560       Site       208        3328 6.250000e-02  0.0000000000    0
#> 1168  0X3599       Site       432        6912 6.250000e-02  0.0000000000    0
#> 1169  0X3606       Site        32         512 6.250000e-02  0.0000000000    0
#> 1170  0X3651       Site        96        1536 6.250000e-02  0.0000000000    0
#> 1171  0X3685       Site        96        1536 6.250000e-02  0.0000000000    0
#> 1172  0X3706       Site        32         512 6.250000e-02  0.0000000000    0
#> 1173  0X3816       Site        64        1024 6.250000e-02  0.0000000000    0
#> 1174  0X3849       Site        32         512 6.250000e-02  0.0000000000    0
#> 1175  0X3869       Site       416        6656 6.250000e-02  0.0000000000    0
#> 1176  0X3912       Site        32         512 6.250000e-02  0.0000000000    0
#> 1177  0X3931       Site       272        4352 6.250000e-02  0.0000000000    0
#> 1178  0X3944       Site        64        1024 6.250000e-02  0.0000000000    0
#> 1179  0X3960       Site        64        1024 6.250000e-02  0.0000000000    0
#> 1180  0X4081       Site        96        1536 6.250000e-02  0.0000000000    0
#> 1181  0X4119       Site        48         768 6.250000e-02  0.0000000000    0
#> 1182   0X412       Site       448        7168 6.250000e-02  0.0000000000    0
#> 1183  0X4126       Site       192        3072 6.250000e-02  0.0000000000    0
#> 1184  0X4180       Site        64        1024 6.250000e-02  0.0000000000    0
#> 1185  0X4326       Site       144        2304 6.250000e-02  0.0000000000    0
#> 1186  0X4334       Site       272        4352 6.250000e-02  0.0000000000    0
#> 1187  0X4349       Site       352        5632 6.250000e-02  0.0000000000    0
#> 1188  0X4537       Site       160        2560 6.250000e-02  0.0000000000    0
#> 1189  0X4618       Site       320        5120 6.250000e-02  0.0000000000    0
#> 1190  0X4731       Site        64        1024 6.250000e-02  0.0000000000    0
#> 1191  0X4903       Site       512        8192 6.250000e-02  0.0000000000    0
#> 1192  0X4936       Site        48         768 6.250000e-02  0.0000000000    0
#> 1193  0X4982       Site        64        1024 6.250000e-02  0.0000000000    0
#> 1194  0X5156       Site        32         512 6.250000e-02  0.0000000000    0
#> 1195  0X5157       Site        48         768 6.250000e-02  0.0000000000    0
#> 1196  0X5236       Site        16         256 6.250000e-02            NA   NA
#> 1197  0X5551       Site       464        7424 6.250000e-02  0.0000000000    0
#> 1198  0X5565       Site       288        4608 6.250000e-02  0.0000000000    0
#> 1199  0X5617       Site        48         768 6.250000e-02  0.0000000000    0
#> 1200  0X5650       Site        48         768 6.250000e-02  0.0000000000    0
#> 1201   0X583       Site        48         768 6.250000e-02  0.0000000000    0
#> 1202  0X5873       Site       208        3328 6.250000e-02  0.0000000000    0
#> 1203  0X5899       Site       224        3584 6.250000e-02  0.0000000000    0
#> 1204  0X5900       Site       304        4864 6.250000e-02  0.0000000000    0
#> 1205  0X5934       Site        16         256 6.250000e-02            NA   NA
#> 1206  0X5988       Site        64        1024 6.250000e-02  0.0000000000    0
#> 1207  0X5993       Site       288        4608 6.250000e-02  0.0000000000    0
#> 1208  0X6289       Site       464        7424 6.250000e-02  0.0000000000    0
#> 1209  0X6329       Site        64        1024 6.250000e-02  0.0000000000    0
#> 1210  0X6353       Site        16         256 6.250000e-02            NA   NA
#> 1211  0X6370       Site       176        2816 6.250000e-02  0.0000000000    0
#> 1212  0X6457       Site        16         256 6.250000e-02            NA   NA
#> 1213  0X6509       Site       112        1792 6.250000e-02  0.0000000000    0
#> 1214  0X6555       Site        32         512 6.250000e-02  0.0000000000    0
#> 1215  0X6577       Site        32         512 6.250000e-02  0.0000000000    0
#> 1216  0X6634       Site        32         512 6.250000e-02  0.0000000000    0
#> 1217  0X6662       Site        16         256 6.250000e-02            NA   NA
#> 1218  0X6711       Site       400        6400 6.250000e-02  0.0000000000    0
#> 1219  0X6717       Site        64        1024 6.250000e-02  0.0000000000    0
#> 1220  0X6725       Site        16         256 6.250000e-02            NA   NA
#> 1221  0X6747       Site       352        5632 6.250000e-02  0.0000000000    0
#> 1222  0X6786       Site        32         512 6.250000e-02  0.0000000000    0
#> 1223  0X6811       Site        32         512 6.250000e-02  0.0000000000    0
#> 1224  0X6847       Site       304        4864 6.250000e-02  0.0000000000    0
#> 1225  0X6907       Site       240        3840 6.250000e-02  0.0000000000    0
#> 1226  0X7039       Site        32         512 6.250000e-02  0.0000000000    0
#> 1227  0X7044       Site       160        2560 6.250000e-02  0.0000000000    0
#> 1228  0X7081       Site       400        6400 6.250000e-02  0.0000000000    0
#> 1229   0X712       Site        16         256 6.250000e-02            NA   NA
#> 1230  0X7203       Site       160        2560 6.250000e-02  0.0000000000    0
#> 1231  0X7219       Site        32         512 6.250000e-02  0.0000000000    0
#> 1232  0X7225       Site       320        5120 6.250000e-02  0.0000000000    0
#> 1233  0X7261       Site       240        3840 6.250000e-02  0.0000000000    0
#> 1234   0X728       Site        80        1280 6.250000e-02  0.0000000000    0
#> 1235  0X7281       Site        96        1536 6.250000e-02  0.0000000000    0
#> 1236  0X7507       Site       128        2048 6.250000e-02  0.0000000000    0
#> 1237  0X7589       Site        32         512 6.250000e-02  0.0000000000    0
#> 1238  0X7633       Site       208        3328 6.250000e-02  0.0000000000    0
#> 1239  0X7654       Site        80        1280 6.250000e-02  0.0000000000    0
#> 1240  0X7680       Site       256        4096 6.250000e-02  0.0000000000    0
#> 1241   0X775       Site        16         256 6.250000e-02            NA   NA
#> 1242  0X7759       Site        96        1536 6.250000e-02  0.0000000000    0
#> 1243  0X7772       Site       288        4608 6.250000e-02  0.0000000000    0
#> 1244  0X7835       Site        96        1536 6.250000e-02  0.0000000000    0
#> 1245  0X7847       Site        16         256 6.250000e-02            NA   NA
#> 1246  0X7893       Site       416        6656 6.250000e-02  0.0000000000    0
#> 1247  0X7942       Site        32         512 6.250000e-02  0.0000000000    0
#> 1248  0X8026       Site        64        1024 6.250000e-02  0.0000000000    0
#> 1249  0X8090       Site       368        5888 6.250000e-02  0.0000000000    0
#> 1250  0X8109       Site       112        1792 6.250000e-02  0.0000000000    0
#> 1251  0X8116       Site       288        4608 6.250000e-02  0.0000000000    0
#> 1252  0X8275       Site        32         512 6.250000e-02  0.0000000000    0
#> 1253  0X8279       Site        16         256 6.250000e-02            NA   NA
#> 1254   0X838       Site       240        3840 6.250000e-02  0.0000000000    0
#> 1255  0X8506       Site       112        1792 6.250000e-02  0.0000000000    0
#> 1256  0X8581       Site        32         512 6.250000e-02  0.0000000000    0
#> 1257  0X8676       Site        32         512 6.250000e-02  0.0000000000    0
#> 1258  0X8746       Site        64        1024 6.250000e-02  0.0000000000    0
#> 1259  0X8868       Site       208        3328 6.250000e-02  0.0000000000    0
#> 1260  0X8881       Site        96        1536 6.250000e-02  0.0000000000    0
#> 1261  0X9034       Site        16         256 6.250000e-02            NA   NA
#> 1262  0X9152       Site        16         256 6.250000e-02            NA   NA
#> 1263  0X9166       Site       336        5376 6.250000e-02  0.0000000000    0
#> 1264  0X9252       Site       368        5888 6.250000e-02  0.0000000000    0
#> 1265  0X9289       Site        32         512 6.250000e-02  0.0000000000    0
#> 1266   0X933       Site       144        2304 6.250000e-02  0.0000000000    0
#> 1267  0X9377       Site       304        4864 6.250000e-02  0.0000000000    0
#> 1268  0X9392       Site       336        5376 6.250000e-02  0.0000000000    0
#> 1269  0X9451       Site        48         768 6.250000e-02  0.0000000000    0
#> 1270  0X9490       Site       544        8704 6.250000e-02  0.0000000000    0
#> 1271  0X9587       Site        80        1280 6.250000e-02  0.0000000000    0
#> 1272  0X9626       Site       160        2560 6.250000e-02  0.0000000000    0
#> 1273  0X9817       Site        32         512 6.250000e-02  0.0000000000    0
#> 1274  0X9890       Site        48         768 6.250000e-02  0.0000000000    0
#> 1275  0X9942       Site        32         512 6.250000e-02  0.0000000000    0
#> 1276   0X100       Site        34          48 7.083333e-01 -0.5676438526    0
#> 1277  0X1190       Site        18          32 5.625000e-01            NA   NA
#> 1278  0X1284       Site       286         384 7.447917e-01  0.0807841284    0
#> 1279  0X1347       Site       217         288 7.534722e-01  0.4176751317    0
#> 1280  0X1437       Site       295         384 7.682292e-01  1.1648491702    0
#> 1281  0X1496       Site        12          16 7.500000e-01            NA   NA
#> 1282  0X1629       Site        43          64 6.718750e-01 -1.3438973068    0
#> 1283  0X1675       Site       132         176 7.500000e-01  0.2177834474    0
#> 1284  0X1691       Site        34          48 7.083333e-01 -0.5676438526    0
#> 1285  0X1781       Site        10          16 6.250000e-01            NA   NA
#> 1286  0X1799       Site         9          16 5.625000e-01            NA   NA
#> 1287  0X1803       Site        50          64 7.812500e-01  0.7214186269    0
#> 1288  0X1823       Site        48          64 7.500000e-01  0.1313283601    0
#> 1289  0X1907       Site        13          16 8.125000e-01            NA   NA
#> 1290  0X1946       Site        36          48 7.500000e-01  0.1137336961    0
#> 1291  0X2137       Site        38          48 7.916667e-01  0.7951112448    0
#> 1292  0X2164       Site        10          16 6.250000e-01            NA   NA
#> 1293  0X2330       Site        23          32 7.187500e-01            NA   NA
#> 1294  0X2353       Site        26          32 8.125000e-01            NA   NA
#> 1295  0X2373       Site        26          32 8.125000e-01            NA   NA
#> 1296  0X2477       Site       162         224 7.232143e-01 -0.7005566808    0
#> 1297  0X2479       Site        60          80 7.500000e-01  0.1468295703    0
#> 1298  0X2483       Site        14          16 8.750000e-01            NA   NA
#> 1299  0X2516       Site       400         528 7.575758e-01  0.7880981178    0
#> 1300  0X2628       Site       362         480 7.541667e-01  0.5751280264    0
#> 1301  0X2689       Site        13          16 8.125000e-01            NA   NA
#> 1302  0X2775       Site       223         304 7.335526e-01 -0.3906564329    0
#> 1303  0X2801       Site       225         304 7.401316e-01 -0.1199044497    0
#> 1304  0X2807       Site       105         128 8.203125e-01  2.0633820791    1
#> 1305  0X2811       Site        25          32 7.812500e-01            NA   NA
#> 1306  0X3017       Site       339         480 7.062500e-01 -1.9027827241    0
#> 1307  0X3315       Site       135         176 7.670455e-01  0.7515401767    0
#> 1308   0X347       Site       107         144 7.430556e-01  0.0002957846    0
#> 1309  0X3497       Site        50          64 7.812500e-01  0.7214186269    0
#> 1310  0X3560       Site       153         208 7.355769e-01 -0.2542292120    0
#> 1311  0X3599       Site       330         432 7.638889e-01  1.0225786370    0
#> 1312  0X3606       Site        23          32 7.187500e-01            NA   NA
#> 1313  0X3651       Site        71          96 7.395833e-01 -0.0800596071    0
#> 1314  0X3685       Site        72          96 7.500000e-01  0.1608437355    0
#> 1315  0X3706       Site        23          32 7.187500e-01            NA   NA
#> 1316  0X3816       Site        51          64 7.968750e-01  1.0164637603    0
#> 1317  0X3849       Site        23          32 7.187500e-01            NA   NA
#> 1318  0X3869       Site       311         416 7.475962e-01  0.2190967130    0
#> 1319  0X3912       Site        29          32 9.062500e-01            NA   NA
#> 1320  0X3931       Site       199         272 7.316176e-01 -0.4448492082    0
#> 1321  0X3944       Site        48          64 7.500000e-01  0.1313283601    0
#> 1322  0X3960       Site        51          64 7.968750e-01  1.0164637603    0
#> 1323  0X4081       Site        69          96 7.187500e-01 -0.5618662923    0
#> 1324  0X4119       Site        34          48 7.083333e-01 -0.5676438526    0
#> 1325   0X412       Site       336         448 7.500000e-01  0.3474621810    0
#> 1326  0X4126       Site       144         192 7.500000e-01  0.2274673922    0
#> 1327  0X4180       Site        46          64 7.187500e-01 -0.4587619066    0
#> 1328  0X4326       Site       111         144 7.708333e-01  0.7870828069    0
#> 1329  0X4334       Site       214         272 7.867647e-01  1.7019194670    0
#> 1330  0X4349       Site       251         352 7.130682e-01 -1.3275073736    0
#> 1331  0X4537       Site       121         160 7.562500e-01  0.3942512965    0
#> 1332  0X4618       Site       250         320 7.812500e-01  1.6131410899    0
#> 1333  0X4731       Site        50          64 7.812500e-01  0.7214186269    0
#> 1334  0X4903       Site       373         512 7.285156e-01 -0.7760035841    0
#> 1335  0X4936       Site        31          48 6.458333e-01 -1.5897101757    0
#> 1336  0X4982       Site        49          64 7.656250e-01  0.4263734935    0
#> 1337  0X5156       Site        23          32 7.187500e-01            NA   NA
#> 1338  0X5157       Site        35          48 7.291667e-01 -0.2269550783    0
#> 1339  0X5236       Site        13          16 8.125000e-01            NA   NA
#> 1340  0X5551       Site       330         464 7.112069e-01 -1.6187737780    0
#> 1341  0X5565       Site       215         288 7.465278e-01  0.1395039123    0
#> 1342  0X5617       Site        32          48 6.666667e-01 -1.2490214013    0
#> 1343  0X5650       Site        32          48 6.666667e-01 -1.2490214013    0
#> 1344   0X583       Site        29          48 6.041667e-01            NA   NA
#> 1345  0X5873       Site       152         208 7.307692e-01 -0.4178908054    0
#> 1346  0X5899       Site       163         224 7.276786e-01 -0.5428484233    0
#> 1347  0X5900       Site       217         304 7.138158e-01 -1.2029123825    0
#> 1348  0X5934       Site        13          16 8.125000e-01            NA   NA
#> 1349  0X5988       Site        49          64 7.656250e-01  0.4263734935    0
#> 1350  0X5993       Site       208         288 7.222222e-01 -0.8340953557    0
#> 1351  0X6289       Site       351         464 7.564655e-01  0.6823434665    0
#> 1352  0X6329       Site        48          64 7.500000e-01  0.1313283601    0
#> 1353  0X6353       Site        11          16 6.875000e-01            NA   NA
#> 1354  0X6370       Site       138         176 7.840909e-01  1.2852969059    0
#> 1355  0X6457       Site        15          16 9.375000e-01            NA   NA
#> 1356  0X6509       Site        84         112 7.500000e-01  0.1737310905    0
#> 1357  0X6555       Site        20          32 6.250000e-01            NA   NA
#> 1358  0X6577       Site        25          32 7.812500e-01            NA   NA
#> 1359  0X6634       Site        22          32 6.875000e-01            NA   NA
#> 1360  0X6662       Site        11          16 6.875000e-01            NA   NA
#> 1361  0X6711       Site       308         400 7.700000e-01  1.2724653271    0
#> 1362  0X6717       Site        58          64 9.062500e-01  3.0817796939    2
#> 1363  0X6725       Site         9          16 5.625000e-01            NA   NA
#> 1364  0X6747       Site       257         352 7.301136e-01 -0.5726613681    0
#> 1365  0X6786       Site        22          32 6.875000e-01            NA   NA
#> 1366  0X6811       Site        21          32 6.562500e-01            NA   NA
#> 1367  0X6847       Site       226         304 7.434211e-01  0.0154715419    0
#> 1368  0X6907       Site       181         240 7.541667e-01  0.4066769275    0
#> 1369  0X7039       Site        27          32 8.437500e-01            NA   NA
#> 1370  0X7044       Site       121         160 7.562500e-01  0.3942512965    0
#> 1371  0X7081       Site       302         400 7.550000e-01  0.5643570070    0
#> 1372   0X712       Site        14          16 8.750000e-01            NA   NA
#> 1373  0X7203       Site       122         160 7.625000e-01  0.5808542233    0
#> 1374  0X7219       Site        26          32 8.125000e-01            NA   NA
#> 1375  0X7225       Site       228         320 7.125000e-01 -1.2897191986    0
#> 1376  0X7261       Site       177         240 7.375000e-01 -0.2027656794    0
#> 1377   0X728       Site        55          80 6.875000e-01 -1.1726523790    0
#> 1378  0X7281       Site        69          96 7.187500e-01 -0.5618662923    0
#> 1379  0X7507       Site        93         128 7.265625e-01 -0.4401588957    0
#> 1380  0X7589       Site        24          32 7.500000e-01            NA   NA
#> 1381  0X7633       Site       155         208 7.451923e-01  0.0730939748    0
#> 1382  0X7654       Site        49          80 6.125000e-01 -2.7560307182    0
#> 1383  0X7680       Site       183         256 7.148438e-01 -1.0650463800    0
#> 1384   0X775       Site        13          16 8.125000e-01            NA   NA
#> 1385  0X7759       Site        71          96 7.395833e-01 -0.0800596071    0
#> 1386  0X7772       Site       216         288 7.500000e-01  0.2785895220    0
#> 1387  0X7835       Site        75          96 7.812500e-01  0.8835537634    0
#> 1388  0X7847       Site        14          16 8.750000e-01            NA   NA
#> 1389  0X7893       Site       312         416 7.500000e-01  0.3348229355    0
#> 1390  0X7942       Site        22          32 6.875000e-01            NA   NA
#> 1391  0X8026       Site        41          64 6.406250e-01 -1.9339875735    0
#> 1392  0X8090       Site       273         368 7.418478e-01 -0.0542126340    0
#> 1393  0X8109       Site        88         112 7.857143e-01  1.0658637173    0
#> 1394  0X8116       Site       219         288 7.604167e-01  0.6958463512    0
#> 1395  0X8275       Site        27          32 8.437500e-01            NA   NA
#> 1396  0X8279       Site        11          16 6.875000e-01            NA   NA
#> 1397   0X838       Site       173         240 7.208333e-01 -0.8122082863    0
#> 1398  0X8506       Site        77         112 6.875000e-01 -1.3875010064    0
#> 1399  0X8581       Site        24          32 7.500000e-01            NA   NA
#> 1400  0X8676       Site        25          32 7.812500e-01            NA   NA
#> 1401  0X8746       Site        45          64 7.031250e-01 -0.7538070400    0
#> 1402  0X8868       Site       162         208 7.788462e-01  1.2187251285    0
#> 1403  0X8881       Site        67          96 6.979167e-01 -1.0436729776    0
#> 1404  0X9034       Site        10          16 6.250000e-01            NA   NA
#> 1405  0X9152       Site        13          16 8.125000e-01            NA   NA
#> 1406  0X9166       Site       248         336 7.380952e-01 -0.2141619367    0
#> 1407  0X9252       Site       278         368 7.554348e-01  0.5609989971    0
#> 1408  0X9289       Site        20          32 6.250000e-01            NA   NA
#> 1409   0X933       Site       109         144 7.569444e-01  0.3936892958    0
#> 1410  0X9377       Site       231         304 7.598684e-01  0.6923514999    0
#> 1411  0X9392       Site       260         336 7.738095e-01  1.3310571001    0
#> 1412  0X9451       Site        40          48 8.333333e-01  1.4764887935    0
#> 1413  0X9490       Site       392         544 7.205882e-01 -1.2363096585    0
#> 1414  0X9587       Site        57          80 7.125000e-01 -0.6448595993    0
#> 1415  0X9626       Site       112         160 7.000000e-01 -1.2851750448    0
#> 1416  0X9817       Site        26          32 8.125000e-01            NA   NA
#> 1417  0X9890       Site        34          48 7.083333e-01 -0.5676438526    0
#> 1418  0X9942       Site        21          32 6.562500e-01            NA   NA
#> 1419   0X100       Site         0         192 0.000000e+00            NA   NA
#> 1420  0X1190       Site         0         128 0.000000e+00            NA   NA
#> 1421  0X1284       Site         8        1536 5.208333e-03            NA   NA
#> 1422  0X1347       Site         0        1152 0.000000e+00            NA   NA
#> 1423  0X1437       Site         3        1536 1.953125e-03            NA   NA
#> 1424  0X1496       Site         0          64 0.000000e+00            NA   NA
#> 1425  0X1629       Site         0         256 0.000000e+00            NA   NA
#> 1426  0X1675       Site         0         704 0.000000e+00            NA   NA
#> 1427  0X1691       Site         0         192 0.000000e+00            NA   NA
#> 1428  0X1781       Site         0          64 0.000000e+00            NA   NA
#> 1429  0X1799       Site         0          64 0.000000e+00            NA   NA
#> 1430  0X1803       Site         0         256 0.000000e+00            NA   NA
#> 1431  0X1823       Site         1         256 3.906250e-03            NA   NA
#> 1432  0X1907       Site         0          64 0.000000e+00            NA   NA
#> 1433  0X1946       Site         0         192 0.000000e+00            NA   NA
#> 1434  0X2137       Site         1         192 5.208333e-03            NA   NA
#> 1435  0X2164       Site         1          64 1.562500e-02            NA   NA
#> 1436  0X2330       Site         0         128 0.000000e+00            NA   NA
#> 1437  0X2353       Site         0         128 0.000000e+00            NA   NA
#> 1438  0X2373       Site         0         128 0.000000e+00            NA   NA
#> 1439  0X2477       Site         0         896 0.000000e+00            NA   NA
#> 1440  0X2479       Site         1         320 3.125000e-03            NA   NA
#> 1441  0X2483       Site         0          64 0.000000e+00            NA   NA
#> 1442  0X2516       Site         4        2112 1.893939e-03            NA   NA
#> 1443  0X2628       Site         1        1920 5.208333e-04            NA   NA
#> 1444  0X2689       Site         0          64 0.000000e+00            NA   NA
#> 1445  0X2775       Site         1        1216 8.223684e-04            NA   NA
#> 1446  0X2801       Site         2        1216 1.644737e-03            NA   NA
#> 1447  0X2807       Site         0         512 0.000000e+00            NA   NA
#> 1448  0X2811       Site         0         128 0.000000e+00            NA   NA
#> 1449  0X3017       Site         5        1920 2.604167e-03            NA   NA
#> 1450  0X3315       Site         1         704 1.420455e-03            NA   NA
#> 1451   0X347       Site         1         576 1.736111e-03            NA   NA
#> 1452  0X3497       Site         0         256 0.000000e+00            NA   NA
#> 1453  0X3560       Site         0         832 0.000000e+00            NA   NA
#> 1454  0X3599       Site         2        1728 1.157407e-03            NA   NA
#> 1455  0X3606       Site         0         128 0.000000e+00            NA   NA
#> 1456  0X3651       Site         2         384 5.208333e-03            NA   NA
#> 1457  0X3685       Site         1         384 2.604167e-03            NA   NA
#> 1458  0X3706       Site         0         128 0.000000e+00            NA   NA
#> 1459  0X3816       Site         0         256 0.000000e+00            NA   NA
#> 1460  0X3849       Site         0         128 0.000000e+00            NA   NA
#> 1461  0X3869       Site         2        1664 1.201923e-03            NA   NA
#> 1462  0X3912       Site         0         128 0.000000e+00            NA   NA
#> 1463  0X3931       Site         2        1088 1.838235e-03            NA   NA
#> 1464  0X3944       Site         0         256 0.000000e+00            NA   NA
#> 1465  0X3960       Site         1         256 3.906250e-03            NA   NA
#> 1466  0X4081       Site         0         384 0.000000e+00            NA   NA
#> 1467  0X4119       Site         0         192 0.000000e+00            NA   NA
#> 1468   0X412       Site         2        1792 1.116071e-03            NA   NA
#> 1469  0X4126       Site         2         768 2.604167e-03            NA   NA
#> 1470  0X4180       Site         1         256 3.906250e-03            NA   NA
#> 1471  0X4326       Site         0         576 0.000000e+00            NA   NA
#> 1472  0X4334       Site         3        1088 2.757353e-03            NA   NA
#> 1473  0X4349       Site         3        1408 2.130682e-03            NA   NA
#> 1474  0X4537       Site         0         640 0.000000e+00            NA   NA
#> 1475  0X4618       Site         2        1280 1.562500e-03            NA   NA
#> 1476  0X4731       Site         0         256 0.000000e+00            NA   NA
#> 1477  0X4903       Site         3        2048 1.464844e-03            NA   NA
#> 1478  0X4936       Site         0         192 0.000000e+00            NA   NA
#> 1479  0X4982       Site         0         256 0.000000e+00            NA   NA
#> 1480  0X5156       Site         0         128 0.000000e+00            NA   NA
#> 1481  0X5157       Site         0         192 0.000000e+00            NA   NA
#> 1482  0X5236       Site         0          64 0.000000e+00            NA   NA
#> 1483  0X5551       Site         2        1856 1.077586e-03            NA   NA
#> 1484  0X5565       Site         1        1152 8.680556e-04            NA   NA
#> 1485  0X5617       Site         0         192 0.000000e+00            NA   NA
#> 1486  0X5650       Site         1         192 5.208333e-03            NA   NA
#> 1487   0X583       Site         2         192 1.041667e-02            NA   NA
#> 1488  0X5873       Site         0         832 0.000000e+00            NA   NA
#> 1489  0X5899       Site         1         896 1.116071e-03            NA   NA
#> 1490  0X5900       Site         3        1216 2.467105e-03            NA   NA
#> 1491  0X5934       Site         0          64 0.000000e+00            NA   NA
#> 1492  0X5988       Site         0         256 0.000000e+00            NA   NA
#> 1493  0X5993       Site         0        1152 0.000000e+00            NA   NA
#> 1494  0X6289       Site         2        1856 1.077586e-03            NA   NA
#> 1495  0X6329       Site         0         256 0.000000e+00            NA   NA
#> 1496  0X6353       Site         1          64 1.562500e-02            NA   NA
#> 1497  0X6370       Site         0         704 0.000000e+00            NA   NA
#> 1498  0X6457       Site         0          64 0.000000e+00            NA   NA
#> 1499  0X6509       Site         2         448 4.464286e-03            NA   NA
#> 1500  0X6555       Site         0         128 0.000000e+00            NA   NA
#> 1501  0X6577       Site         0         128 0.000000e+00            NA   NA
#> 1502  0X6634       Site         0         128 0.000000e+00            NA   NA
#> 1503  0X6662       Site         0          64 0.000000e+00            NA   NA
#> 1504  0X6711       Site         1        1600 6.250000e-04            NA   NA
#> 1505  0X6717       Site         0         256 0.000000e+00            NA   NA
#> 1506  0X6725       Site         0          64 0.000000e+00            NA   NA
#> 1507  0X6747       Site         3        1408 2.130682e-03            NA   NA
#> 1508  0X6786       Site         0         128 0.000000e+00            NA   NA
#> 1509  0X6811       Site         0         128 0.000000e+00            NA   NA
#> 1510  0X6847       Site         1        1216 8.223684e-04            NA   NA
#> 1511  0X6907       Site         0         960 0.000000e+00            NA   NA
#> 1512  0X7039       Site         0         128 0.000000e+00            NA   NA
#> 1513  0X7044       Site         0         640 0.000000e+00            NA   NA
#> 1514  0X7081       Site         5        1600 3.125000e-03            NA   NA
#> 1515   0X712       Site         0          64 0.000000e+00            NA   NA
#> 1516  0X7203       Site         0         640 0.000000e+00            NA   NA
#> 1517  0X7219       Site         0         128 0.000000e+00            NA   NA
#> 1518  0X7225       Site         0        1280 0.000000e+00            NA   NA
#> 1519  0X7261       Site         1         960 1.041667e-03            NA   NA
#> 1520   0X728       Site         1         320 3.125000e-03            NA   NA
#> 1521  0X7281       Site         0         384 0.000000e+00            NA   NA
#> 1522  0X7507       Site         1         512 1.953125e-03            NA   NA
#> 1523  0X7589       Site         1         128 7.812500e-03            NA   NA
#> 1524  0X7633       Site         2         832 2.403846e-03            NA   NA
#> 1525  0X7654       Site         0         320 0.000000e+00            NA   NA
#> 1526  0X7680       Site         4        1024 3.906250e-03            NA   NA
#> 1527   0X775       Site         0          64 0.000000e+00            NA   NA
#> 1528  0X7759       Site         0         384 0.000000e+00            NA   NA
#> 1529  0X7772       Site         0        1152 0.000000e+00            NA   NA
#> 1530  0X7835       Site         0         384 0.000000e+00            NA   NA
#> 1531  0X7847       Site         0          64 0.000000e+00            NA   NA
#> 1532  0X7893       Site         3        1664 1.802885e-03            NA   NA
#> 1533  0X7942       Site         0         128 0.000000e+00            NA   NA
#> 1534  0X8026       Site         1         256 3.906250e-03            NA   NA
#> 1535  0X8090       Site         1        1472 6.793478e-04            NA   NA
#> 1536  0X8109       Site         2         448 4.464286e-03            NA   NA
#> 1537  0X8116       Site         1        1152 8.680556e-04            NA   NA
#> 1538  0X8275       Site         0         128 0.000000e+00            NA   NA
#> 1539  0X8279       Site         0          64 0.000000e+00            NA   NA
#> 1540   0X838       Site         5         960 5.208333e-03            NA   NA
#> 1541  0X8506       Site         0         448 0.000000e+00            NA   NA
#> 1542  0X8581       Site         0         128 0.000000e+00            NA   NA
#> 1543  0X8676       Site         0         128 0.000000e+00            NA   NA
#> 1544  0X8746       Site         1         256 3.906250e-03            NA   NA
#> 1545  0X8868       Site         2         832 2.403846e-03            NA   NA
#> 1546  0X8881       Site         0         384 0.000000e+00            NA   NA
#> 1547  0X9034       Site         0          64 0.000000e+00            NA   NA
#> 1548  0X9152       Site         1          64 1.562500e-02            NA   NA
#> 1549  0X9166       Site         2        1344 1.488095e-03            NA   NA
#> 1550  0X9252       Site         2        1472 1.358696e-03            NA   NA
#> 1551  0X9289       Site         1         128 7.812500e-03            NA   NA
#> 1552   0X933       Site         2         576 3.472222e-03            NA   NA
#> 1553  0X9377       Site         1        1216 8.223684e-04            NA   NA
#> 1554  0X9392       Site         4        1344 2.976190e-03            NA   NA
#> 1555  0X9451       Site         0         192 0.000000e+00            NA   NA
#> 1556  0X9490       Site         4        2176 1.838235e-03            NA   NA
#> 1557  0X9587       Site         0         320 0.000000e+00            NA   NA
#> 1558  0X9626       Site         1         640 1.562500e-03            NA   NA
#> 1559  0X9817       Site         0         128 0.000000e+00            NA   NA
#> 1560  0X9890       Site         0         192 0.000000e+00            NA   NA
#> 1561  0X9942       Site         0         128 0.000000e+00            NA   NA
#> 1562   0X100       Site       518         768 6.744792e-01  0.2148834358    0
#> 1563  0X1190       Site       344         512 6.718750e-01  0.0492479046    0
#> 1564  0X1284       Site      4090        6144 6.656901e-01 -0.8677084370    0
#> 1565  0X1347       Site      3095        4608 6.716580e-01  0.1161927922    0
#> 1566  0X1437       Site      4072        6144 6.627604e-01 -1.3595386289    0
#> 1567  0X1496       Site       175         256 6.835938e-01  0.4364011973    0
#> 1568  0X1629       Site       689        1024 6.728516e-01  0.1365766662    0
#> 1569  0X1675       Site      1865        2816 6.622869e-01 -0.9742254353    0
#> 1570  0X1691       Site       517         768 6.731771e-01  0.1375997772    0
#> 1571  0X1781       Site       170         256 6.640625e-01 -0.2328949194    0
#> 1572  0X1799       Site       173         256 6.757812e-01  0.1686827506    0
#> 1573  0X1803       Site       683        1024 6.669922e-01 -0.2650010038    0
#> 1574  0X1823       Site       703        1024 6.865234e-01  1.0735912296    0
#> 1575  0X1907       Site       175         256 6.835938e-01  0.4364011973    0
#> 1576  0X1946       Site       522         768 6.796875e-01  0.5240180703    0
#> 1577  0X2137       Site       497         768 6.471354e-01 -1.4080733955    0
#> 1578  0X2164       Site       165         256 6.445312e-01 -0.9021910361    0
#> 1579  0X2330       Site       361         512 7.050781e-01  1.6583449019    0
#> 1580  0X2353       Site       356         512 6.953125e-01  1.1850810792    0
#> 1581  0X2373       Site       337         512 6.582031e-01 -0.6133214473    0
#> 1582  0X2477       Site      2404        3584 6.707589e-01 -0.0128038210    0
#> 1583  0X2479       Site       852        1280 6.656250e-01 -0.4010415423    0
#> 1584  0X2483       Site       172         256 6.718750e-01  0.0348235273    0
#> 1585  0X2516       Site      5658        8448 6.697443e-01 -0.2193882629    0
#> 1586  0X2628       Site      5177        7680 6.740885e-01  0.6062033724    0
#> 1587  0X2689       Site       183         256 7.148438e-01  1.5072749841    0
#> 1588  0X2775       Site      3331        4864 6.848273e-01  2.0864851897    1
#> 1589  0X2801       Site      3215        4864 6.609786e-01 -1.4758065976    0
#> 1590  0X2807       Site      1406        2048 6.865234e-01  1.5182872774    0
#> 1591  0X2811       Site       334         512 6.523438e-01 -0.8972797410    0
#> 1592  0X3017       Site      5174        7680 6.736979e-01  0.5328856563    0
#> 1593  0X3315       Site      1933        2816 6.864347e-01  1.7702596249    0
#> 1594   0X347       Site      1557        2304 6.757812e-01  0.5060482519    0
#> 1595  0X3497       Site       684        1024 6.679688e-01 -0.1980713921    0
#> 1596  0X3560       Site      2269        3328 6.817909e-01  1.3507116812    0
#> 1597  0X3599       Site      4670        6912 6.756366e-01  0.8507400638    0
#> 1598  0X3606       Site       337         512 6.582031e-01 -0.6133214473    0
#> 1599  0X3651       Site      1033        1536 6.725260e-01  0.1399476720    0
#> 1600  0X3685       Site      1039        1536 6.764323e-01  0.4678344665    0
#> 1601  0X3706       Site       329         512 6.425781e-01 -1.3705435637    0
#> 1602  0X3816       Site       709        1024 6.923828e-01  1.4751688997    0
#> 1603  0X3849       Site       356         512 6.953125e-01  1.1850810792    0
#> 1604  0X3869       Site      4433        6656 6.660156e-01 -0.8462603428    0
#> 1605  0X3912       Site       375         512 7.324219e-01  2.9834836057    1
#> 1606  0X3931       Site      2902        4352 6.668199e-01 -0.5706627876    0
#> 1607  0X3944       Site       675        1024 6.591797e-01 -0.8004378972    0
#> 1608  0X3960       Site       692        1024 6.757812e-01  0.3373655012    0
#> 1609  0X4081       Site      1031        1536 6.712240e-01  0.0306520738    0
#> 1610  0X4119       Site       519         768 6.757812e-01  0.2921670944    0
#> 1611   0X412       Site      4794        7168 6.688058e-01 -0.3722655530    0
#> 1612  0X4126       Site      2050        3072 6.673177e-01 -0.4203533733    0
#> 1613  0X4180       Site       690        1024 6.738281e-01  0.2035062779    0
#> 1614  0X4326       Site      1514        2304 6.571181e-01 -1.4126006161    0
#> 1615  0X4334       Site      2894        4352 6.649816e-01 -0.8303878308    0
#> 1616  0X4349       Site      3805        5632 6.756037e-01  0.7626533496    0
#> 1617  0X4537       Site      1690        2560 6.601562e-01 -1.1597784324    0
#> 1618  0X4618       Site      3461        5120 6.759766e-01  0.7843040263    0
#> 1619  0X4731       Site       691        1024 6.748047e-01  0.2704358896    0
#> 1620  0X4903       Site      5450        8192 6.652832e-01 -1.0808207032    0
#> 1621  0X4936       Site       540         768 7.031250e-01  1.9151239257    0
#> 1622  0X4982       Site       669        1024 6.533203e-01 -1.2020155672    0
#> 1623  0X5156       Site       342         512 6.679688e-01 -0.1400576245    0
#> 1624  0X5157       Site       529         768 6.888021e-01  1.0650036808    0
#> 1625  0X5236       Site       166         256 6.484375e-01 -0.7683318128    0
#> 1626  0X5551       Site      4981        7424 6.709321e-01  0.0135311973    0
#> 1627  0X5565       Site      3086        4608 6.697049e-01 -0.1677655015    0
#> 1628  0X5617       Site       507         768 6.601562e-01 -0.6352368091    0
#> 1629  0X5650       Site       522         768 6.796875e-01  0.5240180703    0
#> 1630   0X583       Site       514         768 6.692708e-01 -0.0942511987    0
#> 1631  0X5873       Site      2203        3328 6.619591e-01 -1.0995956548    0
#> 1632  0X5899       Site      2426        3584 6.768973e-01  0.7742545890    0
#> 1633  0X5900       Site      3295        4864 6.774260e-01  0.9809463591    0
#> 1634  0X5934       Site       158         256 6.171875e-01 -1.8392055996    0
#> 1635  0X5988       Site       663        1024 6.474609e-01 -1.6035932373    0
#> 1636  0X5993       Site      3098        4608 6.723090e-01  0.2108455567    0
#> 1637  0X6289       Site      4916        7424 6.621767e-01 -1.6021759962    0
#> 1638  0X6329       Site       684        1024 6.679688e-01 -0.1980713921    0
#> 1639  0X6353       Site       164         256 6.406250e-01 -1.0360502595    0
#> 1640  0X6370       Site      1913        2816 6.793324e-01  0.9630581366    0
#> 1641  0X6457       Site       164         256 6.406250e-01 -1.0360502595    0
#> 1642  0X6509       Site      1206        1792 6.729911e-01  0.1933224546    0
#> 1643  0X6555       Site       345         512 6.738281e-01  0.1439006691    0
#> 1644  0X6577       Site       332         512 6.484375e-01 -1.0865852701    0
#> 1645  0X6634       Site       359         512 7.011719e-01  1.4690393728    0
#> 1646  0X6662       Site       164         256 6.406250e-01 -1.0360502595    0
#> 1647  0X6711       Site      4317        6400 6.745313e-01  0.6292389958    0
#> 1648  0X6717       Site       698        1024 6.816406e-01  0.7389431713    0
#> 1649  0X6725       Site       167         256 6.523438e-01 -0.6344725894    0
#> 1650  0X6747       Site      3780        5632 6.711648e-01  0.0491812919    0
#> 1651  0X6786       Site       330         512 6.445312e-01 -1.2758907992    0
#> 1652  0X6811       Site       351         512 6.855469e-01  0.7118172564    0
#> 1653  0X6847       Site      3245        4864 6.671464e-01 -0.5545242388    0
#> 1654  0X6907       Site      2561        3840 6.669271e-01 -0.5218128130    0
#> 1655  0X7039       Site       345         512 6.738281e-01  0.1439006691    0
#> 1656  0X7044       Site      1698        2560 6.632813e-01 -0.8211384071    0
#> 1657  0X7081       Site      4290        6400 6.703125e-01 -0.0936008103    0
#> 1658   0X712       Site       176         256 6.875000e-01  0.5702604207    0
#> 1659  0X7203       Site      1735        2560 6.777344e-01  0.7450717097    0
#> 1660  0X7219       Site       315         512 6.152344e-01 -2.6956822674    0
#> 1661  0X7225       Site      3362        5120 6.566406e-01 -2.1789473695    0
#> 1662  0X7261       Site      2560        3840 6.666667e-01 -0.5563751158    0
#> 1663   0X728       Site       876        1280 6.843750e-01  1.0356864072    0
#> 1664  0X7281       Site      1037        1536 6.751302e-01  0.3585388683    0
#> 1665  0X7507       Site      1374        2048 6.708984e-01  0.0038430446    0
#> 1666  0X7589       Site       347         512 6.777344e-01  0.3332061982    0
#> 1667  0X7633       Site      2284        3328 6.862981e-01  1.9075997121    0
#> 1668  0X7654       Site       877        1280 6.851563e-01  1.0955500718    0
#> 1669  0X7680       Site      2727        4096 6.657715e-01 -0.6973260368    0
#> 1670   0X775       Site       166         256 6.484375e-01 -0.7683318128    0
#> 1671  0X7759       Site      1025        1536 6.673177e-01 -0.2972347208    0
#> 1672  0X7772       Site      3145        4608 6.825087e-01  1.6937388680    0
#> 1673  0X7835       Site      1055        1536 6.868490e-01  1.3421992520    0
#> 1674  0X7847       Site       172         256 6.718750e-01  0.0348235273    0
#> 1675  0X7893       Site      4449        6656 6.684195e-01 -0.4262290862    0
#> 1676  0X7942       Site       365         512 7.128906e-01  2.0369559601    1
#> 1677  0X8026       Site       672        1024 6.562500e-01 -1.0012267322    0
#> 1678  0X8090       Site      3980        5888 6.759511e-01  0.8368856304    0
#> 1679  0X8109       Site      1204        1792 6.718750e-01  0.0921343929    0
#> 1680  0X8116       Site      3058        4608 6.636285e-01 -1.0511913040    0
#> 1681  0X8275       Site       358         512 6.992188e-01  1.3743866083    0
#> 1682  0X8279       Site       168         256 6.562500e-01 -0.5006133661    0
#> 1683   0X838       Site      2558        3840 6.661458e-01 -0.6254997215    0
#> 1684  0X8506       Site      1220        1792 6.808036e-01  0.9016388859    0
#> 1685  0X8581       Site       334         512 6.523438e-01 -0.8972797410    0
#> 1686  0X8676       Site       348         512 6.796875e-01  0.4278589628    0
#> 1687  0X8746       Site       716        1024 6.992188e-01  1.9436761814    0
#> 1688  0X8868       Site      2222        3328 6.676683e-01 -0.3942041490    0
#> 1689  0X8881       Site      1039        1536 6.764323e-01  0.4678344665    0
#> 1690  0X9034       Site       181         256 7.070312e-01  1.2395565374    0
#> 1691  0X9152       Site       173         256 6.757812e-01  0.1686827506    0
#> 1692  0X9166       Site      3612        5376 6.718750e-01  0.1595814497    0
#> 1693  0X9252       Site      4017        5888 6.822351e-01  1.8696139987    0
#> 1694  0X9289       Site       335         512 6.542969e-01 -0.8026269764    0
#> 1695   0X933       Site      1495        2304 6.488715e-01 -2.2603756973    0
#> 1696  0X9377       Site      3274        4864 6.731086e-01  0.3360487080    0
#> 1697  0X9392       Site      3586        5376 6.670387e-01 -0.5998909603    0
#> 1698  0X9451       Site       515         768 6.705729e-01 -0.0169675401    0
#> 1699  0X9490       Site      5778        8704 6.638327e-01 -1.4039124065    0
#> 1700  0X9587       Site       865        1280 6.757812e-01  0.3771860970    0
#> 1701  0X9626       Site      1724        2560 6.734375e-01  0.2794416750    0
#> 1702  0X9817       Site       356         512 6.953125e-01  1.1850810792    0
#> 1703  0X9890       Site       520         768 6.770833e-01  0.3694507531    0
#> 1704  0X9942       Site       336         512 6.562500e-01 -0.7079742118    0
#> 1705   0X100       Site         1           4 2.500000e-01  0.0482590268    0
#> 1706  0X1190       Site         1           3 3.333333e-01  0.3900730693    0
#> 1707  0X1284       Site         4          15 2.666667e-01  0.2492085426    0
#> 1708  0X1347       Site         3          11 2.727273e-01  0.2619115928    0
#> 1709  0X1437       Site         2          12 1.666667e-01 -0.6129719660    0
#> 1710  0X1496       Site         0           1 0.000000e+00            NA   NA
#> 1711  0X1629       Site         2           6 3.333333e-01  0.5516466249    0
#> 1712  0X1675       Site         6          10 6.000000e-01  2.7469519601    1
#> 1713  0X1691       Site         0           3 0.000000e+00 -1.0030450353    0
#> 1714  0X1781       Site         2           3 6.666667e-01  1.7831911739    0
#> 1715  0X1799       Site         1           2 5.000000e-01            NA   NA
#> 1716  0X1803       Site         2           6 3.333333e-01  0.5516466249    0
#> 1717  0X1823       Site         0           4 0.000000e+00 -1.1582166423    0
#> 1718  0X1907       Site         0           1 0.000000e+00            NA   NA
#> 1719  0X1946       Site         1           4 2.500000e-01  0.0482590268    0
#> 1720  0X2137       Site         3           6 5.000000e-01  1.5367298836    0
#> 1721  0X2164       Site         0           1 0.000000e+00            NA   NA
#> 1722  0X2330       Site         0           2 0.000000e+00            NA   NA
#> 1723  0X2353       Site         1           3 3.333333e-01  0.3900730693    0
#> 1724  0X2373       Site         2           4 5.000000e-01  1.2547346958    0
#> 1725  0X2477       Site         3          12 2.500000e-01  0.0835870863    0
#> 1726  0X2479       Site         1           6 1.666667e-01 -0.4334366338    0
#> 1727  0X2483       Site         0           1 0.000000e+00            NA   NA
#> 1728  0X2516       Site         3          19 1.578947e-01 -0.8635676432    0
#> 1729  0X2628       Site         1          15 6.666667e-02 -1.6198555269    0
#> 1730  0X2689       Site         0           1 0.000000e+00            NA   NA
#> 1731  0X2775       Site         6          15 4.000000e-01  1.4952512556    0
#> 1732  0X2801       Site         2          10 2.000000e-01 -0.3052168845    0
#> 1733  0X2807       Site         1           6 1.666667e-01 -0.4334366338    0
#> 1734  0X2811       Site         1           3 3.333333e-01  0.3900730693    0
#> 1735  0X3017       Site         3          17 1.764706e-01 -0.6320447938    0
#> 1736  0X3315       Site         2          10 2.000000e-01 -0.3052168845    0
#> 1737   0X347       Site         2           7 2.857143e-01  0.2918431619    0
#> 1738  0X3497       Site         0           4 0.000000e+00 -1.1582166423    0
#> 1739  0X3560       Site         0           7 0.000000e+00 -1.5321765999    0
#> 1740  0X3599       Site         4          15 2.666667e-01  0.2492085426    0
#> 1741  0X3606       Site         3           5 6.000000e-01  1.9423883586    0
#> 1742  0X3651       Site         2           6 3.333333e-01  0.5516466249    0
#> 1743  0X3685       Site         2           5 4.000000e-01  0.8632837149    0
#> 1744  0X3706       Site         0           2 0.000000e+00            NA   NA
#> 1745  0X3816       Site         3           7 4.285714e-01  1.2038530428    0
#> 1746  0X3849       Site         1           3 3.333333e-01  0.3900730693    0
#> 1747  0X3869       Site         5          17 2.941176e-01  0.5384085281    0
#> 1748  0X3912       Site         0           2 0.000000e+00            NA   NA
#> 1749  0X3931       Site         1          10 1.000000e-01 -1.0682590956    0
#> 1750  0X3944       Site         0           4 0.000000e+00 -1.1582166423    0
#> 1751  0X3960       Site         0           4 0.000000e+00 -1.1582166423    0
#> 1752  0X4081       Site         1           7 1.428571e-01 -0.6201667190    0
#> 1753  0X4119       Site         0           3 0.000000e+00 -1.0030450353    0
#> 1754   0X412       Site         4          14 2.857143e-01  0.4127285576    0
#> 1755  0X4126       Site         3          10 3.000000e-01  0.4578253267    0
#> 1756  0X4180       Site         2           6 3.333333e-01  0.5516466249    0
#> 1757  0X4326       Site         1           7 1.428571e-01 -0.6201667190    0
#> 1758  0X4334       Site         4          11 3.636364e-01  0.9894437952    0
#> 1759  0X4349       Site         4          16 2.500000e-01  0.0965180535    0
#> 1760  0X4537       Site         3           9 3.333333e-01  0.6756263747    0
#> 1761  0X4618       Site         2          10 2.000000e-01 -0.3052168845    0
#> 1762  0X4731       Site         1           5 2.000000e-01 -0.2158209287    0
#> 1763   0X483       Site         1           1 1.000000e+00            NA   NA
#> 1764  0X4903       Site         4          19 2.105263e-01 -0.3099986411    0
#> 1765  0X4936       Site         1           4 2.500000e-01  0.0482590268    0
#> 1766  0X4982       Site         3           6 5.000000e-01  1.5367298836    0
#> 1767  0X5156       Site         2           4 5.000000e-01  1.2547346958    0
#> 1768  0X5157       Site         0           3 0.000000e+00 -1.0030450353    0
#> 1769  0X5236       Site         0           1 0.000000e+00            NA   NA
#> 1770  0X5551       Site         5          17 2.941176e-01  0.5384085281    0
#> 1771  0X5565       Site         2          14 1.428571e-01 -0.8770481850    0
#> 1772  0X5617       Site         0           3 0.000000e+00 -1.0030450353    0
#> 1773  0X5650       Site         0           3 0.000000e+00 -1.0030450353    0
#> 1774   0X583       Site         1           4 2.500000e-01  0.0482590268    0
#> 1775  0X5873       Site         0           6 0.000000e+00 -1.4185198926    0
#> 1776  0X5899       Site         0           9 0.000000e+00 -1.7373249634    0
#> 1777  0X5900       Site         1          11 9.090909e-02 -1.1931528118    0
#> 1778  0X5934       Site         2           3 6.666667e-01  1.7831911739    0
#> 1779  0X5988       Site         2           5 4.000000e-01  0.8632837149    0
#> 1780  0X5993       Site         0           7 0.000000e+00 -1.5321765999    0
#> 1781   0X613       Site         2           2 1.000000e+00            NA   NA
#> 1782  0X6289       Site         3          14 2.142857e-01 -0.2321598137    0
#> 1783  0X6329       Site         0           4 0.000000e+00 -1.1582166423    0
#> 1784  0X6353       Site         3           4 7.500000e-01  2.4612103648    1
#> 1785  0X6370       Site         1           7 1.428571e-01 -0.6201667190    0
#> 1786  0X6457       Site         0           1 0.000000e+00            NA   NA
#> 1787  0X6509       Site         1           6 1.666667e-01 -0.4334366338    0
#> 1788  0X6555       Site         1           3 3.333333e-01  0.3900730693    0
#> 1789  0X6577       Site         1           3 3.333333e-01  0.3900730693    0
#> 1790  0X6634       Site         2           4 5.000000e-01  1.2547346958    0
#> 1791  0X6662       Site         1           2 5.000000e-01            NA   NA
#> 1792  0X6711       Site         6          18 3.333333e-01  0.9554799821    0
#> 1793  0X6717       Site         0           4 0.000000e+00 -1.1582166423    0
#> 1794  0X6725       Site         1           2 5.000000e-01            NA   NA
#> 1795  0X6736       Site         1           1 1.000000e+00            NA   NA
#> 1796  0X6747       Site         2          11 1.818182e-01 -0.4656206095    0
#> 1797  0X6786       Site         2           4 5.000000e-01  1.2547346958    0
#> 1798  0X6811       Site         0           2 0.000000e+00            NA   NA
#> 1799  0X6847       Site         0          10 0.000000e+00 -1.8313013068    0
#> 1800  0X6907       Site         1          10 1.000000e-01 -1.0682590956    0
#> 1801  0X7039       Site         0           2 0.000000e+00            NA   NA
#> 1802  0X7044       Site         1           7 1.428571e-01 -0.6201667190    0
#> 1803  0X7081       Site         6          16 3.750000e-01  1.3029937226    0
#> 1804   0X712       Site         0           1 0.000000e+00            NA   NA
#> 1805  0X7203       Site         2          10 2.000000e-01 -0.3052168845    0
#> 1806  0X7219       Site         1           3 3.333333e-01  0.3900730693    0
#> 1807  0X7225       Site         3          12 2.500000e-01  0.0835870863    0
#> 1808  0X7261       Site         3          10 3.000000e-01  0.4578253267    0
#> 1809   0X728       Site         1           6 1.666667e-01 -0.4334366338    0
#> 1810  0X7281       Site         3           7 4.285714e-01  1.2038530428    0
#> 1811  0X7507       Site         3           8 3.750000e-01  0.9213556971    0
#> 1812  0X7589       Site         0           2 0.000000e+00            NA   NA
#> 1813  0X7633       Site         6          12 5.000000e-01  2.1732642432    1
#> 1814  0X7654       Site         0           5 0.000000e+00 -1.2949255724    0
#> 1815  0X7658       Site         2           2 1.000000e+00            NA   NA
#> 1816  0X7680       Site         5          14 3.571429e-01  1.0576169289    0
#> 1817   0X775       Site         0           1 0.000000e+00            NA   NA
#> 1818  0X7759       Site         0           6 0.000000e+00 -1.4185198926    0
#> 1819  0X7772       Site         4          14 2.857143e-01  0.4127285576    0
#> 1820  0X7835       Site         1           7 1.428571e-01 -0.6201667190    0
#> 1821  0X7847       Site         0           1 0.000000e+00            NA   NA
#> 1822  0X7893       Site         3          13 2.307692e-01 -0.0803078748    0
#> 1823  0X7942       Site         1           3 3.333333e-01  0.3900730693    0
#> 1824  0X8026       Site         0           4 0.000000e+00 -1.1582166423    0
#> 1825  0X8090       Site         2          14 1.428571e-01 -0.8770481850    0
#> 1826  0X8109       Site         0           4 0.000000e+00 -1.1582166423    0
#> 1827  0X8116       Site         2          13 1.538462e-01 -0.7495401652    0
#> 1828  0X8275       Site         1           3 3.333333e-01  0.3900730693    0
#> 1829  0X8279       Site         1           2 5.000000e-01            NA   NA
#> 1830   0X838       Site         1           9 1.111111e-01 -0.9330078507    0
#> 1831  0X8506       Site         1           5 2.000000e-01 -0.2158209287    0
#> 1832  0X8581       Site         0           2 0.000000e+00            NA   NA
#> 1833  0X8676       Site         0           2 0.000000e+00            NA   NA
#> 1834  0X8746       Site         2           6 3.333333e-01  0.5516466249    0
#> 1835  0X8761       Site         1           1 1.000000e+00            NA   NA
#> 1836  0X8868       Site         2          10 2.000000e-01 -0.3052168845    0
#> 1837  0X8881       Site         2           5 4.000000e-01  0.8632837149    0
#> 1838  0X9034       Site         1           2 5.000000e-01            NA   NA
#> 1839  0X9152       Site         1           2 5.000000e-01            NA   NA
#> 1840  0X9166       Site         2          12 1.666667e-01 -0.6129719660    0
#> 1841  0X9252       Site         2          13 1.538462e-01 -0.7495401652    0
#> 1842  0X9289       Site         2           4 5.000000e-01  1.2547346958    0
#> 1843   0X933       Site         3           8 3.750000e-01  0.9213556971    0
#> 1844  0X9377       Site         2          14 1.428571e-01 -0.8770481850    0
#> 1845  0X9392       Site         3          15 2.000000e-01 -0.3738128139    0
#> 1846  0X9451       Site         1           4 2.500000e-01  0.0482590268    0
#> 1847  0X9490       Site         3          18 1.666667e-01 -0.7507342717    0
#> 1848  0X9587       Site         2           5 4.000000e-01  0.8632837149    0
#> 1849  0X9626       Site         1           8 1.250000e-01 -0.7848585568    0
#> 1850  0X9817       Site         1           3 3.333333e-01  0.3900730693    0
#> 1851  0X9890       Site         1           3 3.333333e-01  0.3900730693    0
#> 1852  0X9942       Site         1           3 3.333333e-01  0.3900730693    0
#> 1853   0X100       Site         6           6 1.000000e+00            NA   NA
#> 1854  0X1284       Site       119         125 9.520000e-01  0.9520000000    0
#> 1855  0X1347       Site        76          78 9.743590e-01            NA   NA
#> 1856  0X1437       Site        87          90 9.666667e-01  0.9666666667    0
#> 1857  0X1629       Site        10          11 9.090909e-01            NA   NA
#> 1858  0X1675       Site        17          19 8.947368e-01            NA   NA
#> 1859  0X1691       Site         6           7 8.571429e-01            NA   NA
#> 1860  0X1799       Site         9           9 1.000000e+00            NA   NA
#> 1861  0X1803       Site        15          15 1.000000e+00            NA   NA
#> 1862  0X1823       Site        18          20 9.000000e-01            NA   NA
#> 1863  0X1907       Site         6           6 1.000000e+00            NA   NA
#> 1864  0X2137       Site         4           4 1.000000e+00            NA   NA
#> 1865  0X2164       Site         4           4 1.000000e+00            NA   NA
#> 1866  0X2330       Site         7           7 1.000000e+00            NA   NA
#> 1867  0X2353       Site        17          17 1.000000e+00            NA   NA
#> 1868  0X2373       Site         4           4 1.000000e+00            NA   NA
#> 1869  0X2477       Site        40          44 9.090909e-01  0.9090909091    0
#> 1870  0X2479       Site        15          17 8.823529e-01            NA   NA
#> 1871  0X2516       Site       168         176 9.545455e-01  0.9545454545    0
#> 1872  0X2628       Site       128         134 9.552239e-01  0.9552238806    0
#> 1873  0X2775       Site        83          87 9.540230e-01  0.9540229885    0
#> 1874  0X2801       Site        86          92 9.347826e-01  0.9347826087    0
#> 1875  0X2807       Site        27          28 9.642857e-01            NA   NA
#> 1876  0X2811       Site         5           5 1.000000e+00            NA   NA
#> 1877  0X3017       Site       158         168 9.404762e-01  0.9404761905    0
#> 1878  0X3315       Site        41          42 9.761905e-01            NA   NA
#> 1879   0X347       Site        59          62 9.516129e-01  0.9516129032    0
#> 1880  0X3497       Site        31          31 1.000000e+00            NA   NA
#> 1881  0X3560       Site        42          43 9.767442e-01            NA   NA
#> 1882  0X3599       Site       111         114 9.736842e-01  0.9736842105    0
#> 1883  0X3606       Site         6           6 1.000000e+00            NA   NA
#> 1884  0X3651       Site        20          21 9.523810e-01            NA   NA
#> 1885  0X3685       Site        32          32 1.000000e+00            NA   NA
#> 1886  0X3706       Site        16          19 8.421053e-01  0.8421052632   -2
#> 1887  0X3816       Site        13          13 1.000000e+00            NA   NA
#> 1888  0X3849       Site        12          12 1.000000e+00            NA   NA
#> 1889  0X3869       Site       118         121 9.752066e-01  0.9752066116    0
#> 1890  0X3931       Site        61          64 9.531250e-01  0.9531250000    0
#> 1891  0X3944       Site        16          19 8.421053e-01  0.8421052632   -2
#> 1892  0X3960       Site        15          17 8.823529e-01            NA   NA
#> 1893  0X4081       Site        18          19 9.473684e-01            NA   NA
#> 1894  0X4119       Site        13          13 1.000000e+00            NA   NA
#> 1895   0X412       Site       149         156 9.551282e-01  0.9551282051    0
#> 1896  0X4126       Site        37          38 9.736842e-01            NA   NA
#> 1897  0X4180       Site        14          14 1.000000e+00            NA   NA
#> 1898  0X4326       Site        30          31 9.677419e-01            NA   NA
#> 1899  0X4334       Site        92          95 9.684211e-01  0.9684210526    0
#> 1900  0X4349       Site        72          74 9.729730e-01            NA   NA
#> 1901  0X4537       Site        33          33 1.000000e+00            NA   NA
#> 1902  0X4618       Site        91          95 9.578947e-01  0.9578947368    0
#> 1903  0X4731       Site        13          13 1.000000e+00            NA   NA
#> 1904  0X4903       Site       121         121 1.000000e+00            NA   NA
#> 1905  0X4936       Site        22          22 1.000000e+00            NA   NA
#> 1906  0X4982       Site        32          32 1.000000e+00            NA   NA
#> 1907  0X5157       Site        23          23 1.000000e+00            NA   NA
#> 1908  0X5236       Site        11          11 1.000000e+00            NA   NA
#> 1909  0X5551       Site       153         160 9.562500e-01  0.9562500000    0
#> 1910  0X5565       Site        65          67 9.701493e-01            NA   NA
#> 1911  0X5617       Site        10          11 9.090909e-01            NA   NA
#> 1912  0X5650       Site        16          16 1.000000e+00            NA   NA
#> 1913   0X583       Site        19          21 9.047619e-01            NA   NA
#> 1914  0X5873       Site        53          56 9.464286e-01  0.9464285714    0
#> 1915  0X5899       Site        68          71 9.577465e-01  0.9577464789    0
#> 1916  0X5900       Site        86          89 9.662921e-01  0.9662921348    0
#> 1917  0X5934       Site        10          11 9.090909e-01            NA   NA
#> 1918  0X5988       Site        21          22 9.545455e-01            NA   NA
#> 1919  0X5993       Site        99         101 9.801980e-01            NA   NA
#> 1920  0X6289       Site       137         140 9.785714e-01  0.9785714286    0
#> 1921  0X6329       Site        16          18 8.888889e-01            NA   NA
#> 1922  0X6370       Site        21          23 9.130435e-01            NA   NA
#> 1923  0X6509       Site        15          15 1.000000e+00            NA   NA
#> 1924  0X6555       Site        10          11 9.090909e-01            NA   NA
#> 1925  0X6577       Site         9           9 1.000000e+00            NA   NA
#> 1926  0X6711       Site        89          90 9.888889e-01            NA   NA
#> 1927  0X6717       Site        19          22 8.636364e-01  0.8636363636   -1
#> 1928  0X6747       Site        94         103 9.126214e-01  0.9126213592    0
#> 1929  0X6786       Site         7           7 1.000000e+00            NA   NA
#> 1930  0X6811       Site        10          11 9.090909e-01            NA   NA
#> 1931  0X6847       Site        88          92 9.565217e-01  0.9565217391    0
#> 1932  0X6907       Site        63          64 9.843750e-01            NA   NA
#> 1933  0X7039       Site         7           8 8.750000e-01            NA   NA
#> 1934  0X7044       Site        37          37 1.000000e+00            NA   NA
#> 1935  0X7081       Site       139         146 9.520548e-01  0.9520547945    0
#> 1936   0X712       Site         5           6 8.333333e-01            NA   NA
#> 1937  0X7203       Site        44          45 9.777778e-01            NA   NA
#> 1938  0X7219       Site         5           5 1.000000e+00            NA   NA
#> 1939  0X7225       Site        93          97 9.587629e-01  0.9587628866    0
#> 1940  0X7261       Site        61          64 9.531250e-01  0.9531250000    0
#> 1941   0X728       Site        12          12 1.000000e+00            NA   NA
#> 1942  0X7281       Site        26          26 1.000000e+00            NA   NA
#> 1943  0X7507       Site        28          28 1.000000e+00            NA   NA
#> 1944  0X7589       Site        14          14 1.000000e+00            NA   NA
#> 1945  0X7633       Site        60          62 9.677419e-01            NA   NA
#> 1946  0X7654       Site         8           9 8.888889e-01            NA   NA
#> 1947  0X7680       Site        80          83 9.638554e-01  0.9638554217    0
#> 1948  0X7759       Site        27          27 1.000000e+00            NA   NA
#> 1949  0X7772       Site        79          83 9.518072e-01  0.9518072289    0
#> 1950  0X7835       Site        28          30 9.333333e-01            NA   NA
#> 1951  0X7893       Site       134         140 9.571429e-01  0.9571428571    0
#> 1952  0X7942       Site        13          13 1.000000e+00            NA   NA
#> 1953  0X8026       Site        21          21 1.000000e+00            NA   NA
#> 1954  0X8090       Site        92          95 9.684211e-01  0.9684210526    0
#> 1955  0X8109       Site        48          49 9.795918e-01            NA   NA
#> 1956  0X8116       Site        80          80 1.000000e+00            NA   NA
#> 1957  0X8275       Site        10          10 1.000000e+00            NA   NA
#> 1958   0X838       Site        92          94 9.787234e-01            NA   NA
#> 1959  0X8506       Site        36          37 9.729730e-01            NA   NA
#> 1960  0X8746       Site        31          31 1.000000e+00            NA   NA
#> 1961  0X8868       Site        61          63 9.682540e-01            NA   NA
#> 1962  0X8881       Site        38          38 1.000000e+00            NA   NA
#> 1963  0X9034       Site         1           1 1.000000e+00            NA   NA
#> 1964  0X9166       Site       122         124 9.838710e-01            NA   NA
#> 1965  0X9252       Site        83          86 9.651163e-01  0.9651162791    0
#> 1966  0X9289       Site         7           8 8.750000e-01            NA   NA
#> 1967   0X933       Site        43          43 1.000000e+00            NA   NA
#> 1968  0X9377       Site       107         109 9.816514e-01            NA   NA
#> 1969  0X9392       Site        74          76 9.736842e-01            NA   NA
#> 1970  0X9451       Site        21          22 9.545455e-01            NA   NA
#> 1971  0X9490       Site       167         178 9.382022e-01  0.9382022472    0
#> 1972  0X9587       Site        21          22 9.545455e-01            NA   NA
#> 1973  0X9626       Site        45          48 9.375000e-01  0.9375000000    0
#> 1974  0X9890       Site        14          14 1.000000e+00            NA   NA
#> 1975  0X9942       Site         9           9 1.000000e+00            NA   NA
#> 1976   0X100       Site         1           3 3.333333e-01  1.0000000000    0
#> 1977  0X1190       Site         1           2 5.000000e-01            NA   NA
#> 1978  0X1284       Site         6          11 5.454545e-01  6.0000000000    2
#> 1979  0X1347       Site         4           8 5.000000e-01  4.0000000000    2
#> 1980  0X1437       Site         4          10 4.000000e-01  4.0000000000    2
#> 1981  0X1496       Site         1           1 1.000000e+00            NA   NA
#> 1982  0X1629       Site         0           4 0.000000e+00  0.0000000000    0
#> 1983  0X1675       Site         3           4 7.500000e-01  3.0000000000    2
#> 1984  0X1691       Site         0           3 0.000000e+00  0.0000000000    0
#> 1985  0X1781       Site         1           1 1.000000e+00            NA   NA
#> 1986  0X1799       Site         0           1 0.000000e+00            NA   NA
#> 1987  0X1803       Site         1           4 2.500000e-01  1.0000000000    0
#> 1988  0X1823       Site         2           4 5.000000e-01  2.0000000000    1
#> 1989  0X1907       Site         1           1 1.000000e+00            NA   NA
#> 1990  0X1946       Site         0           3 0.000000e+00  0.0000000000    0
#> 1991  0X2137       Site         2           3 6.666667e-01  2.0000000000    1
#> 1992  0X2164       Site         0           1 0.000000e+00            NA   NA
#> 1993  0X2330       Site         1           2 5.000000e-01            NA   NA
#> 1994  0X2353       Site         0           2 0.000000e+00            NA   NA
#> 1995  0X2373       Site         2           2 1.000000e+00            NA   NA
#> 1996  0X2477       Site         3           9 3.333333e-01  3.0000000000    2
#> 1997  0X2479       Site         1           5 2.000000e-01  1.0000000000    0
#> 1998  0X2483       Site         0           1 0.000000e+00            NA   NA
#> 1999  0X2516       Site         9          16 5.625000e-01  9.0000000000    2
#> 2000  0X2628       Site         6          14 4.285714e-01  6.0000000000    2
#> 2001  0X2689       Site         0           1 0.000000e+00            NA   NA
#> 2002  0X2775       Site         4           9 4.444444e-01  4.0000000000    2
#> 2003  0X2801       Site         4           8 5.000000e-01  4.0000000000    2
#> 2004  0X2807       Site         2           5 4.000000e-01  2.0000000000    1
#> 2005  0X2811       Site         0           2 0.000000e+00            NA   NA
#> 2006  0X3017       Site         4          14 2.857143e-01  4.0000000000    2
#> 2007  0X3315       Site         5           8 6.250000e-01  5.0000000000    2
#> 2008   0X347       Site         4           5 8.000000e-01  4.0000000000    2
#> 2009  0X3497       Site         0           4 0.000000e+00  0.0000000000    0
#> 2010  0X3560       Site         3           7 4.285714e-01  3.0000000000    2
#> 2011  0X3599       Site         7          11 6.363636e-01  7.0000000000    2
#> 2012  0X3606       Site         1           2 5.000000e-01            NA   NA
#> 2013  0X3651       Site         1           4 2.500000e-01  1.0000000000    0
#> 2014  0X3685       Site         1           3 3.333333e-01  1.0000000000    0
#> 2015  0X3706       Site         0           2 0.000000e+00            NA   NA
#> 2016  0X3816       Site         1           4 2.500000e-01  1.0000000000    0
#> 2017  0X3849       Site         1           2 5.000000e-01            NA   NA
#> 2018  0X3869       Site         3          12 2.500000e-01  3.0000000000    2
#> 2019  0X3912       Site         0           2 0.000000e+00            NA   NA
#> 2020  0X3931       Site         4           9 4.444444e-01  4.0000000000    2
#> 2021  0X3944       Site         0           4 0.000000e+00  0.0000000000    0
#> 2022  0X3960       Site         0           4 0.000000e+00  0.0000000000    0
#> 2023  0X4081       Site         2           6 3.333333e-01  2.0000000000    1
#> 2024  0X4119       Site         1           3 3.333333e-01  1.0000000000    0
#> 2025   0X412       Site         4          10 4.000000e-01  4.0000000000    2
#> 2026  0X4126       Site         5           7 7.142857e-01  5.0000000000    2
#> 2027  0X4180       Site         1           4 2.500000e-01  1.0000000000    0
#> 2028  0X4326       Site         2           6 3.333333e-01  2.0000000000    1
#> 2029  0X4334       Site         3           7 4.285714e-01  3.0000000000    2
#> 2030  0X4349       Site         4          12 3.333333e-01  4.0000000000    2
#> 2031  0X4537       Site         4           6 6.666667e-01  4.0000000000    2
#> 2032  0X4618       Site         2           8 2.500000e-01  2.0000000000    1
#> 2033  0X4731       Site         1           4 2.500000e-01  1.0000000000    0
#> 2034  0X4903       Site         8          15 5.333333e-01  8.0000000000    2
#> 2035  0X4936       Site         1           3 3.333333e-01  1.0000000000    0
#> 2036  0X4982       Site         0           3 0.000000e+00  0.0000000000    0
#> 2037  0X5156       Site         1           2 5.000000e-01            NA   NA
#> 2038  0X5157       Site         1           3 3.333333e-01  1.0000000000    0
#> 2039  0X5236       Site         1           1 1.000000e+00            NA   NA
#> 2040  0X5551       Site         9          12 7.500000e-01  9.0000000000    2
#> 2041  0X5565       Site         3          12 2.500000e-01  3.0000000000    2
#> 2042  0X5617       Site         0           3 0.000000e+00  0.0000000000    0
#> 2043  0X5650       Site         1           3 3.333333e-01  1.0000000000    0
#> 2044   0X583       Site         1           3 3.333333e-01  1.0000000000    0
#> 2045  0X5873       Site         2           6 3.333333e-01  2.0000000000    1
#> 2046  0X5899       Site         3           9 3.333333e-01  3.0000000000    2
#> 2047  0X5900       Site         3          10 3.000000e-01  3.0000000000    2
#> 2048  0X5934       Site         0           1 0.000000e+00            NA   NA
#> 2049  0X5988       Site         2           3 6.666667e-01  2.0000000000    1
#> 2050  0X5993       Site         2           7 2.857143e-01  2.0000000000    1
#> 2051  0X6289       Site         7          11 6.363636e-01  7.0000000000    2
#> 2052  0X6329       Site         2           4 5.000000e-01  2.0000000000    1
#> 2053  0X6353       Site         0           1 0.000000e+00            NA   NA
#> 2054  0X6370       Site         2           6 3.333333e-01  2.0000000000    1
#> 2055  0X6457       Site         1           1 1.000000e+00            NA   NA
#> 2056  0X6509       Site         2           5 4.000000e-01  2.0000000000    1
#> 2057  0X6555       Site         0           2 0.000000e+00            NA   NA
#> 2058  0X6577       Site         0           2 0.000000e+00            NA   NA
#> 2059  0X6634       Site         1           2 5.000000e-01            NA   NA
#> 2060  0X6662       Site         0           1 0.000000e+00            NA   NA
#> 2061  0X6711       Site         6          12 5.000000e-01  6.0000000000    2
#> 2062  0X6717       Site         2           4 5.000000e-01  2.0000000000    1
#> 2063  0X6725       Site         0           1 0.000000e+00            NA   NA
#> 2064  0X6747       Site         4           9 4.444444e-01  4.0000000000    2
#> 2065  0X6786       Site         0           2 0.000000e+00            NA   NA
#> 2066  0X6811       Site         0           2 0.000000e+00            NA   NA
#> 2067  0X6847       Site         6          10 6.000000e-01  6.0000000000    2
#> 2068  0X6907       Site         4           9 4.444444e-01  4.0000000000    2
#> 2069  0X7039       Site         1           2 5.000000e-01            NA   NA
#> 2070  0X7044       Site         2           6 3.333333e-01  2.0000000000    1
#> 2071  0X7081       Site         5          10 5.000000e-01  5.0000000000    2
#> 2072   0X712       Site         0           1 0.000000e+00            NA   NA
#> 2073  0X7203       Site         0           8 0.000000e+00  0.0000000000    0
#> 2074  0X7219       Site         0           2 0.000000e+00            NA   NA
#> 2075  0X7225       Site         2           9 2.222222e-01  2.0000000000    1
#> 2076  0X7261       Site         5           7 7.142857e-01  5.0000000000    2
#> 2077   0X728       Site         1           5 2.000000e-01  1.0000000000    0
#> 2078  0X7281       Site         1           4 2.500000e-01  1.0000000000    0
#> 2079  0X7507       Site         2           5 4.000000e-01  2.0000000000    1
#> 2080  0X7589       Site         0           2 0.000000e+00            NA   NA
#> 2081  0X7633       Site         2           6 3.333333e-01  2.0000000000    1
#> 2082  0X7654       Site         0           5 0.000000e+00  0.0000000000    0
#> 2083  0X7680       Site         2           9 2.222222e-01  2.0000000000    1
#> 2084   0X775       Site         0           1 0.000000e+00            NA   NA
#> 2085  0X7759       Site         2           6 3.333333e-01  2.0000000000    1
#> 2086  0X7772       Site         3          10 3.000000e-01  3.0000000000    2
#> 2087  0X7835       Site         4           6 6.666667e-01  4.0000000000    2
#> 2088  0X7847       Site         1           1 1.000000e+00            NA   NA
#> 2089  0X7893       Site         6          10 6.000000e-01  6.0000000000    2
#> 2090  0X7942       Site         2           2 1.000000e+00            NA   NA
#> 2091  0X8026       Site         1           4 2.500000e-01  1.0000000000    0
#> 2092  0X8090       Site         4          12 3.333333e-01  4.0000000000    2
#> 2093  0X8109       Site         2           4 5.000000e-01  2.0000000000    1
#> 2094  0X8116       Site         1          11 9.090909e-02  1.0000000000    0
#> 2095  0X8275       Site         2           2 1.000000e+00            NA   NA
#> 2096  0X8279       Site         1           1 1.000000e+00            NA   NA
#> 2097   0X838       Site         5           8 6.250000e-01  5.0000000000    2
#> 2098  0X8506       Site         1           4 2.500000e-01  1.0000000000    0
#> 2099  0X8581       Site         0           2 0.000000e+00            NA   NA
#> 2100  0X8676       Site         2           2 1.000000e+00            NA   NA
#> 2101  0X8746       Site         2           4 5.000000e-01  2.0000000000    1
#> 2102  0X8868       Site         6           8 7.500000e-01  6.0000000000    2
#> 2103  0X8881       Site         2           3 6.666667e-01  2.0000000000    1
#> 2104  0X9034       Site         0           1 0.000000e+00            NA   NA
#> 2105  0X9152       Site         0           1 0.000000e+00            NA   NA
#> 2106  0X9166       Site         5          10 5.000000e-01  5.0000000000    2
#> 2107  0X9252       Site         6          11 5.454545e-01  6.0000000000    2
#> 2108  0X9289       Site         0           2 0.000000e+00            NA   NA
#> 2109   0X933       Site         2           5 4.000000e-01  2.0000000000    1
#> 2110  0X9377       Site         3          12 2.500000e-01  3.0000000000    2
#> 2111  0X9392       Site         5          12 4.166667e-01  5.0000000000    2
#> 2112  0X9451       Site         0           3 0.000000e+00  0.0000000000    0
#> 2113  0X9490       Site         8          15 5.333333e-01  8.0000000000    2
#> 2114  0X9587       Site         3           3 1.000000e+00  3.0000000000    2
#> 2115  0X9626       Site         2           7 2.857143e-01  2.0000000000    1
#> 2116  0X9817       Site         0           2 0.000000e+00            NA   NA
#> 2117  0X9890       Site         1           2 5.000000e-01            NA   NA
#> 2118  0X9942       Site         0           2 0.000000e+00            NA   NA
#> 2119   0X100       Site         0           3 0.000000e+00  0.0000000000    0
#> 2120  0X1190       Site         0           2 0.000000e+00  0.0000000000    0
#> 2121  0X1284       Site         0          11 0.000000e+00  0.0000000000    0
#> 2122  0X1347       Site         0           8 0.000000e+00  0.0000000000    0
#> 2123  0X1437       Site         0          10 0.000000e+00  0.0000000000    0
#> 2124  0X1496       Site         0           1 0.000000e+00  0.0000000000    0
#> 2125  0X1629       Site         0           4 0.000000e+00  0.0000000000    0
#> 2126  0X1675       Site         0           4 0.000000e+00  0.0000000000    0
#> 2127  0X1691       Site         0           3 0.000000e+00  0.0000000000    0
#> 2128  0X1781       Site         0           1 0.000000e+00  0.0000000000    0
#> 2129  0X1799       Site         0           1 0.000000e+00  0.0000000000    0
#> 2130  0X1803       Site         0           4 0.000000e+00  0.0000000000    0
#> 2131  0X1823       Site         0           4 0.000000e+00  0.0000000000    0
#> 2132  0X1907       Site         0           1 0.000000e+00  0.0000000000    0
#> 2133  0X1946       Site         0           3 0.000000e+00  0.0000000000    0
#> 2134  0X2137       Site         1           3 3.333333e-01  1.0000000000    1
#> 2135  0X2164       Site         0           1 0.000000e+00  0.0000000000    0
#> 2136  0X2330       Site         0           2 0.000000e+00  0.0000000000    0
#> 2137  0X2353       Site         0           2 0.000000e+00  0.0000000000    0
#> 2138  0X2373       Site         0           2 0.000000e+00  0.0000000000    0
#> 2139  0X2477       Site         1           9 1.111111e-01  1.0000000000    1
#> 2140  0X2479       Site         0           5 0.000000e+00  0.0000000000    0
#> 2141  0X2483       Site         0           1 0.000000e+00  0.0000000000    0
#> 2142  0X2516       Site         0          16 0.000000e+00  0.0000000000    0
#> 2143  0X2628       Site         0          14 0.000000e+00  0.0000000000    0
#> 2144  0X2689       Site         0           1 0.000000e+00  0.0000000000    0
#> 2145  0X2775       Site         0           9 0.000000e+00  0.0000000000    0
#> 2146  0X2801       Site         0           8 0.000000e+00  0.0000000000    0
#> 2147  0X2807       Site         0           5 0.000000e+00  0.0000000000    0
#> 2148  0X2811       Site         0           2 0.000000e+00  0.0000000000    0
#> 2149  0X3017       Site         0          14 0.000000e+00  0.0000000000    0
#> 2150  0X3315       Site         1           8 1.250000e-01  1.0000000000    1
#> 2151   0X347       Site         0           5 0.000000e+00  0.0000000000    0
#> 2152  0X3497       Site         0           4 0.000000e+00  0.0000000000    0
#> 2153  0X3560       Site         0           7 0.000000e+00  0.0000000000    0
#> 2154  0X3599       Site         0          11 0.000000e+00  0.0000000000    0
#> 2155  0X3606       Site         0           2 0.000000e+00  0.0000000000    0
#> 2156  0X3651       Site         0           4 0.000000e+00  0.0000000000    0
#> 2157  0X3685       Site         0           3 0.000000e+00  0.0000000000    0
#> 2158  0X3706       Site         0           2 0.000000e+00  0.0000000000    0
#> 2159  0X3816       Site         0           4 0.000000e+00  0.0000000000    0
#> 2160  0X3849       Site         0           2 0.000000e+00  0.0000000000    0
#> 2161  0X3869       Site         0          12 0.000000e+00  0.0000000000    0
#> 2162  0X3912       Site         0           2 0.000000e+00  0.0000000000    0
#> 2163  0X3931       Site         0           9 0.000000e+00  0.0000000000    0
#> 2164  0X3944       Site         0           4 0.000000e+00  0.0000000000    0
#> 2165  0X3960       Site         0           4 0.000000e+00  0.0000000000    0
#> 2166  0X4081       Site         0           6 0.000000e+00  0.0000000000    0
#> 2167  0X4119       Site         0           3 0.000000e+00  0.0000000000    0
#> 2168   0X412       Site         1          10 1.000000e-01  1.0000000000    1
#> 2169  0X4126       Site         0           7 0.000000e+00  0.0000000000    0
#> 2170  0X4180       Site         0           4 0.000000e+00  0.0000000000    0
#> 2171  0X4326       Site         0           6 0.000000e+00  0.0000000000    0
#> 2172  0X4334       Site         0           7 0.000000e+00  0.0000000000    0
#> 2173  0X4349       Site         0          12 0.000000e+00  0.0000000000    0
#> 2174  0X4537       Site         0           6 0.000000e+00  0.0000000000    0
#> 2175  0X4618       Site         0           8 0.000000e+00  0.0000000000    0
#> 2176  0X4731       Site         0           4 0.000000e+00  0.0000000000    0
#> 2177  0X4903       Site         1          15 6.666667e-02  1.0000000000    1
#> 2178  0X4936       Site         0           3 0.000000e+00  0.0000000000    0
#> 2179  0X4982       Site         0           3 0.000000e+00  0.0000000000    0
#> 2180  0X5156       Site         0           2 0.000000e+00  0.0000000000    0
#> 2181  0X5157       Site         0           3 0.000000e+00  0.0000000000    0
#> 2182  0X5236       Site         0           1 0.000000e+00  0.0000000000    0
#> 2183  0X5551       Site         1          12 8.333333e-02  1.0000000000    1
#> 2184  0X5565       Site         0          12 0.000000e+00  0.0000000000    0
#> 2185  0X5617       Site         0           3 0.000000e+00  0.0000000000    0
#> 2186  0X5650       Site         0           3 0.000000e+00  0.0000000000    0
#> 2187   0X583       Site         0           3 0.000000e+00  0.0000000000    0
#> 2188  0X5873       Site         0           6 0.000000e+00  0.0000000000    0
#> 2189  0X5899       Site         0           9 0.000000e+00  0.0000000000    0
#> 2190  0X5900       Site         0          10 0.000000e+00  0.0000000000    0
#> 2191  0X5934       Site         0           1 0.000000e+00  0.0000000000    0
#> 2192  0X5988       Site         0           3 0.000000e+00  0.0000000000    0
#> 2193  0X5993       Site         0           7 0.000000e+00  0.0000000000    0
#> 2194  0X6289       Site         0          11 0.000000e+00  0.0000000000    0
#> 2195  0X6329       Site         0           4 0.000000e+00  0.0000000000    0
#> 2196  0X6353       Site         0           1 0.000000e+00  0.0000000000    0
#> 2197  0X6370       Site         0           6 0.000000e+00  0.0000000000    0
#> 2198  0X6457       Site         0           1 0.000000e+00  0.0000000000    0
#> 2199  0X6509       Site         0           5 0.000000e+00  0.0000000000    0
#> 2200  0X6555       Site         0           2 0.000000e+00  0.0000000000    0
#> 2201  0X6577       Site         0           2 0.000000e+00  0.0000000000    0
#> 2202  0X6634       Site         0           2 0.000000e+00  0.0000000000    0
#> 2203  0X6662       Site         0           1 0.000000e+00  0.0000000000    0
#> 2204  0X6711       Site         0          12 0.000000e+00  0.0000000000    0
#> 2205  0X6717       Site         0           4 0.000000e+00  0.0000000000    0
#> 2206  0X6725       Site         0           1 0.000000e+00  0.0000000000    0
#> 2207  0X6747       Site         0           9 0.000000e+00  0.0000000000    0
#> 2208  0X6786       Site         0           2 0.000000e+00  0.0000000000    0
#> 2209  0X6811       Site         0           2 0.000000e+00  0.0000000000    0
#> 2210  0X6847       Site         0          10 0.000000e+00  0.0000000000    0
#> 2211  0X6907       Site         0           9 0.000000e+00  0.0000000000    0
#> 2212  0X7039       Site         0           2 0.000000e+00  0.0000000000    0
#> 2213  0X7044       Site         1           6 1.666667e-01  1.0000000000    1
#> 2214  0X7081       Site         1          10 1.000000e-01  1.0000000000    1
#> 2215   0X712       Site         0           1 0.000000e+00  0.0000000000    0
#> 2216  0X7203       Site         1           8 1.250000e-01  1.0000000000    1
#> 2217  0X7219       Site         0           2 0.000000e+00  0.0000000000    0
#> 2218  0X7225       Site         0           9 0.000000e+00  0.0000000000    0
#> 2219  0X7261       Site         0           7 0.000000e+00  0.0000000000    0
#> 2220   0X728       Site         0           5 0.000000e+00  0.0000000000    0
#> 2221  0X7281       Site         0           4 0.000000e+00  0.0000000000    0
#> 2222  0X7507       Site         0           5 0.000000e+00  0.0000000000    0
#> 2223  0X7589       Site         0           2 0.000000e+00  0.0000000000    0
#> 2224  0X7633       Site         0           6 0.000000e+00  0.0000000000    0
#> 2225  0X7654       Site         0           5 0.000000e+00  0.0000000000    0
#> 2226  0X7680       Site         0           9 0.000000e+00  0.0000000000    0
#> 2227   0X775       Site         0           1 0.000000e+00  0.0000000000    0
#> 2228  0X7759       Site         0           6 0.000000e+00  0.0000000000    0
#> 2229  0X7772       Site         0          10 0.000000e+00  0.0000000000    0
#> 2230  0X7835       Site         0           6 0.000000e+00  0.0000000000    0
#> 2231  0X7847       Site         0           1 0.000000e+00  0.0000000000    0
#> 2232  0X7893       Site         0          10 0.000000e+00  0.0000000000    0
#> 2233  0X7942       Site         0           2 0.000000e+00  0.0000000000    0
#> 2234  0X8026       Site         0           4 0.000000e+00  0.0000000000    0
#> 2235  0X8090       Site         0          12 0.000000e+00  0.0000000000    0
#> 2236  0X8109       Site         0           4 0.000000e+00  0.0000000000    0
#> 2237  0X8116       Site         0          11 0.000000e+00  0.0000000000    0
#> 2238  0X8275       Site         0           2 0.000000e+00  0.0000000000    0
#> 2239  0X8279       Site         0           1 0.000000e+00  0.0000000000    0
#> 2240   0X838       Site         0           8 0.000000e+00  0.0000000000    0
#> 2241  0X8506       Site         0           4 0.000000e+00  0.0000000000    0
#> 2242  0X8581       Site         0           2 0.000000e+00  0.0000000000    0
#> 2243  0X8676       Site         0           2 0.000000e+00  0.0000000000    0
#> 2244  0X8746       Site         0           4 0.000000e+00  0.0000000000    0
#> 2245  0X8868       Site         0           8 0.000000e+00  0.0000000000    0
#> 2246  0X8881       Site         0           3 0.000000e+00  0.0000000000    0
#> 2247  0X9034       Site         0           1 0.000000e+00  0.0000000000    0
#> 2248  0X9152       Site         0           1 0.000000e+00  0.0000000000    0
#> 2249  0X9166       Site         0          10 0.000000e+00  0.0000000000    0
#> 2250  0X9252       Site         1          11 9.090909e-02  1.0000000000    1
#> 2251  0X9289       Site         0           2 0.000000e+00  0.0000000000    0
#> 2252   0X933       Site         0           5 0.000000e+00  0.0000000000    0
#> 2253  0X9377       Site         0          12 0.000000e+00  0.0000000000    0
#> 2254  0X9392       Site         0          12 0.000000e+00  0.0000000000    0
#> 2255  0X9451       Site         0           3 0.000000e+00  0.0000000000    0
#> 2256  0X9490       Site         1          15 6.666667e-02  1.0000000000    1
#> 2257  0X9587       Site         0           3 0.000000e+00  0.0000000000    0
#> 2258  0X9626       Site         0           7 0.000000e+00  0.0000000000    0
#> 2259  0X9817       Site         0           2 0.000000e+00  0.0000000000    0
#> 2260  0X9890       Site         0           2 0.000000e+00  0.0000000000    0
#> 2261  0X9942       Site         0           2 0.000000e+00  0.0000000000    0
#> 2262   0X100       Site         0           3 0.000000e+00  0.0000000000    0
#> 2263  0X1190       Site         0           2 0.000000e+00  0.0000000000    0
#> 2264  0X1284       Site         1          11 9.090909e-02  1.0000000000    1
#> 2265  0X1347       Site         0           8 0.000000e+00  0.0000000000    0
#> 2266  0X1437       Site         0          10 0.000000e+00  0.0000000000    0
#> 2267  0X1496       Site         0           1 0.000000e+00  0.0000000000    0
#> 2268  0X1629       Site         1           4 2.500000e-01  1.0000000000    1
#> 2269  0X1675       Site         0           4 0.000000e+00  0.0000000000    0
#> 2270  0X1691       Site         0           3 0.000000e+00  0.0000000000    0
#> 2271  0X1781       Site         0           1 0.000000e+00  0.0000000000    0
#> 2272  0X1799       Site         0           1 0.000000e+00  0.0000000000    0
#> 2273  0X1803       Site         0           4 0.000000e+00  0.0000000000    0
#> 2274  0X1823       Site         0           4 0.000000e+00  0.0000000000    0
#> 2275  0X1907       Site         0           1 0.000000e+00  0.0000000000    0
#> 2276  0X1946       Site         1           3 3.333333e-01  1.0000000000    1
#> 2277  0X2137       Site         1           3 3.333333e-01  1.0000000000    1
#> 2278  0X2164       Site         0           1 0.000000e+00  0.0000000000    0
#> 2279  0X2330       Site         0           2 0.000000e+00  0.0000000000    0
#> 2280  0X2353       Site         0           2 0.000000e+00  0.0000000000    0
#> 2281  0X2373       Site         0           2 0.000000e+00  0.0000000000    0
#> 2282  0X2477       Site         2           9 2.222222e-01  2.0000000000    2
#> 2283  0X2479       Site         0           5 0.000000e+00  0.0000000000    0
#> 2284  0X2483       Site         0           1 0.000000e+00  0.0000000000    0
#> 2285  0X2516       Site         4          16 2.500000e-01  4.0000000000    2
#> 2286  0X2628       Site         1          14 7.142857e-02  1.0000000000    1
#> 2287  0X2689       Site         0           1 0.000000e+00  0.0000000000    0
#> 2288  0X2775       Site         1           9 1.111111e-01  1.0000000000    1
#> 2289  0X2801       Site         0           8 0.000000e+00  0.0000000000    0
#> 2290  0X2807       Site         0           5 0.000000e+00  0.0000000000    0
#> 2291  0X2811       Site         0           2 0.000000e+00  0.0000000000    0
#> 2292  0X3017       Site         2          14 1.428571e-01  2.0000000000    2
#> 2293  0X3315       Site         1           8 1.250000e-01  1.0000000000    1
#> 2294   0X347       Site         1           5 2.000000e-01  1.0000000000    1
#> 2295  0X3497       Site         0           4 0.000000e+00  0.0000000000    0
#> 2296  0X3560       Site         1           7 1.428571e-01  1.0000000000    1
#> 2297  0X3599       Site         1          11 9.090909e-02  1.0000000000    1
#> 2298  0X3606       Site         0           2 0.000000e+00  0.0000000000    0
#> 2299  0X3651       Site         1           4 2.500000e-01  1.0000000000    1
#> 2300  0X3685       Site         0           3 0.000000e+00  0.0000000000    0
#> 2301  0X3706       Site         0           2 0.000000e+00  0.0000000000    0
#> 2302  0X3816       Site         0           4 0.000000e+00  0.0000000000    0
#> 2303  0X3849       Site         0           2 0.000000e+00  0.0000000000    0
#> 2304  0X3869       Site         1          12 8.333333e-02  1.0000000000    1
#> 2305  0X3912       Site         0           2 0.000000e+00  0.0000000000    0
#> 2306  0X3931       Site         1           9 1.111111e-01  1.0000000000    1
#> 2307  0X3944       Site         0           4 0.000000e+00  0.0000000000    0
#> 2308  0X3960       Site         2           4 5.000000e-01  2.0000000000    2
#> 2309  0X4081       Site         1           6 1.666667e-01  1.0000000000    1
#> 2310  0X4119       Site         0           3 0.000000e+00  0.0000000000    0
#> 2311   0X412       Site         2          10 2.000000e-01  2.0000000000    2
#> 2312  0X4126       Site         0           7 0.000000e+00  0.0000000000    0
#> 2313  0X4180       Site         0           4 0.000000e+00  0.0000000000    0
#> 2314  0X4326       Site         0           6 0.000000e+00  0.0000000000    0
#> 2315  0X4334       Site         1           7 1.428571e-01  1.0000000000    1
#> 2316  0X4349       Site         0          12 0.000000e+00  0.0000000000    0
#> 2317  0X4537       Site         0           6 0.000000e+00  0.0000000000    0
#> 2318  0X4618       Site         1           8 1.250000e-01  1.0000000000    1
#> 2319  0X4731       Site         0           4 0.000000e+00  0.0000000000    0
#> 2320  0X4903       Site         1          15 6.666667e-02  1.0000000000    1
#> 2321  0X4936       Site         1           3 3.333333e-01  1.0000000000    1
#> 2322  0X4982       Site         0           3 0.000000e+00  0.0000000000    0
#> 2323  0X5156       Site         0           2 0.000000e+00  0.0000000000    0
#> 2324  0X5157       Site         1           3 3.333333e-01  1.0000000000    1
#> 2325  0X5236       Site         0           1 0.000000e+00  0.0000000000    0
#> 2326  0X5551       Site         2          12 1.666667e-01  2.0000000000    2
#> 2327  0X5565       Site         1          12 8.333333e-02  1.0000000000    1
#> 2328  0X5617       Site         0           3 0.000000e+00  0.0000000000    0
#> 2329  0X5650       Site         0           3 0.000000e+00  0.0000000000    0
#> 2330   0X583       Site         0           3 0.000000e+00  0.0000000000    0
#> 2331  0X5873       Site         1           6 1.666667e-01  1.0000000000    1
#> 2332  0X5899       Site         2           9 2.222222e-01  2.0000000000    2
#> 2333  0X5900       Site         0          10 0.000000e+00  0.0000000000    0
#> 2334  0X5934       Site         0           1 0.000000e+00  0.0000000000    0
#> 2335  0X5988       Site         0           3 0.000000e+00  0.0000000000    0
#> 2336  0X5993       Site         0           7 0.000000e+00  0.0000000000    0
#> 2337  0X6289       Site         0          11 0.000000e+00  0.0000000000    0
#> 2338  0X6329       Site         0           4 0.000000e+00  0.0000000000    0
#> 2339  0X6353       Site         0           1 0.000000e+00  0.0000000000    0
#> 2340  0X6370       Site         0           6 0.000000e+00  0.0000000000    0
#> 2341  0X6457       Site         0           1 0.000000e+00  0.0000000000    0
#> 2342  0X6509       Site         0           5 0.000000e+00  0.0000000000    0
#> 2343  0X6555       Site         0           2 0.000000e+00  0.0000000000    0
#> 2344  0X6577       Site         0           2 0.000000e+00  0.0000000000    0
#> 2345  0X6634       Site         0           2 0.000000e+00  0.0000000000    0
#> 2346  0X6662       Site         0           1 0.000000e+00  0.0000000000    0
#> 2347  0X6711       Site         1          12 8.333333e-02  1.0000000000    1
#> 2348  0X6717       Site         0           4 0.000000e+00  0.0000000000    0
#> 2349  0X6725       Site         0           1 0.000000e+00  0.0000000000    0
#> 2350  0X6747       Site         1           9 1.111111e-01  1.0000000000    1
#> 2351  0X6786       Site         0           2 0.000000e+00  0.0000000000    0
#> 2352  0X6811       Site         0           2 0.000000e+00  0.0000000000    0
#> 2353  0X6847       Site         0          10 0.000000e+00  0.0000000000    0
#> 2354  0X6907       Site         1           9 1.111111e-01  1.0000000000    1
#> 2355  0X7039       Site         0           2 0.000000e+00  0.0000000000    0
#> 2356  0X7044       Site         0           6 0.000000e+00  0.0000000000    0
#> 2357  0X7081       Site         0          10 0.000000e+00  0.0000000000    0
#> 2358   0X712       Site         0           1 0.000000e+00  0.0000000000    0
#> 2359  0X7203       Site         2           8 2.500000e-01  2.0000000000    2
#> 2360  0X7219       Site         0           2 0.000000e+00  0.0000000000    0
#> 2361  0X7225       Site         1           9 1.111111e-01  1.0000000000    1
#> 2362  0X7261       Site         0           7 0.000000e+00  0.0000000000    0
#> 2363   0X728       Site         0           5 0.000000e+00  0.0000000000    0
#> 2364  0X7281       Site         1           4 2.500000e-01  1.0000000000    1
#> 2365  0X7507       Site         1           5 2.000000e-01  1.0000000000    1
#> 2366  0X7589       Site         0           2 0.000000e+00  0.0000000000    0
#> 2367  0X7633       Site         2           6 3.333333e-01  2.0000000000    2
#> 2368  0X7654       Site         0           5 0.000000e+00  0.0000000000    0
#> 2369  0X7680       Site         2           9 2.222222e-01  2.0000000000    2
#> 2370   0X775       Site         0           1 0.000000e+00  0.0000000000    0
#> 2371  0X7759       Site         0           6 0.000000e+00  0.0000000000    0
#> 2372  0X7772       Site         0          10 0.000000e+00  0.0000000000    0
#> 2373  0X7835       Site         1           6 1.666667e-01  1.0000000000    1
#> 2374  0X7847       Site         0           1 0.000000e+00  0.0000000000    0
#> 2375  0X7893       Site         0          10 0.000000e+00  0.0000000000    0
#> 2376  0X7942       Site         0           2 0.000000e+00  0.0000000000    0
#> 2377  0X8026       Site         0           4 0.000000e+00  0.0000000000    0
#> 2378  0X8090       Site         0          12 0.000000e+00  0.0000000000    0
#> 2379  0X8109       Site         0           4 0.000000e+00  0.0000000000    0
#> 2380  0X8116       Site         0          11 0.000000e+00  0.0000000000    0
#> 2381  0X8275       Site         0           2 0.000000e+00  0.0000000000    0
#> 2382  0X8279       Site         0           1 0.000000e+00  0.0000000000    0
#> 2383   0X838       Site         1           8 1.250000e-01  1.0000000000    1
#> 2384  0X8506       Site         0           4 0.000000e+00  0.0000000000    0
#> 2385  0X8581       Site         0           2 0.000000e+00  0.0000000000    0
#> 2386  0X8676       Site         0           2 0.000000e+00  0.0000000000    0
#> 2387  0X8746       Site         0           4 0.000000e+00  0.0000000000    0
#> 2388  0X8868       Site         0           8 0.000000e+00  0.0000000000    0
#> 2389  0X8881       Site         0           3 0.000000e+00  0.0000000000    0
#> 2390  0X9034       Site         0           1 0.000000e+00  0.0000000000    0
#> 2391  0X9152       Site         0           1 0.000000e+00  0.0000000000    0
#> 2392  0X9166       Site         1          10 1.000000e-01  1.0000000000    1
#> 2393  0X9252       Site         2          11 1.818182e-01  2.0000000000    2
#> 2394  0X9289       Site         0           2 0.000000e+00  0.0000000000    0
#> 2395   0X933       Site         0           5 0.000000e+00  0.0000000000    0
#> 2396  0X9377       Site         2          12 1.666667e-01  2.0000000000    2
#> 2397  0X9392       Site         2          12 1.666667e-01  2.0000000000    2
#> 2398  0X9451       Site         0           3 0.000000e+00  0.0000000000    0
#> 2399  0X9490       Site         4          15 2.666667e-01  4.0000000000    2
#> 2400  0X9587       Site         0           3 0.000000e+00  0.0000000000    0
#> 2401  0X9626       Site         1           7 1.428571e-01  1.0000000000    1
#> 2402  0X9817       Site         0           2 0.000000e+00  0.0000000000    0
#> 2403  0X9890       Site         0           2 0.000000e+00  0.0000000000    0
#> 2404  0X9942       Site         0           2 0.000000e+00  0.0000000000    0
#> 2405   0X100       Site         0          17 0.000000e+00  0.0000000000    0
#> 2406  0X1190       Site         1           9 1.111111e-01  0.1111111111    0
#> 2407  0X1284       Site         4          64 6.250000e-02  0.0625000000    0
#> 2408  0X1347       Site         2          45 4.444444e-02  0.0444444444    0
#> 2409  0X1437       Site         1          53 1.886792e-02  0.0188679245    0
#> 2410  0X1496       Site         0           6 0.000000e+00  0.0000000000    0
#> 2411  0X1629       Site         0          22 0.000000e+00  0.0000000000    0
#> 2412  0X1675       Site         3          23 1.304348e-01  0.1304347826    0
#> 2413  0X1691       Site         1          16 6.250000e-02  0.0625000000    0
#> 2414  0X1781       Site         0           5 0.000000e+00  0.0000000000    0
#> 2415  0X1799       Site         0           6 0.000000e+00  0.0000000000    0
#> 2416  0X1803       Site        14          21 6.666667e-01  0.6666666667    2
#> 2417  0X1823       Site         1          22 4.545455e-02  0.0454545455    0
#> 2418  0X1907       Site         0           6 0.000000e+00  0.0000000000    0
#> 2419  0X1946       Site         1          15 6.666667e-02  0.0666666667    0
#> 2420  0X2137       Site         6          17 3.529412e-01  0.3529411765    2
#> 2421  0X2164       Site         1           5 2.000000e-01  0.2000000000    1
#> 2422  0X2330       Site         5          12 4.166667e-01  0.4166666667    2
#> 2423  0X2353       Site         8          11 7.272727e-01  0.7272727273    2
#> 2424  0X2373       Site         0          11 0.000000e+00  0.0000000000    0
#> 2425  0X2477       Site         4          50 8.000000e-02  0.0800000000    0
#> 2426  0X2479       Site         0          27 0.000000e+00  0.0000000000    0
#> 2427  0X2483       Site         2           5 4.000000e-01  0.4000000000    2
#> 2428  0X2516       Site         3          86 3.488372e-02  0.0348837209    0
#> 2429  0X2628       Site         3          81 3.703704e-02  0.0370370370    0
#> 2430  0X2689       Site         2           5 4.000000e-01  0.4000000000    2
#> 2431  0X2775       Site        11          53 2.075472e-01  0.2075471698    1
#> 2432  0X2801       Site         3          41 7.317073e-02  0.0731707317    0
#> 2433  0X2807       Site         2          30 6.666667e-02  0.0666666667    0
#> 2434  0X2811       Site         4          10 4.000000e-01  0.4000000000    2
#> 2435  0X3017       Site        44          81 5.432099e-01  0.5432098765    2
#> 2436  0X3315       Site         1          48 2.083333e-02  0.0208333333    0
#> 2437   0X347       Site         1          28 3.571429e-02  0.0357142857    0
#> 2438  0X3497       Site         1          24 4.166667e-02  0.0416666667    0
#> 2439  0X3560       Site         2          41 4.878049e-02  0.0487804878    0
#> 2440  0X3599       Site         0          64 0.000000e+00  0.0000000000    0
#> 2441  0X3606       Site         1          12 8.333333e-02  0.0833333333    0
#> 2442  0X3651       Site         2          23 8.695652e-02  0.0869565217    0
#> 2443  0X3685       Site         1          18 5.555556e-02  0.0555555556    0
#> 2444  0X3706       Site         0          10 0.000000e+00  0.0000000000    0
#> 2445  0X3816       Site         2          24 8.333333e-02  0.0833333333    0
#> 2446  0X3849       Site         1          12 8.333333e-02  0.0833333333    0
#> 2447  0X3869       Site         4          68 5.882353e-02  0.0588235294    0
#> 2448  0X3912       Site         1          12 8.333333e-02  0.0833333333    0
#> 2449  0X3931       Site         3          51 5.882353e-02  0.0588235294    0
#> 2450  0X3944       Site         1          23 4.347826e-02  0.0434782609    0
#> 2451  0X3960       Site         6          22 2.727273e-01  0.2727272727    1
#> 2452  0X4081       Site         2          33 6.060606e-02  0.0606060606    0
#> 2453  0X4119       Site         1          17 5.882353e-02  0.0588235294    0
#> 2454   0X412       Site        12          54 2.222222e-01  0.2222222222    1
#> 2455  0X4126       Site         2          39 5.128205e-02  0.0512820513    0
#> 2456  0X4180       Site         0          24 0.000000e+00  0.0000000000    0
#> 2457  0X4326       Site        18          33 5.454545e-01  0.5454545455    2
#> 2458  0X4334       Site         3          38 7.894737e-02  0.0789473684    0
#> 2459  0X4349       Site         2          70 2.857143e-02  0.0285714286    0
#> 2460  0X4537       Site         3          34 8.823529e-02  0.0882352941    0
#> 2461  0X4618       Site         1          46 2.173913e-02  0.0217391304    0
#> 2462  0X4731       Site         1          21 4.761905e-02  0.0476190476    0
#> 2463  0X4903       Site         3          82 3.658537e-02  0.0365853659    0
#> 2464  0X4936       Site         1          17 5.882353e-02  0.0588235294    0
#> 2465  0X4982       Site         0          18 0.000000e+00  0.0000000000    0
#> 2466  0X5156       Site         0          12 0.000000e+00  0.0000000000    0
#> 2467  0X5157       Site         1          17 5.882353e-02  0.0588235294    0
#> 2468  0X5236       Site         0           6 0.000000e+00  0.0000000000    0
#> 2469  0X5551       Site         4          65 6.153846e-02  0.0615384615    0
#> 2470  0X5565       Site        20          69 2.898551e-01  0.2898550725    1
#> 2471  0X5617       Site         1          18 5.555556e-02  0.0555555556    0
#> 2472  0X5650       Site         1          17 5.882353e-02  0.0588235294    0
#> 2473   0X583       Site         1          13 7.692308e-02  0.0769230769    0
#> 2474  0X5873       Site         8          33 2.424242e-01  0.2424242424    1
#> 2475  0X5899       Site         3          52 5.769231e-02  0.0576923077    0
#> 2476  0X5900       Site         2          55 3.636364e-02  0.0363636364    0
#> 2477  0X5934       Site         4           6 6.666667e-01  0.6666666667    2
#> 2478  0X5988       Site         2          18 1.111111e-01  0.1111111111    0
#> 2479  0X5993       Site         1          41 2.439024e-02  0.0243902439    0
#> 2480  0X6289       Site         3          62 4.838710e-02  0.0483870968    0
#> 2481  0X6329       Site        10          23 4.347826e-01  0.4347826087    2
#> 2482  0X6353       Site         0           6 0.000000e+00  0.0000000000    0
#> 2483  0X6370       Site         2          34 5.882353e-02  0.0588235294    0
#> 2484  0X6457       Site         2           6 3.333333e-01  0.3333333333    2
#> 2485  0X6509       Site         8          30 2.666667e-01  0.2666666667    1
#> 2486  0X6555       Site         0          10 0.000000e+00  0.0000000000    0
#> 2487  0X6577       Site         1           9 1.111111e-01  0.1111111111    0
#> 2488  0X6634       Site         0          11 0.000000e+00  0.0000000000    0
#> 2489  0X6662       Site         0           6 0.000000e+00  0.0000000000    0
#> 2490  0X6711       Site        12          64 1.875000e-01  0.1875000000    0
#> 2491  0X6717       Site         6          22 2.727273e-01  0.2727272727    1
#> 2492  0X6725       Site         1           5 2.000000e-01  0.2000000000    1
#> 2493  0X6747       Site         3          50 6.000000e-02  0.0600000000    0
#> 2494  0X6786       Site         1          11 9.090909e-02  0.0909090909    0
#> 2495  0X6811       Site         1          11 9.090909e-02  0.0909090909    0
#> 2496  0X6847       Site         2          55 3.636364e-02  0.0363636364    0
#> 2497  0X6907       Site         3          50 6.000000e-02  0.0600000000    0
#> 2498  0X7039       Site         3          11 2.727273e-01  0.2727272727    1
#> 2499  0X7044       Site        10          32 3.125000e-01  0.3125000000    2
#> 2500  0X7081       Site        11          54 2.037037e-01  0.2037037037    1
#> 2501   0X712       Site         0           6 0.000000e+00  0.0000000000    0
#> 2502  0X7203       Site         3          46 6.521739e-02  0.0652173913    0
#> 2503  0X7219       Site         8          12 6.666667e-01  0.6666666667    2
#> 2504  0X7225       Site         2          51 3.921569e-02  0.0392156863    0
#> 2505  0X7261       Site         6          38 1.578947e-01  0.1578947368    0
#> 2506   0X728       Site         2          29 6.896552e-02  0.0689655172    0
#> 2507  0X7281       Site         2          22 9.090909e-02  0.0909090909    0
#> 2508  0X7507       Site        13          27 4.814815e-01  0.4814814815    2
#> 2509  0X7589       Site         1          11 9.090909e-02  0.0909090909    0
#> 2510  0X7633       Site         3          33 9.090909e-02  0.0909090909    0
#> 2511  0X7654       Site         1          28 3.571429e-02  0.0357142857    0
#> 2512  0X7680       Site         4          53 7.547170e-02  0.0754716981    0
#> 2513   0X775       Site         0           6 0.000000e+00  0.0000000000    0
#> 2514  0X7759       Site         2          35 5.714286e-02  0.0571428571    0
#> 2515  0X7772       Site         3          56 5.357143e-02  0.0535714286    0
#> 2516  0X7835       Site         2          34 5.882353e-02  0.0588235294    0
#> 2517  0X7847       Site         1           4 2.500000e-01  0.2500000000    1
#> 2518  0X7893       Site        19          55 3.454545e-01  0.3454545455    2
#> 2519  0X7942       Site         6          12 5.000000e-01  0.5000000000    2
#> 2520  0X8026       Site         1          22 4.545455e-02  0.0454545455    0
#> 2521  0X8090       Site         4          65 6.153846e-02  0.0615384615    0
#> 2522  0X8109       Site         1          22 4.545455e-02  0.0454545455    0
#> 2523  0X8116       Site         2          64 3.125000e-02  0.0312500000    0
#> 2524  0X8275       Site         1          12 8.333333e-02  0.0833333333    0
#> 2525  0X8279       Site         2           5 4.000000e-01  0.4000000000    2
#> 2526   0X838       Site         2          45 4.444444e-02  0.0444444444    0
#> 2527  0X8506       Site         0          21 0.000000e+00  0.0000000000    0
#> 2528  0X8581       Site         3          12 2.500000e-01  0.2500000000    1
#> 2529  0X8676       Site         0           9 0.000000e+00  0.0000000000    0
#> 2530  0X8746       Site         2          21 9.523810e-02  0.0952380952    0
#> 2531  0X8868       Site         1          47 2.127660e-02  0.0212765957    0
#> 2532  0X8881       Site         6          16 3.750000e-01  0.3750000000    2
#> 2533  0X9034       Site         0           6 0.000000e+00  0.0000000000    0
#> 2534  0X9152       Site         0           6 0.000000e+00  0.0000000000    0
#> 2535  0X9166       Site         5          56 8.928571e-02  0.0892857143    0
#> 2536  0X9252       Site         2          60 3.333333e-02  0.0333333333    0
#> 2537  0X9289       Site         6          12 5.000000e-01  0.5000000000    2
#> 2538   0X933       Site         2          28 7.142857e-02  0.0714285714    0
#> 2539  0X9377       Site         2          66 3.030303e-02  0.0303030303    0
#> 2540  0X9392       Site        25          67 3.731343e-01  0.3731343284    2
#> 2541  0X9451       Site         6          16 3.750000e-01  0.3750000000    2
#> 2542  0X9490       Site         4          85 4.705882e-02  0.0470588235    0
#> 2543  0X9587       Site         0          18 0.000000e+00  0.0000000000    0
#> 2544  0X9626       Site         2          40 5.000000e-02  0.0500000000    0
#> 2545  0X9817       Site         0          12 0.000000e+00  0.0000000000    0
#> 2546  0X9890       Site         1          12 8.333333e-02  0.0833333333    0
#> 2547  0X9942       Site         1          10 1.000000e-01  0.1000000000    0
#> 2548   0X100       Site         1          17 5.882353e-02  0.0588235294    0
#> 2549  0X1190       Site         0           9 0.000000e+00  0.0000000000    0
#> 2550  0X1284       Site        22          64 3.437500e-01  0.3437500000    2
#> 2551  0X1347       Site        13          45 2.888889e-01  0.2888888889    1
#> 2552  0X1437       Site         3          53 5.660377e-02  0.0566037736    0
#> 2553  0X1496       Site         0           6 0.000000e+00  0.0000000000    0
#> 2554  0X1629       Site         2          22 9.090909e-02  0.0909090909    0
#> 2555  0X1675       Site         2          23 8.695652e-02  0.0869565217    0
#> 2556  0X1691       Site         1          16 6.250000e-02  0.0625000000    0
#> 2557  0X1781       Site         0           5 0.000000e+00  0.0000000000    0
#> 2558  0X1799       Site         0           6 0.000000e+00  0.0000000000    0
#> 2559  0X1803       Site         2          21 9.523810e-02  0.0952380952    0
#> 2560  0X1823       Site         1          22 4.545455e-02  0.0454545455    0
#> 2561  0X1907       Site         0           6 0.000000e+00  0.0000000000    0
#> 2562  0X1946       Site         1          15 6.666667e-02  0.0666666667    0
#> 2563  0X2137       Site         2          17 1.176471e-01  0.1176470588    0
#> 2564  0X2164       Site         0           5 0.000000e+00  0.0000000000    0
#> 2565  0X2330       Site         1          12 8.333333e-02  0.0833333333    0
#> 2566  0X2353       Site         0          11 0.000000e+00  0.0000000000    0
#> 2567  0X2373       Site        10          11 9.090909e-01  0.9090909091    2
#> 2568  0X2477       Site        16          50 3.200000e-01  0.3200000000    2
#> 2569  0X2479       Site         8          27 2.962963e-01  0.2962962963    1
#> 2570  0X2483       Site         0           5 0.000000e+00  0.0000000000    0
#> 2571  0X2516       Site         5          86 5.813953e-02  0.0581395349    0
#> 2572  0X2628       Site        21          81 2.592593e-01  0.2592592593    1
#> 2573  0X2689       Site         1           5 2.000000e-01  0.2000000000    1
#> 2574  0X2775       Site         1          53 1.886792e-02  0.0188679245    0
#> 2575  0X2801       Site         1          41 2.439024e-02  0.0243902439    0
#> 2576  0X2807       Site         9          30 3.000000e-01  0.3000000000    2
#> 2577  0X2811       Site         5          10 5.000000e-01  0.5000000000    2
#> 2578  0X3017       Site        39          81 4.814815e-01  0.4814814815    2
#> 2579  0X3315       Site        12          48 2.500000e-01  0.2500000000    1
#> 2580   0X347       Site         1          28 3.571429e-02  0.0357142857    0
#> 2581  0X3497       Site        11          24 4.583333e-01  0.4583333333    2
#> 2582  0X3560       Site         2          41 4.878049e-02  0.0487804878    0
#> 2583  0X3599       Site        29          64 4.531250e-01  0.4531250000    2
#> 2584  0X3606       Site         1          12 8.333333e-02  0.0833333333    0
#> 2585  0X3651       Site         9          23 3.913043e-01  0.3913043478    2
#> 2586  0X3685       Site         0          18 0.000000e+00  0.0000000000    0
#> 2587  0X3706       Site         0          10 0.000000e+00  0.0000000000    0
#> 2588  0X3816       Site         0          24 0.000000e+00  0.0000000000    0
#> 2589  0X3849       Site         0          12 0.000000e+00  0.0000000000    0
#> 2590  0X3869       Site         3          68 4.411765e-02  0.0441176471    0
#> 2591  0X3912       Site         5          12 4.166667e-01  0.4166666667    2
#> 2592  0X3931       Site         3          51 5.882353e-02  0.0588235294    0
#> 2593  0X3944       Site         1          23 4.347826e-02  0.0434782609    0
#> 2594  0X3960       Site         1          22 4.545455e-02  0.0454545455    0
#> 2595  0X4081       Site         2          33 6.060606e-02  0.0606060606    0
#> 2596  0X4119       Site         1          17 5.882353e-02  0.0588235294    0
#> 2597   0X412       Site         4          54 7.407407e-02  0.0740740741    0
#> 2598  0X4126       Site         3          39 7.692308e-02  0.0769230769    0
#> 2599  0X4180       Site         0          24 0.000000e+00  0.0000000000    0
#> 2600  0X4326       Site         2          33 6.060606e-02  0.0606060606    0
#> 2601  0X4334       Site         2          38 5.263158e-02  0.0526315789    0
#> 2602  0X4349       Site         3          70 4.285714e-02  0.0428571429    0
#> 2603  0X4537       Site         1          34 2.941176e-02  0.0294117647    0
#> 2604  0X4618       Site         2          46 4.347826e-02  0.0434782609    0
#> 2605  0X4731       Site         1          21 4.761905e-02  0.0476190476    0
#> 2606  0X4903       Site         3          82 3.658537e-02  0.0365853659    0
#> 2607  0X4936       Site         1          17 5.882353e-02  0.0588235294    0
#> 2608  0X4982       Site         9          18 5.000000e-01  0.5000000000    2
#> 2609  0X5156       Site         0          12 0.000000e+00  0.0000000000    0
#> 2610  0X5157       Site         4          17 2.352941e-01  0.2352941176    1
#> 2611  0X5236       Site         0           6 0.000000e+00  0.0000000000    0
#> 2612  0X5551       Site         3          65 4.615385e-02  0.0461538462    0
#> 2613  0X5565       Site        14          69 2.028986e-01  0.2028985507    1
#> 2614  0X5617       Site         1          18 5.555556e-02  0.0555555556    0
#> 2615  0X5650       Site         1          17 5.882353e-02  0.0588235294    0
#> 2616   0X583       Site         1          13 7.692308e-02  0.0769230769    0
#> 2617  0X5873       Site         2          33 6.060606e-02  0.0606060606    0
#> 2618  0X5899       Site        14          52 2.692308e-01  0.2692307692    1
#> 2619  0X5900       Site        15          55 2.727273e-01  0.2727272727    1
#> 2620  0X5934       Site         6           6 1.000000e+00  1.0000000000    2
#> 2621  0X5988       Site         7          18 3.888889e-01  0.3888888889    2
#> 2622  0X5993       Site        11          41 2.682927e-01  0.2682926829    1
#> 2623  0X6289       Site         3          62 4.838710e-02  0.0483870968    0
#> 2624  0X6329       Site         6          23 2.608696e-01  0.2608695652    1
#> 2625  0X6353       Site         3           6 5.000000e-01  0.5000000000    2
#> 2626  0X6370       Site         2          34 5.882353e-02  0.0588235294    0
#> 2627  0X6457       Site         0           6 0.000000e+00  0.0000000000    0
#> 2628  0X6509       Site         2          30 6.666667e-02  0.0666666667    0
#> 2629  0X6555       Site         0          10 0.000000e+00  0.0000000000    0
#> 2630  0X6577       Site         0           9 0.000000e+00  0.0000000000    0
#> 2631  0X6634       Site         1          11 9.090909e-02  0.0909090909    0
#> 2632  0X6662       Site         0           6 0.000000e+00  0.0000000000    0
#> 2633  0X6711       Site         2          64 3.125000e-02  0.0312500000    0
#> 2634  0X6717       Site         1          22 4.545455e-02  0.0454545455    0
#> 2635  0X6725       Site         1           5 2.000000e-01  0.2000000000    1
#> 2636  0X6747       Site        10          50 2.000000e-01  0.2000000000    1
#> 2637  0X6786       Site         1          11 9.090909e-02  0.0909090909    0
#> 2638  0X6811       Site         5          11 4.545455e-01  0.4545454545    2
#> 2639  0X6847       Site         2          55 3.636364e-02  0.0363636364    0
#> 2640  0X6907       Site        24          50 4.800000e-01  0.4800000000    2
#> 2641  0X7039       Site         1          11 9.090909e-02  0.0909090909    0
#> 2642  0X7044       Site        10          32 3.125000e-01  0.3125000000    2
#> 2643  0X7081       Site        13          54 2.407407e-01  0.2407407407    1
#> 2644   0X712       Site         0           6 0.000000e+00  0.0000000000    0
#> 2645  0X7203       Site         2          46 4.347826e-02  0.0434782609    0
#> 2646  0X7219       Site         6          12 5.000000e-01  0.5000000000    2
#> 2647  0X7225       Site         2          51 3.921569e-02  0.0392156863    0
#> 2648  0X7261       Site         1          38 2.631579e-02  0.0263157895    0
#> 2649   0X728       Site         2          29 6.896552e-02  0.0689655172    0
#> 2650  0X7281       Site         1          22 4.545455e-02  0.0454545455    0
#> 2651  0X7507       Site        14          27 5.185185e-01  0.5185185185    2
#> 2652  0X7589       Site         1          11 9.090909e-02  0.0909090909    0
#> 2653  0X7633       Site        10          33 3.030303e-01  0.3030303030    2
#> 2654  0X7654       Site         1          28 3.571429e-02  0.0357142857    0
#> 2655  0X7680       Site         3          53 5.660377e-02  0.0566037736    0
#> 2656   0X775       Site         2           6 3.333333e-01  0.3333333333    2
#> 2657  0X7759       Site        16          35 4.571429e-01  0.4571428571    2
#> 2658  0X7772       Site         1          56 1.785714e-02  0.0178571429    0
#> 2659  0X7835       Site        10          34 2.941176e-01  0.2941176471    1
#> 2660  0X7847       Site         0           4 0.000000e+00  0.0000000000    0
#> 2661  0X7893       Site         2          55 3.636364e-02  0.0363636364    0
#> 2662  0X7942       Site         1          12 8.333333e-02  0.0833333333    0
#> 2663  0X8026       Site         1          22 4.545455e-02  0.0454545455    0
#> 2664  0X8090       Site         4          65 6.153846e-02  0.0615384615    0
#> 2665  0X8109       Site         1          22 4.545455e-02  0.0454545455    0
#> 2666  0X8116       Site         4          64 6.250000e-02  0.0625000000    0
#> 2667  0X8275       Site         0          12 0.000000e+00  0.0000000000    0
#> 2668  0X8279       Site         2           5 4.000000e-01  0.4000000000    2
#> 2669   0X838       Site        10          45 2.222222e-01  0.2222222222    1
#> 2670  0X8506       Site         1          21 4.761905e-02  0.0476190476    0
#> 2671  0X8581       Site         1          12 8.333333e-02  0.0833333333    0
#> 2672  0X8676       Site         0           9 0.000000e+00  0.0000000000    0
#> 2673  0X8746       Site         2          21 9.523810e-02  0.0952380952    0
#> 2674  0X8868       Site         3          47 6.382979e-02  0.0638297872    0
#> 2675  0X8881       Site         0          16 0.000000e+00  0.0000000000    0
#> 2676  0X9034       Site         3           6 5.000000e-01  0.5000000000    2
#> 2677  0X9152       Site         0           6 0.000000e+00  0.0000000000    0
#> 2678  0X9166       Site        17          56 3.035714e-01  0.3035714286    2
#> 2679  0X9252       Site         2          60 3.333333e-02  0.0333333333    0
#> 2680  0X9289       Site         1          12 8.333333e-02  0.0833333333    0
#> 2681   0X933       Site         2          28 7.142857e-02  0.0714285714    0
#> 2682  0X9377       Site         4          66 6.060606e-02  0.0606060606    0
#> 2683  0X9392       Site         4          67 5.970149e-02  0.0597014925    0
#> 2684  0X9451       Site         1          16 6.250000e-02  0.0625000000    0
#> 2685  0X9490       Site        26          85 3.058824e-01  0.3058823529    2
#> 2686  0X9587       Site         0          18 0.000000e+00  0.0000000000    0
#> 2687  0X9626       Site         1          40 2.500000e-02  0.0250000000    0
#> 2688  0X9817       Site         1          12 8.333333e-02  0.0833333333    0
#> 2689  0X9890       Site         0          12 0.000000e+00  0.0000000000    0
#> 2690  0X9942       Site         0          10 0.000000e+00  0.0000000000    0
#> 2691   0X100       Site         1          17 5.882353e-02  0.0588235294    0
#> 2692  0X1190       Site         1           9 1.111111e-01  0.1111111111    0
#> 2693  0X1284       Site        18          64 2.812500e-01  0.2812500000    1
#> 2694  0X1347       Site        15          45 3.333333e-01  0.3333333333    2
#> 2695  0X1437       Site         2          53 3.773585e-02  0.0377358491    0
#> 2696  0X1496       Site         0           6 0.000000e+00  0.0000000000    0
#> 2697  0X1629       Site         2          22 9.090909e-02  0.0909090909    0
#> 2698  0X1675       Site         0          23 0.000000e+00  0.0000000000    0
#> 2699  0X1691       Site         4          16 2.500000e-01  0.2500000000    1
#> 2700  0X1781       Site         5           5 1.000000e+00  1.0000000000    2
#> 2701  0X1799       Site         1           6 1.666667e-01  0.1666666667    0
#> 2702  0X1803       Site         2          21 9.523810e-02  0.0952380952    0
#> 2703  0X1823       Site         1          22 4.545455e-02  0.0454545455    0
#> 2704  0X1907       Site         0           6 0.000000e+00  0.0000000000    0
#> 2705  0X1946       Site         1          15 6.666667e-02  0.0666666667    0
#> 2706  0X2137       Site         0          17 0.000000e+00  0.0000000000    0
#> 2707  0X2164       Site         0           5 0.000000e+00  0.0000000000    0
#> 2708  0X2330       Site         1          12 8.333333e-02  0.0833333333    0
#> 2709  0X2353       Site         1          11 9.090909e-02  0.0909090909    0
#> 2710  0X2373       Site         1          11 9.090909e-02  0.0909090909    0
#> 2711  0X2477       Site         4          50 8.000000e-02  0.0800000000    0
#> 2712  0X2479       Site         2          27 7.407407e-02  0.0740740741    0
#> 2713  0X2483       Site         0           5 0.000000e+00  0.0000000000    0
#> 2714  0X2516       Site         5          86 5.813953e-02  0.0581395349    0
#> 2715  0X2628       Site        17          81 2.098765e-01  0.2098765432    1
#> 2716  0X2689       Site         2           5 4.000000e-01  0.4000000000    2
#> 2717  0X2775       Site        21          53 3.962264e-01  0.3962264151    2
#> 2718  0X2801       Site         1          41 2.439024e-02  0.0243902439    0
#> 2719  0X2807       Site         2          30 6.666667e-02  0.0666666667    0
#> 2720  0X2811       Site         1          10 1.000000e-01  0.1000000000    0
#> 2721  0X3017       Site         3          81 3.703704e-02  0.0370370370    0
#> 2722  0X3315       Site         3          48 6.250000e-02  0.0625000000    0
#> 2723   0X347       Site         1          28 3.571429e-02  0.0357142857    0
#> 2724  0X3497       Site         1          24 4.166667e-02  0.0416666667    0
#> 2725  0X3560       Site        11          41 2.682927e-01  0.2682926829    1
#> 2726  0X3599       Site        15          64 2.343750e-01  0.2343750000    1
#> 2727  0X3606       Site         0          12 0.000000e+00  0.0000000000    0
#> 2728  0X3651       Site         2          23 8.695652e-02  0.0869565217    0
#> 2729  0X3685       Site         1          18 5.555556e-02  0.0555555556    0
#> 2730  0X3706       Site         0          10 0.000000e+00  0.0000000000    0
#> 2731  0X3816       Site         0          24 0.000000e+00  0.0000000000    0
#> 2732  0X3849       Site         2          12 1.666667e-01  0.1666666667    0
#> 2733  0X3869       Site         4          68 5.882353e-02  0.0588235294    0
#> 2734  0X3912       Site         1          12 8.333333e-02  0.0833333333    0
#> 2735  0X3931       Site         3          51 5.882353e-02  0.0588235294    0
#> 2736  0X3944       Site         1          23 4.347826e-02  0.0434782609    0
#> 2737  0X3960       Site         1          22 4.545455e-02  0.0454545455    0
#> 2738  0X4081       Site         2          33 6.060606e-02  0.0606060606    0
#> 2739  0X4119       Site         1          17 5.882353e-02  0.0588235294    0
#> 2740   0X412       Site         4          54 7.407407e-02  0.0740740741    0
#> 2741  0X4126       Site         2          39 5.128205e-02  0.0512820513    0
#> 2742  0X4180       Site         6          24 2.500000e-01  0.2500000000    1
#> 2743  0X4326       Site         1          33 3.030303e-02  0.0303030303    0
#> 2744  0X4334       Site         3          38 7.894737e-02  0.0789473684    0
#> 2745  0X4349       Site         4          70 5.714286e-02  0.0571428571    0
#> 2746  0X4537       Site         2          34 5.882353e-02  0.0588235294    0
#> 2747  0X4618       Site         1          46 2.173913e-02  0.0217391304    0
#> 2748  0X4731       Site         7          21 3.333333e-01  0.3333333333    2
#> 2749  0X4903       Site        10          82 1.219512e-01  0.1219512195    0
#> 2750  0X4936       Site         6          17 3.529412e-01  0.3529411765    2
#> 2751  0X4982       Site         1          18 5.555556e-02  0.0555555556    0
#> 2752  0X5156       Site         0          12 0.000000e+00  0.0000000000    0
#> 2753  0X5157       Site         1          17 5.882353e-02  0.0588235294    0
#> 2754  0X5236       Site         3           6 5.000000e-01  0.5000000000    2
#> 2755  0X5551       Site        32          65 4.923077e-01  0.4923076923    2
#> 2756  0X5565       Site         4          69 5.797101e-02  0.0579710145    0
#> 2757  0X5617       Site         1          18 5.555556e-02  0.0555555556    0
#> 2758  0X5650       Site         4          17 2.352941e-01  0.2352941176    1
#> 2759   0X583       Site         4          13 3.076923e-01  0.3076923077    2
#> 2760  0X5873       Site         2          33 6.060606e-02  0.0606060606    0
#> 2761  0X5899       Site         3          52 5.769231e-02  0.0576923077    0
#> 2762  0X5900       Site         4          55 7.272727e-02  0.0727272727    0
#> 2763  0X5934       Site         6           6 1.000000e+00  1.0000000000    2
#> 2764  0X5988       Site        13          18 7.222222e-01  0.7222222222    2
#> 2765  0X5993       Site        11          41 2.682927e-01  0.2682926829    1
#> 2766  0X6289       Site         3          62 4.838710e-02  0.0483870968    0
#> 2767  0X6329       Site         1          23 4.347826e-02  0.0434782609    0
#> 2768  0X6353       Site         1           6 1.666667e-01  0.1666666667    0
#> 2769  0X6370       Site        10          34 2.941176e-01  0.2941176471    1
#> 2770  0X6457       Site         0           6 0.000000e+00  0.0000000000    0
#> 2771  0X6509       Site         2          30 6.666667e-02  0.0666666667    0
#> 2772  0X6555       Site         0          10 0.000000e+00  0.0000000000    0
#> 2773  0X6577       Site         6           9 6.666667e-01  0.6666666667    2
#> 2774  0X6634       Site         1          11 9.090909e-02  0.0909090909    0
#> 2775  0X6662       Site         0           6 0.000000e+00  0.0000000000    0
#> 2776  0X6711       Site         4          64 6.250000e-02  0.0625000000    0
#> 2777  0X6717       Site         1          22 4.545455e-02  0.0454545455    0
#> 2778  0X6725       Site         1           5 2.000000e-01  0.2000000000    1
#> 2779  0X6747       Site        11          50 2.200000e-01  0.2200000000    1
#> 2780  0X6786       Site         1          11 9.090909e-02  0.0909090909    0
#> 2781  0X6811       Site         3          11 2.727273e-01  0.2727272727    1
#> 2782  0X6847       Site        14          55 2.545455e-01  0.2545454545    1
#> 2783  0X6907       Site         2          50 4.000000e-02  0.0400000000    0
#> 2784  0X7039       Site         1          11 9.090909e-02  0.0909090909    0
#> 2785  0X7044       Site        16          32 5.000000e-01  0.5000000000    2
#> 2786  0X7081       Site         4          54 7.407407e-02  0.0740740741    0
#> 2787   0X712       Site         2           6 3.333333e-01  0.3333333333    2
#> 2788  0X7203       Site        14          46 3.043478e-01  0.3043478261    2
#> 2789  0X7219       Site         1          12 8.333333e-02  0.0833333333    0
#> 2790  0X7225       Site        15          51 2.941176e-01  0.2941176471    1
#> 2791  0X7261       Site         1          38 2.631579e-02  0.0263157895    0
#> 2792   0X728       Site         2          29 6.896552e-02  0.0689655172    0
#> 2793  0X7281       Site         2          22 9.090909e-02  0.0909090909    0
#> 2794  0X7507       Site         1          27 3.703704e-02  0.0370370370    0
#> 2795  0X7589       Site         1          11 9.090909e-02  0.0909090909    0
#> 2796  0X7633       Site         4          33 1.212121e-01  0.1212121212    0
#> 2797  0X7654       Site         7          28 2.500000e-01  0.2500000000    1
#> 2798  0X7680       Site         0          53 0.000000e+00  0.0000000000    0
#> 2799   0X775       Site         3           6 5.000000e-01  0.5000000000    2
#> 2800  0X7759       Site         2          35 5.714286e-02  0.0571428571    0
#> 2801  0X7772       Site        13          56 2.321429e-01  0.2321428571    1
#> 2802  0X7835       Site         2          34 5.882353e-02  0.0588235294    0
#> 2803  0X7847       Site         1           4 2.500000e-01  0.2500000000    1
#> 2804  0X7893       Site         3          55 5.454545e-02  0.0545454545    0
#> 2805  0X7942       Site         0          12 0.000000e+00  0.0000000000    0
#> 2806  0X8026       Site         1          22 4.545455e-02  0.0454545455    0
#> 2807  0X8090       Site         3          65 4.615385e-02  0.0461538462    0
#> 2808  0X8109       Site         1          22 4.545455e-02  0.0454545455    0
#> 2809  0X8116       Site         4          64 6.250000e-02  0.0625000000    0
#> 2810  0X8275       Site         3          12 2.500000e-01  0.2500000000    1
#> 2811  0X8279       Site         2           5 4.000000e-01  0.4000000000    2
#> 2812   0X838       Site         3          45 6.666667e-02  0.0666666667    0
#> 2813  0X8506       Site        12          21 5.714286e-01  0.5714285714    2
#> 2814  0X8581       Site         3          12 2.500000e-01  0.2500000000    1
#> 2815  0X8676       Site         0           9 0.000000e+00  0.0000000000    0
#> 2816  0X8746       Site         2          21 9.523810e-02  0.0952380952    0
#> 2817  0X8868       Site         3          47 6.382979e-02  0.0638297872    0
#> 2818  0X8881       Site         5          16 3.125000e-01  0.3125000000    2
#> 2819  0X9034       Site         5           6 8.333333e-01  0.8333333333    2
#> 2820  0X9152       Site         0           6 0.000000e+00  0.0000000000    0
#> 2821  0X9166       Site         2          56 3.571429e-02  0.0357142857    0
#> 2822  0X9252       Site         3          60 5.000000e-02  0.0500000000    0
#> 2823  0X9289       Site         0          12 0.000000e+00  0.0000000000    0
#> 2824   0X933       Site         2          28 7.142857e-02  0.0714285714    0
#> 2825  0X9377       Site        15          66 2.272727e-01  0.2272727273    1
#> 2826  0X9392       Site         5          67 7.462687e-02  0.0746268657    0
#> 2827  0X9451       Site         1          16 6.250000e-02  0.0625000000    0
#> 2828  0X9490       Site         4          85 4.705882e-02  0.0470588235    0
#> 2829  0X9587       Site         2          18 1.111111e-01  0.1111111111    0
#> 2830  0X9626       Site         2          40 5.000000e-02  0.0500000000    0
#> 2831  0X9817       Site         0          12 0.000000e+00  0.0000000000    0
#> 2832  0X9890       Site         1          12 8.333333e-02  0.0833333333    0
#> 2833  0X9942       Site         0          10 0.000000e+00  0.0000000000    0
#> 2834   0X100       Site         1          17 5.882353e-02  0.0588235294    0
#> 2835  0X1190       Site         0           9 0.000000e+00  0.0000000000    0
#> 2836  0X1284       Site         3          64 4.687500e-02  0.0468750000    0
#> 2837  0X1347       Site         3          45 6.666667e-02  0.0666666667    0
#> 2838  0X1437       Site         3          53 5.660377e-02  0.0566037736    0
#> 2839  0X1496       Site         3           6 5.000000e-01  0.5000000000    2
#> 2840  0X1629       Site         0          22 0.000000e+00  0.0000000000    0
#> 2841  0X1675       Site         9          23 3.913043e-01  0.3913043478    2
#> 2842  0X1691       Site         1          16 6.250000e-02  0.0625000000    0
#> 2843  0X1781       Site         0           5 0.000000e+00  0.0000000000    0
#> 2844  0X1799       Site         1           6 1.666667e-01  0.1666666667    0
#> 2845  0X1803       Site         3          21 1.428571e-01  0.1428571429    0
#> 2846  0X1823       Site         1          22 4.545455e-02  0.0454545455    0
#> 2847  0X1907       Site         3           6 5.000000e-01  0.5000000000    2
#> 2848  0X1946       Site         1          15 6.666667e-02  0.0666666667    0
#> 2849  0X2137       Site         6          17 3.529412e-01  0.3529411765    2
#> 2850  0X2164       Site         1           5 2.000000e-01  0.2000000000    1
#> 2851  0X2330       Site         1          12 8.333333e-02  0.0833333333    0
#> 2852  0X2353       Site         1          11 9.090909e-02  0.0909090909    0
#> 2853  0X2373       Site         0          11 0.000000e+00  0.0000000000    0
#> 2854  0X2477       Site         0          50 0.000000e+00  0.0000000000    0
#> 2855  0X2479       Site        10          27 3.703704e-01  0.3703703704    2
#> 2856  0X2483       Site         0           5 0.000000e+00  0.0000000000    0
#> 2857  0X2516       Site         5          86 5.813953e-02  0.0581395349    0
#> 2858  0X2628       Site         3          81 3.703704e-02  0.0370370370    0
#> 2859  0X2689       Site         0           5 0.000000e+00  0.0000000000    0
#> 2860  0X2775       Site         4          53 7.547170e-02  0.0754716981    0
#> 2861  0X2801       Site         1          41 2.439024e-02  0.0243902439    0
#> 2862  0X2807       Site         2          30 6.666667e-02  0.0666666667    0
#> 2863  0X2811       Site         1          10 1.000000e-01  0.1000000000    0
#> 2864  0X3017       Site        21          81 2.592593e-01  0.2592592593    1
#> 2865  0X3315       Site         3          48 6.250000e-02  0.0625000000    0
#> 2866   0X347       Site        10          28 3.571429e-01  0.3571428571    2
#> 2867  0X3497       Site        11          24 4.583333e-01  0.4583333333    2
#> 2868  0X3560       Site         2          41 4.878049e-02  0.0487804878    0
#> 2869  0X3599       Site         1          64 1.562500e-02  0.0156250000    0
#> 2870  0X3606       Site         1          12 8.333333e-02  0.0833333333    0
#> 2871  0X3651       Site         1          23 4.347826e-02  0.0434782609    0
#> 2872  0X3685       Site         1          18 5.555556e-02  0.0555555556    0
#> 2873  0X3706       Site         0          10 0.000000e+00  0.0000000000    0
#> 2874  0X3816       Site         0          24 0.000000e+00  0.0000000000    0
#> 2875  0X3849       Site         1          12 8.333333e-02  0.0833333333    0
#> 2876  0X3869       Site         5          68 7.352941e-02  0.0735294118    0
#> 2877  0X3912       Site         1          12 8.333333e-02  0.0833333333    0
#> 2878  0X3931       Site        15          51 2.941176e-01  0.2941176471    1
#> 2879  0X3944       Site        10          23 4.347826e-01  0.4347826087    2
#> 2880  0X3960       Site         1          22 4.545455e-02  0.0454545455    0
#> 2881  0X4081       Site         2          33 6.060606e-02  0.0606060606    0
#> 2882  0X4119       Site         1          17 5.882353e-02  0.0588235294    0
#> 2883   0X412       Site         1          54 1.851852e-02  0.0185185185    0
#> 2884  0X4126       Site         0          39 0.000000e+00  0.0000000000    0
#> 2885  0X4180       Site         9          24 3.750000e-01  0.3750000000    2
#> 2886  0X4326       Site         1          33 3.030303e-02  0.0303030303    0
#> 2887  0X4334       Site         2          38 5.263158e-02  0.0526315789    0
#> 2888  0X4349       Site        22          70 3.142857e-01  0.3142857143    2
#> 2889  0X4537       Site         2          34 5.882353e-02  0.0588235294    0
#> 2890  0X4618       Site        10          46 2.173913e-01  0.2173913043    1
#> 2891  0X4731       Site         1          21 4.761905e-02  0.0476190476    0
#> 2892  0X4903       Site         4          82 4.878049e-02  0.0487804878    0
#> 2893  0X4936       Site         1          17 5.882353e-02  0.0588235294    0
#> 2894  0X4982       Site         0          18 0.000000e+00  0.0000000000    0
#> 2895  0X5156       Site         0          12 0.000000e+00  0.0000000000    0
#> 2896  0X5157       Site         4          17 2.352941e-01  0.2352941176    1
#> 2897  0X5236       Site         0           6 0.000000e+00  0.0000000000    0
#> 2898  0X5551       Site        12          65 1.846154e-01  0.1846153846    0
#> 2899  0X5565       Site        20          69 2.898551e-01  0.2898550725    1
#> 2900  0X5617       Site         1          18 5.555556e-02  0.0555555556    0
#> 2901  0X5650       Site         1          17 5.882353e-02  0.0588235294    0
#> 2902   0X583       Site         4          13 3.076923e-01  0.3076923077    2
#> 2903  0X5873       Site         2          33 6.060606e-02  0.0606060606    0
#> 2904  0X5899       Site        14          52 2.692308e-01  0.2692307692    1
#> 2905  0X5900       Site         4          55 7.272727e-02  0.0727272727    0
#> 2906  0X5934       Site         0           6 0.000000e+00  0.0000000000    0
#> 2907  0X5988       Site         0          18 0.000000e+00  0.0000000000    0
#> 2908  0X5993       Site         1          41 2.439024e-02  0.0243902439    0
#> 2909  0X6289       Site        15          62 2.419355e-01  0.2419354839    1
#> 2910  0X6329       Site         1          23 4.347826e-02  0.0434782609    0
#> 2911  0X6353       Site         0           6 0.000000e+00  0.0000000000    0
#> 2912  0X6370       Site         2          34 5.882353e-02  0.0588235294    0
#> 2913  0X6457       Site         0           6 0.000000e+00  0.0000000000    0
#> 2914  0X6509       Site        16          30 5.333333e-01  0.5333333333    2
#> 2915  0X6555       Site         1          10 1.000000e-01  0.1000000000    0
#> 2916  0X6577       Site         0           9 0.000000e+00  0.0000000000    0
#> 2917  0X6634       Site         0          11 0.000000e+00  0.0000000000    0
#> 2918  0X6662       Site         0           6 0.000000e+00  0.0000000000    0
#> 2919  0X6711       Site        32          64 5.000000e-01  0.5000000000    2
#> 2920  0X6717       Site         1          22 4.545455e-02  0.0454545455    0
#> 2921  0X6725       Site         1           5 2.000000e-01  0.2000000000    1
#> 2922  0X6747       Site        10          50 2.000000e-01  0.2000000000    1
#> 2923  0X6786       Site         0          11 0.000000e+00  0.0000000000    0
#> 2924  0X6811       Site         1          11 9.090909e-02  0.0909090909    0
#> 2925  0X6847       Site        14          55 2.545455e-01  0.2545454545    1
#> 2926  0X6907       Site         3          50 6.000000e-02  0.0600000000    0
#> 2927  0X7039       Site         3          11 2.727273e-01  0.2727272727    1
#> 2928  0X7044       Site         2          32 6.250000e-02  0.0625000000    0
#> 2929  0X7081       Site        11          54 2.037037e-01  0.2037037037    1
#> 2930   0X712       Site         2           6 3.333333e-01  0.3333333333    2
#> 2931  0X7203       Site         3          46 6.521739e-02  0.0652173913    0
#> 2932  0X7219       Site         0          12 0.000000e+00  0.0000000000    0
#> 2933  0X7225       Site         2          51 3.921569e-02  0.0392156863    0
#> 2934  0X7261       Site        12          38 3.157895e-01  0.3157894737    2
#> 2935   0X728       Site         2          29 6.896552e-02  0.0689655172    0
#> 2936  0X7281       Site         2          22 9.090909e-02  0.0909090909    0
#> 2937  0X7507       Site         1          27 3.703704e-02  0.0370370370    0
#> 2938  0X7589       Site         1          11 9.090909e-02  0.0909090909    0
#> 2939  0X7633       Site         1          33 3.030303e-02  0.0303030303    0
#> 2940  0X7654       Site         1          28 3.571429e-02  0.0357142857    0
#> 2941  0X7680       Site        20          53 3.773585e-01  0.3773584906    2
#> 2942   0X775       Site         2           6 3.333333e-01  0.3333333333    2
#> 2943  0X7759       Site         9          35 2.571429e-01  0.2571428571    1
#> 2944  0X7772       Site         3          56 5.357143e-02  0.0535714286    0
#> 2945  0X7835       Site         2          34 5.882353e-02  0.0588235294    0
#> 2946  0X7847       Site         1           4 2.500000e-01  0.2500000000    1
#> 2947  0X7893       Site        22          55 4.000000e-01  0.4000000000    2
#> 2948  0X7942       Site         1          12 8.333333e-02  0.0833333333    0
#> 2949  0X8026       Site         1          22 4.545455e-02  0.0454545455    0
#> 2950  0X8090       Site         3          65 4.615385e-02  0.0461538462    0
#> 2951  0X8109       Site         1          22 4.545455e-02  0.0454545455    0
#> 2952  0X8116       Site        12          64 1.875000e-01  0.1875000000    0
#> 2953  0X8275       Site         1          12 8.333333e-02  0.0833333333    0
#> 2954  0X8279       Site         0           5 0.000000e+00  0.0000000000    0
#> 2955   0X838       Site         3          45 6.666667e-02  0.0666666667    0
#> 2956  0X8506       Site         7          21 3.333333e-01  0.3333333333    2
#> 2957  0X8581       Site         3          12 2.500000e-01  0.2500000000    1
#> 2958  0X8676       Site         0           9 0.000000e+00  0.0000000000    0
#> 2959  0X8746       Site         0          21 0.000000e+00  0.0000000000    0
#> 2960  0X8868       Site        14          47 2.978723e-01  0.2978723404    1
#> 2961  0X8881       Site         1          16 6.250000e-02  0.0625000000    0
#> 2962  0X9034       Site         0           6 0.000000e+00  0.0000000000    0
#> 2963  0X9152       Site         0           6 0.000000e+00  0.0000000000    0
#> 2964  0X9166       Site         4          56 7.142857e-02  0.0714285714    0
#> 2965  0X9252       Site         2          60 3.333333e-02  0.0333333333    0
#> 2966  0X9289       Site         0          12 0.000000e+00  0.0000000000    0
#> 2967   0X933       Site         0          28 0.000000e+00  0.0000000000    0
#> 2968  0X9377       Site         4          66 6.060606e-02  0.0606060606    0
#> 2969  0X9392       Site        18          67 2.686567e-01  0.2686567164    1
#> 2970  0X9451       Site         1          16 6.250000e-02  0.0625000000    0
#> 2971  0X9490       Site         3          85 3.529412e-02  0.0352941176    0
#> 2972  0X9587       Site         1          18 5.555556e-02  0.0555555556    0
#> 2973  0X9626       Site         2          40 5.000000e-02  0.0500000000    0
#> 2974  0X9817       Site         1          12 8.333333e-02  0.0833333333    0
#> 2975  0X9890       Site         8          12 6.666667e-01  0.6666666667    2
#> 2976  0X9942       Site         1          10 1.000000e-01  0.1000000000    0
#> 2977   0X100       Site         1          17 5.882353e-02  0.0588235294    0
#> 2978  0X1190       Site         1           9 1.111111e-01  0.1111111111    0
#> 2979  0X1284       Site        22          64 3.437500e-01  0.3437500000    2
#> 2980  0X1347       Site         2          45 4.444444e-02  0.0444444444    0
#> 2981  0X1437       Site        21          53 3.962264e-01  0.3962264151    2
#> 2982  0X1496       Site         0           6 0.000000e+00  0.0000000000    0
#> 2983  0X1629       Site         8          22 3.636364e-01  0.3636363636    2
#> 2984  0X1675       Site         1          23 4.347826e-02  0.0434782609    0
#> 2985  0X1691       Site         7          16 4.375000e-01  0.4375000000    2
#> 2986  0X1781       Site         0           5 0.000000e+00  0.0000000000    0
#> 2987  0X1799       Site         0           6 0.000000e+00  0.0000000000    0
#> 2988  0X1803       Site         2          21 9.523810e-02  0.0952380952    0
#> 2989  0X1823       Site         1          22 4.545455e-02  0.0454545455    0
#> 2990  0X1907       Site         0           6 0.000000e+00  0.0000000000    0
#> 2991  0X1946       Site         0          15 0.000000e+00  0.0000000000    0
#> 2992  0X2137       Site         4          17 2.352941e-01  0.2352941176    1
#> 2993  0X2164       Site         0           5 0.000000e+00  0.0000000000    0
#> 2994  0X2330       Site         1          12 8.333333e-02  0.0833333333    0
#> 2995  0X2353       Site         0          11 0.000000e+00  0.0000000000    0
#> 2996  0X2373       Site         0          11 0.000000e+00  0.0000000000    0
#> 2997  0X2477       Site        24          50 4.800000e-01  0.4800000000    2
#> 2998  0X2479       Site         9          27 3.333333e-01  0.3333333333    2
#> 2999  0X2483       Site         0           5 0.000000e+00  0.0000000000    0
#> 3000  0X2516       Site         3          86 3.488372e-02  0.0348837209    0
#> 3001  0X2628       Site         4          81 4.938272e-02  0.0493827160    0
#> 3002  0X2689       Site         1           5 2.000000e-01  0.2000000000    1
#> 3003  0X2775       Site        13          53 2.452830e-01  0.2452830189    1
#> 3004  0X2801       Site         3          41 7.317073e-02  0.0731707317    0
#> 3005  0X2807       Site         9          30 3.000000e-01  0.3000000000    2
#> 3006  0X2811       Site         4          10 4.000000e-01  0.4000000000    2
#> 3007  0X3017       Site        25          81 3.086420e-01  0.3086419753    2
#> 3008  0X3315       Site         3          48 6.250000e-02  0.0625000000    0
#> 3009   0X347       Site         1          28 3.571429e-02  0.0357142857    0
#> 3010  0X3497       Site         1          24 4.166667e-02  0.0416666667    0
#> 3011  0X3560       Site         2          41 4.878049e-02  0.0487804878    0
#> 3012  0X3599       Site         3          64 4.687500e-02  0.0468750000    0
#> 3013  0X3606       Site         1          12 8.333333e-02  0.0833333333    0
#> 3014  0X3651       Site         2          23 8.695652e-02  0.0869565217    0
#> 3015  0X3685       Site         0          18 0.000000e+00  0.0000000000    0
#> 3016  0X3706       Site         0          10 0.000000e+00  0.0000000000    0
#> 3017  0X3816       Site         2          24 8.333333e-02  0.0833333333    0
#> 3018  0X3849       Site         0          12 0.000000e+00  0.0000000000    0
#> 3019  0X3869       Site         2          68 2.941176e-02  0.0294117647    0
#> 3020  0X3912       Site         3          12 2.500000e-01  0.2500000000    1
#> 3021  0X3931       Site         3          51 5.882353e-02  0.0588235294    0
#> 3022  0X3944       Site         1          23 4.347826e-02  0.0434782609    0
#> 3023  0X3960       Site         1          22 4.545455e-02  0.0454545455    0
#> 3024  0X4081       Site         0          33 0.000000e+00  0.0000000000    0
#> 3025  0X4119       Site         1          17 5.882353e-02  0.0588235294    0
#> 3026   0X412       Site         4          54 7.407407e-02  0.0740740741    0
#> 3027  0X4126       Site         3          39 7.692308e-02  0.0769230769    0
#> 3028  0X4180       Site         0          24 0.000000e+00  0.0000000000    0
#> 3029  0X4326       Site         4          33 1.212121e-01  0.1212121212    0
#> 3030  0X4334       Site         2          38 5.263158e-02  0.0526315789    0
#> 3031  0X4349       Site         3          70 4.285714e-02  0.0428571429    0
#> 3032  0X4537       Site        15          34 4.411765e-01  0.4411764706    2
#> 3033  0X4618       Site        15          46 3.260870e-01  0.3260869565    2
#> 3034  0X4731       Site         1          21 4.761905e-02  0.0476190476    0
#> 3035  0X4903       Site        19          82 2.317073e-01  0.2317073171    1
#> 3036  0X4936       Site         1          17 5.882353e-02  0.0588235294    0
#> 3037  0X4982       Site         2          18 1.111111e-01  0.1111111111    0
#> 3038  0X5156       Site         2          12 1.666667e-01  0.1666666667    0
#> 3039  0X5157       Site         8          17 4.705882e-01  0.4705882353    2
#> 3040  0X5236       Site         0           6 0.000000e+00  0.0000000000    0
#> 3041  0X5551       Site         4          65 6.153846e-02  0.0615384615    0
#> 3042  0X5565       Site         4          69 5.797101e-02  0.0579710145    0
#> 3043  0X5617       Site         4          18 2.222222e-01  0.2222222222    1
#> 3044  0X5650       Site         1          17 5.882353e-02  0.0588235294    0
#> 3045   0X583       Site         1          13 7.692308e-02  0.0769230769    0
#> 3046  0X5873       Site         8          33 2.424242e-01  0.2424242424    1
#> 3047  0X5899       Site         3          52 5.769231e-02  0.0576923077    0
#> 3048  0X5900       Site         4          55 7.272727e-02  0.0727272727    0
#> 3049  0X5934       Site         1           6 1.666667e-01  0.1666666667    0
#> 3050  0X5988       Site         1          18 5.555556e-02  0.0555555556    0
#> 3051  0X5993       Site         1          41 2.439024e-02  0.0243902439    0
#> 3052  0X6289       Site        29          62 4.677419e-01  0.4677419355    2
#> 3053  0X6329       Site         1          23 4.347826e-02  0.0434782609    0
#> 3054  0X6353       Site         0           6 0.000000e+00  0.0000000000    0
#> 3055  0X6370       Site         2          34 5.882353e-02  0.0588235294    0
#> 3056  0X6457       Site         2           6 3.333333e-01  0.3333333333    2
#> 3057  0X6509       Site         2          30 6.666667e-02  0.0666666667    0
#> 3058  0X6555       Site         6          10 6.000000e-01  0.6000000000    2
#> 3059  0X6577       Site         0           9 0.000000e+00  0.0000000000    0
#> 3060  0X6634       Site         1          11 9.090909e-02  0.0909090909    0
#> 3061  0X6662       Site         2           6 3.333333e-01  0.3333333333    2
#> 3062  0X6711       Site         4          64 6.250000e-02  0.0625000000    0
#> 3063  0X6717       Site         6          22 2.727273e-01  0.2727272727    1
#> 3064  0X6725       Site         1           5 2.000000e-01  0.2000000000    1
#> 3065  0X6747       Site         3          50 6.000000e-02  0.0600000000    0
#> 3066  0X6786       Site         1          11 9.090909e-02  0.0909090909    0
#> 3067  0X6811       Site         3          11 2.727273e-01  0.2727272727    1
#> 3068  0X6847       Site         2          55 3.636364e-02  0.0363636364    0
#> 3069  0X6907       Site         3          50 6.000000e-02  0.0600000000    0
#> 3070  0X7039       Site         1          11 9.090909e-02  0.0909090909    0
#> 3071  0X7044       Site         2          32 6.250000e-02  0.0625000000    0
#> 3072  0X7081       Site         4          54 7.407407e-02  0.0740740741    0
#> 3073   0X712       Site         2           6 3.333333e-01  0.3333333333    2
#> 3074  0X7203       Site         2          46 4.347826e-02  0.0434782609    0
#> 3075  0X7219       Site         0          12 0.000000e+00  0.0000000000    0
#> 3076  0X7225       Site         1          51 1.960784e-02  0.0196078431    0
#> 3077  0X7261       Site         1          38 2.631579e-02  0.0263157895    0
#> 3078   0X728       Site         2          29 6.896552e-02  0.0689655172    0
#> 3079  0X7281       Site         1          22 4.545455e-02  0.0454545455    0
#> 3080  0X7507       Site         4          27 1.481481e-01  0.1481481481    0
#> 3081  0X7589       Site         1          11 9.090909e-02  0.0909090909    0
#> 3082  0X7633       Site         0          33 0.000000e+00  0.0000000000    0
#> 3083  0X7654       Site         1          28 3.571429e-02  0.0357142857    0
#> 3084  0X7680       Site         2          53 3.773585e-02  0.0377358491    0
#> 3085   0X775       Site         2           6 3.333333e-01  0.3333333333    2
#> 3086  0X7759       Site         2          35 5.714286e-02  0.0571428571    0
#> 3087  0X7772       Site        23          56 4.107143e-01  0.4107142857    2
#> 3088  0X7835       Site         2          34 5.882353e-02  0.0588235294    0
#> 3089  0X7847       Site         0           4 0.000000e+00  0.0000000000    0
#> 3090  0X7893       Site         3          55 5.454545e-02  0.0545454545    0
#> 3091  0X7942       Site         0          12 0.000000e+00  0.0000000000    0
#> 3092  0X8026       Site         2          22 9.090909e-02  0.0909090909    0
#> 3093  0X8090       Site         4          65 6.153846e-02  0.0615384615    0
#> 3094  0X8109       Site         5          22 2.272727e-01  0.2272727273    1
#> 3095  0X8116       Site         4          64 6.250000e-02  0.0625000000    0
#> 3096  0X8275       Site         0          12 0.000000e+00  0.0000000000    0
#> 3097  0X8279       Site         0           5 0.000000e+00  0.0000000000    0
#> 3098   0X838       Site        23          45 5.111111e-01  0.5111111111    2
#> 3099  0X8506       Site         7          21 3.333333e-01  0.3333333333    2
#> 3100  0X8581       Site         1          12 8.333333e-02  0.0833333333    0
#> 3101  0X8676       Site         0           9 0.000000e+00  0.0000000000    0
#> 3102  0X8746       Site         0          21 0.000000e+00  0.0000000000    0
#> 3103  0X8868       Site         3          47 6.382979e-02  0.0638297872    0
#> 3104  0X8881       Site         0          16 0.000000e+00  0.0000000000    0
#> 3105  0X9034       Site         1           6 1.666667e-01  0.1666666667    0
#> 3106  0X9152       Site         1           6 1.666667e-01  0.1666666667    0
#> 3107  0X9166       Site         4          56 7.142857e-02  0.0714285714    0
#> 3108  0X9252       Site        13          60 2.166667e-01  0.2166666667    1
#> 3109  0X9289       Site        11          12 9.166667e-01  0.9166666667    2
#> 3110   0X933       Site         2          28 7.142857e-02  0.0714285714    0
#> 3111  0X9377       Site         2          66 3.030303e-02  0.0303030303    0
#> 3112  0X9392       Site         5          67 7.462687e-02  0.0746268657    0
#> 3113  0X9451       Site         1          16 6.250000e-02  0.0625000000    0
#> 3114  0X9490       Site        20          85 2.352941e-01  0.2352941176    1
#> 3115  0X9587       Site         1          18 5.555556e-02  0.0555555556    0
#> 3116  0X9626       Site         2          40 5.000000e-02  0.0500000000    0
#> 3117  0X9817       Site         1          12 8.333333e-02  0.0833333333    0
#> 3118  0X9890       Site         1          12 8.333333e-02  0.0833333333    0
#> 3119  0X9942       Site         1          10 1.000000e-01  0.1000000000    0
#> 3120   0X100       Site         1          17 5.882353e-02  0.0588235294    0
#> 3121  0X1190       Site         1           9 1.111111e-01  0.1111111111    0
#> 3122  0X1284       Site         4          64 6.250000e-02  0.0625000000    0
#> 3123  0X1347       Site        10          45 2.222222e-01  0.2222222222    1
#> 3124  0X1437       Site         2          53 3.773585e-02  0.0377358491    0
#> 3125  0X1496       Site         2           6 3.333333e-01  0.3333333333    2
#> 3126  0X1629       Site         2          22 9.090909e-02  0.0909090909    0
#> 3127  0X1675       Site        12          23 5.217391e-01  0.5217391304    2
#> 3128  0X1691       Site         1          16 6.250000e-02  0.0625000000    0
#> 3129  0X1781       Site         1           5 2.000000e-01  0.2000000000    1
#> 3130  0X1799       Site         0           6 0.000000e+00  0.0000000000    0
#> 3131  0X1803       Site         8          21 3.809524e-01  0.3809523810    2
#> 3132  0X1823       Site         1          22 4.545455e-02  0.0454545455    0
#> 3133  0X1907       Site         0           6 0.000000e+00  0.0000000000    0
#> 3134  0X1946       Site         1          15 6.666667e-02  0.0666666667    0
#> 3135  0X2137       Site         3          17 1.764706e-01  0.1764705882    0
#> 3136  0X2164       Site         0           5 0.000000e+00  0.0000000000    0
#> 3137  0X2330       Site         1          12 8.333333e-02  0.0833333333    0
#> 3138  0X2353       Site         1          11 9.090909e-02  0.0909090909    0
#> 3139  0X2373       Site         1          11 9.090909e-02  0.0909090909    0
#> 3140  0X2477       Site        10          50 2.000000e-01  0.2000000000    1
#> 3141  0X2479       Site         2          27 7.407407e-02  0.0740740741    0
#> 3142  0X2483       Site         2           5 4.000000e-01  0.4000000000    2
#> 3143  0X2516       Site         5          86 5.813953e-02  0.0581395349    0
#> 3144  0X2628       Site        39          81 4.814815e-01  0.4814814815    2
#> 3145  0X2689       Site         0           5 0.000000e+00  0.0000000000    0
#> 3146  0X2775       Site         3          53 5.660377e-02  0.0566037736    0
#> 3147  0X2801       Site         1          41 2.439024e-02  0.0243902439    0
#> 3148  0X2807       Site         2          30 6.666667e-02  0.0666666667    0
#> 3149  0X2811       Site         0          10 0.000000e+00  0.0000000000    0
#> 3150  0X3017       Site        20          81 2.469136e-01  0.2469135802    1
#> 3151  0X3315       Site         3          48 6.250000e-02  0.0625000000    0
#> 3152   0X347       Site         6          28 2.142857e-01  0.2142857143    1
#> 3153  0X3497       Site         6          24 2.500000e-01  0.2500000000    1
#> 3154  0X3560       Site         2          41 4.878049e-02  0.0487804878    0
#> 3155  0X3599       Site         3          64 4.687500e-02  0.0468750000    0
#> 3156  0X3606       Site         0          12 0.000000e+00  0.0000000000    0
#> 3157  0X3651       Site         2          23 8.695652e-02  0.0869565217    0
#> 3158  0X3685       Site         0          18 0.000000e+00  0.0000000000    0
#> 3159  0X3706       Site         2          10 2.000000e-01  0.2000000000    1
#> 3160  0X3816       Site         6          24 2.500000e-01  0.2500000000    1
#> 3161  0X3849       Site         0          12 0.000000e+00  0.0000000000    0
#> 3162  0X3869       Site         4          68 5.882353e-02  0.0588235294    0
#> 3163  0X3912       Site         1          12 8.333333e-02  0.0833333333    0
#> 3164  0X3931       Site         3          51 5.882353e-02  0.0588235294    0
#> 3165  0X3944       Site         1          23 4.347826e-02  0.0434782609    0
#> 3166  0X3960       Site         6          22 2.727273e-01  0.2727272727    1
#> 3167  0X4081       Site         0          33 0.000000e+00  0.0000000000    0
#> 3168  0X4119       Site         1          17 5.882353e-02  0.0588235294    0
#> 3169   0X412       Site         3          54 5.555556e-02  0.0555555556    0
#> 3170  0X4126       Site         9          39 2.307692e-01  0.2307692308    1
#> 3171  0X4180       Site         0          24 0.000000e+00  0.0000000000    0
#> 3172  0X4326       Site         2          33 6.060606e-02  0.0606060606    0
#> 3173  0X4334       Site         3          38 7.894737e-02  0.0789473684    0
#> 3174  0X4349       Site        17          70 2.428571e-01  0.2428571429    1
#> 3175  0X4537       Site         3          34 8.823529e-02  0.0882352941    0
#> 3176  0X4618       Site         1          46 2.173913e-02  0.0217391304    0
#> 3177  0X4731       Site         1          21 4.761905e-02  0.0476190476    0
#> 3178  0X4903       Site        25          82 3.048780e-01  0.3048780488    2
#> 3179  0X4936       Site         1          17 5.882353e-02  0.0588235294    0
#> 3180  0X4982       Site         1          18 5.555556e-02  0.0555555556    0
#> 3181  0X5156       Site         6          12 5.000000e-01  0.5000000000    2
#> 3182  0X5157       Site         4          17 2.352941e-01  0.2352941176    1
#> 3183  0X5236       Site         2           6 3.333333e-01  0.3333333333    2
#> 3184  0X5551       Site         4          65 6.153846e-02  0.0615384615    0
#> 3185  0X5565       Site         4          69 5.797101e-02  0.0579710145    0
#> 3186  0X5617       Site         4          18 2.222222e-01  0.2222222222    1
#> 3187  0X5650       Site         1          17 5.882353e-02  0.0588235294    0
#> 3188   0X583       Site         4          13 3.076923e-01  0.3076923077    2
#> 3189  0X5873       Site         2          33 6.060606e-02  0.0606060606    0
#> 3190  0X5899       Site         3          52 5.769231e-02  0.0576923077    0
#> 3191  0X5900       Site        15          55 2.727273e-01  0.2727272727    1
#> 3192  0X5934       Site         1           6 1.666667e-01  0.1666666667    0
#> 3193  0X5988       Site         1          18 5.555556e-02  0.0555555556    0
#> 3194  0X5993       Site         1          41 2.439024e-02  0.0243902439    0
#> 3195  0X6289       Site         2          62 3.225806e-02  0.0322580645    0
#> 3196  0X6329       Site         1          23 4.347826e-02  0.0434782609    0
#> 3197  0X6353       Site         0           6 0.000000e+00  0.0000000000    0
#> 3198  0X6370       Site        10          34 2.941176e-01  0.2941176471    1
#> 3199  0X6457       Site         0           6 0.000000e+00  0.0000000000    0
#> 3200  0X6509       Site         3          30 1.000000e-01  0.1000000000    0
#> 3201  0X6555       Site         1          10 1.000000e-01  0.1000000000    0
#> 3202  0X6577       Site         1           9 1.111111e-01  0.1111111111    0
#> 3203  0X6634       Site         0          11 0.000000e+00  0.0000000000    0
#> 3204  0X6662       Site         0           6 0.000000e+00  0.0000000000    0
#> 3205  0X6711       Site         2          64 3.125000e-02  0.0312500000    0
#> 3206  0X6717       Site         1          22 4.545455e-02  0.0454545455    0
#> 3207  0X6725       Site         0           5 0.000000e+00  0.0000000000    0
#> 3208  0X6747       Site         1          50 2.000000e-02  0.0200000000    0
#> 3209  0X6786       Site         1          11 9.090909e-02  0.0909090909    0
#> 3210  0X6811       Site         1          11 9.090909e-02  0.0909090909    0
#> 3211  0X6847       Site         2          55 3.636364e-02  0.0363636364    0
#> 3212  0X6907       Site         3          50 6.000000e-02  0.0600000000    0
#> 3213  0X7039       Site         3          11 2.727273e-01  0.2727272727    1
#> 3214  0X7044       Site         2          32 6.250000e-02  0.0625000000    0
#> 3215  0X7081       Site         4          54 7.407407e-02  0.0740740741    0
#> 3216   0X712       Site         0           6 0.000000e+00  0.0000000000    0
#> 3217  0X7203       Site         2          46 4.347826e-02  0.0434782609    0
#> 3218  0X7219       Site         1          12 8.333333e-02  0.0833333333    0
#> 3219  0X7225       Site        25          51 4.901961e-01  0.4901960784    2
#> 3220  0X7261       Site         2          38 5.263158e-02  0.0526315789    0
#> 3221   0X728       Site         2          29 6.896552e-02  0.0689655172    0
#> 3222  0X7281       Site         4          22 1.818182e-01  0.1818181818    0
#> 3223  0X7507       Site         2          27 7.407407e-02  0.0740740741    0
#> 3224  0X7589       Site         3          11 2.727273e-01  0.2727272727    1
#> 3225  0X7633       Site         4          33 1.212121e-01  0.1212121212    0
#> 3226  0X7654       Site         1          28 3.571429e-02  0.0357142857    0
#> 3227  0X7680       Site         3          53 5.660377e-02  0.0566037736    0
#> 3228   0X775       Site         3           6 5.000000e-01  0.5000000000    2
#> 3229  0X7759       Site        16          35 4.571429e-01  0.4571428571    2
#> 3230  0X7772       Site         1          56 1.785714e-02  0.0178571429    0
#> 3231  0X7835       Site         2          34 5.882353e-02  0.0588235294    0
#> 3232  0X7847       Site         0           4 0.000000e+00  0.0000000000    0
#> 3233  0X7893       Site        21          55 3.818182e-01  0.3818181818    2
#> 3234  0X7942       Site         0          12 0.000000e+00  0.0000000000    0
#> 3235  0X8026       Site         1          22 4.545455e-02  0.0454545455    0
#> 3236  0X8090       Site         3          65 4.615385e-02  0.0461538462    0
#> 3237  0X8109       Site         1          22 4.545455e-02  0.0454545455    0
#> 3238  0X8116       Site         4          64 6.250000e-02  0.0625000000    0
#> 3239  0X8275       Site         1          12 8.333333e-02  0.0833333333    0
#> 3240  0X8279       Site         0           5 0.000000e+00  0.0000000000    0
#> 3241   0X838       Site        10          45 2.222222e-01  0.2222222222    1
#> 3242  0X8506       Site         1          21 4.761905e-02  0.0476190476    0
#> 3243  0X8581       Site         5          12 4.166667e-01  0.4166666667    2
#> 3244  0X8676       Site         4           9 4.444444e-01  0.4444444444    2
#> 3245  0X8746       Site         8          21 3.809524e-01  0.3809523810    2
#> 3246  0X8868       Site         3          47 6.382979e-02  0.0638297872    0
#> 3247  0X8881       Site         1          16 6.250000e-02  0.0625000000    0
#> 3248  0X9034       Site         0           6 0.000000e+00  0.0000000000    0
#> 3249  0X9152       Site         0           6 0.000000e+00  0.0000000000    0
#> 3250  0X9166       Site         4          56 7.142857e-02  0.0714285714    0
#> 3251  0X9252       Site        18          60 3.000000e-01  0.3000000000    2
#> 3252  0X9289       Site         1          12 8.333333e-02  0.0833333333    0
#> 3253   0X933       Site        11          28 3.928571e-01  0.3928571429    2
#> 3254  0X9377       Site         4          66 6.060606e-02  0.0606060606    0
#> 3255  0X9392       Site         5          67 7.462687e-02  0.0746268657    0
#> 3256  0X9451       Site         1          16 6.250000e-02  0.0625000000    0
#> 3257  0X9490       Site         5          85 5.882353e-02  0.0588235294    0
#> 3258  0X9587       Site         0          18 0.000000e+00  0.0000000000    0
#> 3259  0X9626       Site         1          40 2.500000e-02  0.0250000000    0
#> 3260  0X9817       Site         1          12 8.333333e-02  0.0833333333    0
#> 3261  0X9890       Site         1          12 8.333333e-02  0.0833333333    0
#> 3262  0X9942       Site         1          10 1.000000e-01  0.1000000000    0
#> 3263   0X100       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3264  0X1190       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3265  0X1284       Site        20         216 9.259259e+00  9.2592592593   NA
#> 3266  0X1347       Site        16         216 7.407407e+00  7.4074074074   NA
#> 3267  0X1437       Site        16         216 7.407407e+00  7.4074074074   NA
#> 3268  0X1496       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3269  0X1629       Site         4         216 1.851852e+00  1.8518518519   NA
#> 3270  0X1675       Site        24         216 1.111111e+01 11.1111111111   NA
#> 3271  0X1691       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3272  0X1781       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3273  0X1799       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3274  0X1803       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3275  0X1823       Site        24         216 1.111111e+01 11.1111111111   NA
#> 3276  0X1907       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3277  0X1946       Site         4         216 1.851852e+00  1.8518518519   NA
#> 3278  0X2137       Site        20         216 9.259259e+00  9.2592592593   NA
#> 3279  0X2164       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3280  0X2330       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3281  0X2353       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3282  0X2373       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3283  0X2477       Site        32         216 1.481481e+01 14.8148148148   NA
#> 3284  0X2479       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3285  0X2483       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3286  0X2516       Site        56         216 2.592593e+01 25.9259259259   NA
#> 3287  0X2628       Site        20         216 9.259259e+00  9.2592592593   NA
#> 3288  0X2689       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3289  0X2775       Site        21         216 9.722222e+00  9.7222222222   NA
#> 3290  0X2801       Site        16         216 7.407407e+00  7.4074074074   NA
#> 3291  0X2807       Site        25         216 1.157407e+01 11.5740740741   NA
#> 3292  0X2811       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3293  0X3017       Site        25         216 1.157407e+01 11.5740740741   NA
#> 3294  0X3315       Site        37         216 1.712963e+01 17.1296296296   NA
#> 3295   0X347       Site        28         216 1.296296e+01 12.9629629630   NA
#> 3296  0X3497       Site        16         216 7.407407e+00  7.4074074074   NA
#> 3297  0X3560       Site        20         216 9.259259e+00  9.2592592593   NA
#> 3298  0X3599       Site        20         216 9.259259e+00  9.2592592593   NA
#> 3299  0X3606       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3300  0X3651       Site         4         216 1.851852e+00  1.8518518519   NA
#> 3301  0X3685       Site        16         216 7.407407e+00  7.4074074074   NA
#> 3302  0X3706       Site        16         216 7.407407e+00  7.4074074074   NA
#> 3303  0X3816       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3304  0X3849       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3305  0X3869       Site        24         216 1.111111e+01 11.1111111111   NA
#> 3306  0X3912       Site         1         216 4.629630e-01  0.4629629630   NA
#> 3307  0X3931       Site        20         216 9.259259e+00  9.2592592593   NA
#> 3308  0X3944       Site        16         216 7.407407e+00  7.4074074074   NA
#> 3309  0X3960       Site         9         216 4.166667e+00  4.1666666667   NA
#> 3310  0X4081       Site        12         216 5.555556e+00  5.5555555556   NA
#> 3311  0X4119       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3312   0X412       Site        32         216 1.481481e+01 14.8148148148   NA
#> 3313  0X4126       Site        16         216 7.407407e+00  7.4074074074   NA
#> 3314  0X4180       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3315  0X4326       Site         8         216 3.703704e+00  3.7037037037   NA
#> 3316  0X4334       Site        20         216 9.259259e+00  9.2592592593   NA
#> 3317  0X4349       Site        16         216 7.407407e+00  7.4074074074   NA
#> 3318  0X4537       Site        16         216 7.407407e+00  7.4074074074   NA
#> 3319  0X4618       Site        12         216 5.555556e+00  5.5555555556   NA
#> 3320  0X4731       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3321  0X4903       Site        28         216 1.296296e+01 12.9629629630   NA
#> 3322  0X4936       Site         4         216 1.851852e+00  1.8518518519   NA
#> 3323  0X4982       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3324  0X5156       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3325  0X5157       Site         4         216 1.851852e+00  1.8518518519   NA
#> 3326  0X5236       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3327  0X5551       Site        48         216 2.222222e+01 22.2222222222   NA
#> 3328  0X5565       Site        20         216 9.259259e+00  9.2592592593   NA
#> 3329  0X5617       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3330  0X5650       Site        24         216 1.111111e+01 11.1111111111   NA
#> 3331   0X583       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3332  0X5873       Site        28         216 1.296296e+01 12.9629629630   NA
#> 3333  0X5899       Site        24         216 1.111111e+01 11.1111111111   NA
#> 3334  0X5900       Site        16         216 7.407407e+00  7.4074074074   NA
#> 3335  0X5934       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3336  0X5988       Site         8         216 3.703704e+00  3.7037037037   NA
#> 3337  0X5993       Site         9         216 4.166667e+00  4.1666666667   NA
#> 3338  0X6289       Site        16         216 7.407407e+00  7.4074074074   NA
#> 3339  0X6329       Site         8         216 3.703704e+00  3.7037037037   NA
#> 3340  0X6353       Site         8         216 3.703704e+00  3.7037037037   NA
#> 3341  0X6370       Site         8         216 3.703704e+00  3.7037037037   NA
#> 3342  0X6457       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3343  0X6509       Site        24         216 1.111111e+01 11.1111111111   NA
#> 3344  0X6555       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3345  0X6577       Site         4         216 1.851852e+00  1.8518518519   NA
#> 3346  0X6634       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3347  0X6662       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3348  0X6711       Site        20         216 9.259259e+00  9.2592592593   NA
#> 3349  0X6717       Site        10         216 4.629630e+00  4.6296296296   NA
#> 3350  0X6725       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3351  0X6747       Site        20         216 9.259259e+00  9.2592592593   NA
#> 3352  0X6786       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3353  0X6811       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3354  0X6847       Site        32         216 1.481481e+01 14.8148148148   NA
#> 3355  0X6907       Site        20         216 9.259259e+00  9.2592592593   NA
#> 3356  0X7039       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3357  0X7044       Site        16         216 7.407407e+00  7.4074074074   NA
#> 3358  0X7081       Site        24         216 1.111111e+01 11.1111111111   NA
#> 3359   0X712       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3360  0X7203       Site        16         216 7.407407e+00  7.4074074074   NA
#> 3361  0X7219       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3362  0X7225       Site        12         216 5.555556e+00  5.5555555556   NA
#> 3363  0X7261       Site        16         216 7.407407e+00  7.4074074074   NA
#> 3364   0X728       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3365  0X7281       Site        12         216 5.555556e+00  5.5555555556   NA
#> 3366  0X7507       Site        12         216 5.555556e+00  5.5555555556   NA
#> 3367  0X7589       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3368  0X7633       Site        24         216 1.111111e+01 11.1111111111   NA
#> 3369  0X7654       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3370  0X7680       Site        16         216 7.407407e+00  7.4074074074   NA
#> 3371   0X775       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3372  0X7759       Site        16         216 7.407407e+00  7.4074074074   NA
#> 3373  0X7772       Site        32         216 1.481481e+01 14.8148148148   NA
#> 3374  0X7835       Site        20         216 9.259259e+00  9.2592592593   NA
#> 3375  0X7847       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3376  0X7893       Site        16         216 7.407407e+00  7.4074074074   NA
#> 3377  0X7942       Site         1         216 4.629630e-01  0.4629629630   NA
#> 3378  0X8026       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3379  0X8090       Site        16         216 7.407407e+00  7.4074074074   NA
#> 3380  0X8109       Site         8         216 3.703704e+00  3.7037037037   NA
#> 3381  0X8116       Site        16         216 7.407407e+00  7.4074074074   NA
#> 3382  0X8275       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3383  0X8279       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3384   0X838       Site        20         216 9.259259e+00  9.2592592593   NA
#> 3385  0X8506       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3386  0X8581       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3387  0X8676       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3388  0X8746       Site         8         216 3.703704e+00  3.7037037037   NA
#> 3389  0X8868       Site        16         216 7.407407e+00  7.4074074074   NA
#> 3390  0X8881       Site        12         216 5.555556e+00  5.5555555556   NA
#> 3391  0X9034       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3392  0X9152       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3393  0X9166       Site        20         216 9.259259e+00  9.2592592593   NA
#> 3394  0X9252       Site        32         216 1.481481e+01 14.8148148148   NA
#> 3395  0X9289       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3396   0X933       Site        24         216 1.111111e+01 11.1111111111   NA
#> 3397  0X9377       Site        24         216 1.111111e+01 11.1111111111   NA
#> 3398  0X9392       Site        24         216 1.111111e+01 11.1111111111   NA
#> 3399  0X9451       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3400  0X9490       Site        48         216 2.222222e+01 22.2222222222   NA
#> 3401  0X9587       Site        16         216 7.407407e+00  7.4074074074   NA
#> 3402  0X9626       Site        12         216 5.555556e+00  5.5555555556   NA
#> 3403  0X9817       Site         0         216 0.000000e+00  0.0000000000   NA
#> 3404  0X9890       Site         8         216 3.703704e+00  3.7037037037   NA
#> 3405  0X9942       Site         0         216 0.000000e+00  0.0000000000   NA
#>                MetricID SnapshotDate        StudyID
#> 1      Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 2      Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 3      Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 4      Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 5      Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 6      Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 7      Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 8      Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 9      Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 10     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 11     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 12     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 13     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 14     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 15     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 16     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 17     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 18     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 19     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 20     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 21     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 22     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 23     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 24     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 25     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 26     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 27     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 28     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 29     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 30     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 31     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 32     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 33     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 34     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 35     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 36     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 37     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 38     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 39     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 40     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 41     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 42     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 43     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 44     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 45     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 46     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 47     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 48     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 49     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 50     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 51     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 52     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 53     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 54     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 55     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 56     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 57     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 58     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 59     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 60     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 61     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 62     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 63     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 64     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 65     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 66     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 67     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 68     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 69     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 70     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 71     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 72     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 73     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 74     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 75     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 76     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 77     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 78     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 79     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 80     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 81     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 82     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 83     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 84     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 85     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 86     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 87     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 88     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 89     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 90     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 91     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 92     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 93     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 94     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 95     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 96     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 97     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 98     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 99     Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 100    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 101    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 102    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 103    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 104    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 105    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 106    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 107    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 108    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 109    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 110    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 111    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 112    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 113    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 114    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 115    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 116    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 117    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 118    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 119    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 120    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 121    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 122    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 123    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 124    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 125    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 126    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 127    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 128    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 129    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 130    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 131    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 132    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 133    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 134    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 135    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 136    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 137    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 138    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 139    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 140    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 141    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 142    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 143    Analysis_kri0001   2025-04-01 AA-AA-000-0000
#> 144    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 145    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 146    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 147    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 148    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 149    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 150    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 151    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 152    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 153    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 154    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 155    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 156    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 157    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 158    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 159    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 160    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 161    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 162    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 163    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 164    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 165    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 166    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 167    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 168    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 169    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 170    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 171    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 172    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 173    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 174    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 175    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 176    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 177    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 178    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 179    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 180    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 181    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 182    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 183    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 184    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 185    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 186    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 187    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 188    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 189    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 190    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 191    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 192    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 193    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 194    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 195    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 196    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 197    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 198    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 199    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 200    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 201    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 202    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 203    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 204    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 205    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 206    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 207    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 208    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 209    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 210    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 211    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 212    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 213    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 214    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 215    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 216    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 217    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 218    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 219    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 220    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 221    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 222    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 223    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 224    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 225    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 226    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 227    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 228    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 229    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 230    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 231    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 232    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 233    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 234    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 235    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 236    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 237    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 238    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 239    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 240    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 241    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 242    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 243    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 244    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 245    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 246    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 247    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 248    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 249    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 250    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 251    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 252    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 253    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 254    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 255    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 256    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 257    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 258    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 259    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 260    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 261    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 262    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 263    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 264    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 265    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 266    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 267    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 268    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 269    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 270    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 271    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 272    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 273    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 274    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 275    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 276    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 277    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 278    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 279    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 280    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 281    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 282    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 283    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 284    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 285    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 286    Analysis_kri0002   2025-04-01 AA-AA-000-0000
#> 287    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 288    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 289    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 290    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 291    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 292    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 293    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 294    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 295    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 296    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 297    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 298    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 299    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 300    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 301    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 302    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 303    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 304    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 305    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 306    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 307    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 308    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 309    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 310    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 311    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 312    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 313    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 314    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 315    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 316    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 317    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 318    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 319    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 320    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 321    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 322    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 323    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 324    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 325    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 326    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 327    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 328    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 329    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 330    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 331    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 332    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 333    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 334    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 335    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 336    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 337    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 338    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 339    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 340    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 341    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 342    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 343    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 344    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 345    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 346    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 347    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 348    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 349    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 350    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 351    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 352    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 353    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 354    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 355    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 356    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 357    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 358    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 359    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 360    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 361    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 362    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 363    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 364    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 365    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 366    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 367    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 368    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 369    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 370    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 371    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 372    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 373    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 374    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 375    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 376    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 377    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 378    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 379    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 380    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 381    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 382    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 383    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 384    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 385    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 386    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 387    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 388    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 389    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 390    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 391    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 392    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 393    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 394    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 395    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 396    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 397    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 398    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 399    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 400    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 401    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 402    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 403    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 404    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 405    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 406    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 407    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 408    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 409    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 410    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 411    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 412    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 413    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 414    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 415    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 416    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 417    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 418    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 419    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 420    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 421    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 422    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 423    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 424    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 425    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 426    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 427    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 428    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 429    Analysis_kri0003   2025-04-01 AA-AA-000-0000
#> 430    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 431    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 432    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 433    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 434    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 435    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 436    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 437    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 438    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 439    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 440    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 441    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 442    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 443    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 444    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 445    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 446    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 447    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 448    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 449    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 450    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 451    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 452    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 453    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 454    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 455    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 456    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 457    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 458    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 459    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 460    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 461    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 462    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 463    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 464    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 465    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 466    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 467    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 468    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 469    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 470    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 471    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 472    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 473    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 474    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 475    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 476    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 477    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 478    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 479    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 480    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 481    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 482    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 483    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 484    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 485    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 486    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 487    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 488    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 489    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 490    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 491    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 492    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 493    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 494    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 495    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 496    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 497    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 498    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 499    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 500    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 501    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 502    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 503    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 504    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 505    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 506    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 507    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 508    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 509    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 510    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 511    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 512    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 513    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 514    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 515    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 516    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 517    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 518    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 519    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 520    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 521    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 522    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 523    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 524    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 525    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 526    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 527    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 528    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 529    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 530    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 531    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 532    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 533    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 534    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 535    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 536    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 537    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 538    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 539    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 540    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 541    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 542    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 543    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 544    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 545    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 546    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 547    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 548    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 549    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 550    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 551    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 552    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 553    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 554    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 555    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 556    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 557    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 558    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 559    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 560    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 561    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 562    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 563    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 564    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 565    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 566    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 567    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 568    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 569    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 570    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 571    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 572    Analysis_kri0004   2025-04-01 AA-AA-000-0000
#> 573    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 574    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 575    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 576    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 577    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 578    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 579    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 580    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 581    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 582    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 583    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 584    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 585    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 586    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 587    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 588    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 589    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 590    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 591    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 592    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 593    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 594    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 595    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 596    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 597    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 598    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 599    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 600    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 601    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 602    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 603    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 604    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 605    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 606    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 607    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 608    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 609    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 610    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 611    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 612    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 613    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 614    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 615    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 616    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 617    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 618    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 619    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 620    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 621    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 622    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 623    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 624    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 625    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 626    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 627    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 628    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 629    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 630    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 631    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 632    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 633    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 634    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 635    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 636    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 637    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 638    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 639    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 640    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 641    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 642    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 643    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 644    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 645    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 646    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 647    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 648    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 649    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 650    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 651    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 652    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 653    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 654    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 655    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 656    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 657    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 658    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 659    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 660    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 661    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 662    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 663    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 664    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 665    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 666    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 667    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 668    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 669    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 670    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 671    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 672    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 673    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 674    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 675    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 676    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 677    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 678    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 679    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 680    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 681    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 682    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 683    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 684    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 685    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 686    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 687    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 688    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 689    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 690    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 691    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 692    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 693    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 694    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 695    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 696    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 697    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 698    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 699    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 700    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 701    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 702    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 703    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 704    Analysis_kri0005   2025-04-01 AA-AA-000-0000
#> 705    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 706    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 707    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 708    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 709    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 710    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 711    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 712    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 713    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 714    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 715    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 716    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 717    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 718    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 719    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 720    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 721    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 722    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 723    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 724    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 725    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 726    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 727    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 728    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 729    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 730    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 731    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 732    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 733    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 734    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 735    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 736    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 737    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 738    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 739    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 740    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 741    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 742    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 743    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 744    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 745    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 746    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 747    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 748    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 749    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 750    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 751    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 752    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 753    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 754    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 755    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 756    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 757    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 758    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 759    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 760    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 761    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 762    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 763    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 764    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 765    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 766    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 767    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 768    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 769    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 770    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 771    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 772    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 773    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 774    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 775    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 776    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 777    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 778    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 779    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 780    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 781    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 782    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 783    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 784    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 785    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 786    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 787    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 788    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 789    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 790    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 791    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 792    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 793    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 794    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 795    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 796    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 797    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 798    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 799    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 800    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 801    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 802    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 803    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 804    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 805    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 806    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 807    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 808    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 809    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 810    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 811    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 812    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 813    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 814    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 815    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 816    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 817    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 818    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 819    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 820    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 821    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 822    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 823    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 824    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 825    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 826    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 827    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 828    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 829    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 830    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 831    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 832    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 833    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 834    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 835    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 836    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 837    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 838    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 839    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 840    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 841    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 842    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 843    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 844    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 845    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 846    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 847    Analysis_kri0006   2025-04-01 AA-AA-000-0000
#> 848    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 849    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 850    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 851    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 852    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 853    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 854    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 855    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 856    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 857    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 858    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 859    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 860    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 861    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 862    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 863    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 864    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 865    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 866    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 867    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 868    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 869    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 870    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 871    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 872    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 873    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 874    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 875    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 876    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 877    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 878    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 879    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 880    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 881    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 882    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 883    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 884    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 885    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 886    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 887    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 888    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 889    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 890    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 891    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 892    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 893    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 894    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 895    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 896    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 897    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 898    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 899    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 900    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 901    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 902    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 903    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 904    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 905    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 906    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 907    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 908    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 909    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 910    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 911    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 912    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 913    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 914    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 915    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 916    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 917    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 918    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 919    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 920    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 921    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 922    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 923    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 924    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 925    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 926    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 927    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 928    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 929    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 930    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 931    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 932    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 933    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 934    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 935    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 936    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 937    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 938    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 939    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 940    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 941    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 942    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 943    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 944    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 945    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 946    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 947    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 948    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 949    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 950    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 951    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 952    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 953    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 954    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 955    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 956    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 957    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 958    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 959    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 960    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 961    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 962    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 963    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 964    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 965    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 966    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 967    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 968    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 969    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 970    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 971    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 972    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 973    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 974    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 975    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 976    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 977    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 978    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 979    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 980    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 981    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 982    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 983    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 984    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 985    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 986    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 987    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 988    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 989    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 990    Analysis_kri0007   2025-04-01 AA-AA-000-0000
#> 991  Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 992  Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 993  Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 994  Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 995  Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 996  Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 997  Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 998  Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 999  Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1000 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1001 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1002 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1003 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1004 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1005 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1006 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1007 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1008 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1009 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1010 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1011 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1012 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1013 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1014 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1015 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1016 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1017 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1018 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1019 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1020 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1021 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1022 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1023 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1024 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1025 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1026 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1027 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1028 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1029 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1030 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1031 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1032 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1033 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1034 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1035 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1036 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1037 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1038 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1039 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1040 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1041 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1042 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1043 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1044 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1045 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1046 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1047 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1048 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1049 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1050 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1051 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1052 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1053 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1054 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1055 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1056 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1057 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1058 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1059 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1060 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1061 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1062 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1063 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1064 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1065 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1066 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1067 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1068 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1069 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1070 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1071 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1072 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1073 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1074 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1075 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1076 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1077 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1078 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1079 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1080 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1081 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1082 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1083 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1084 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1085 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1086 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1087 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1088 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1089 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1090 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1091 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1092 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1093 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1094 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1095 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1096 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1097 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1098 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1099 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1100 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1101 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1102 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1103 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1104 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1105 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1106 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1107 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1108 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1109 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1110 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1111 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1112 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1113 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1114 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1115 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1116 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1117 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1118 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1119 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1120 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1121 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1122 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1123 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1124 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1125 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1126 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1127 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1128 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1129 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1130 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1131 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1132 Analysis_kri0007-2   2025-04-01 AA-AA-000-0000
#> 1133   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1134   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1135   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1136   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1137   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1138   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1139   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1140   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1141   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1142   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1143   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1144   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1145   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1146   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1147   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1148   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1149   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1150   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1151   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1152   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1153   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1154   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1155   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1156   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1157   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1158   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1159   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1160   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1161   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1162   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1163   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1164   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1165   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1166   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1167   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1168   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1169   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1170   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1171   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1172   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1173   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1174   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1175   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1176   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1177   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1178   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1179   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1180   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1181   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1182   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1183   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1184   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1185   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1186   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1187   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1188   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1189   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1190   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1191   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1192   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1193   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1194   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1195   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1196   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1197   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1198   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1199   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1200   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1201   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1202   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1203   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1204   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1205   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1206   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1207   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1208   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1209   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1210   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1211   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1212   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1213   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1214   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1215   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1216   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1217   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1218   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1219   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1220   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1221   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1222   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1223   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1224   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1225   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1226   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1227   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1228   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1229   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1230   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1231   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1232   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1233   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1234   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1235   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1236   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1237   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1238   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1239   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1240   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1241   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1242   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1243   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1244   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1245   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1246   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1247   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1248   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1249   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1250   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1251   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1252   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1253   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1254   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1255   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1256   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1257   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1258   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1259   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1260   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1261   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1262   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1263   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1264   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1265   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1266   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1267   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1268   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1269   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1270   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1271   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1272   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1273   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1274   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1275   Analysis_kri0008   2025-04-01 AA-AA-000-0000
#> 1276   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1277   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1278   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1279   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1280   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1281   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1282   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1283   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1284   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1285   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1286   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1287   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1288   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1289   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1290   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1291   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1292   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1293   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1294   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1295   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1296   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1297   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1298   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1299   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1300   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1301   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1302   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1303   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1304   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1305   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1306   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1307   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1308   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1309   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1310   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1311   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1312   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1313   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1314   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1315   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1316   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1317   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1318   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1319   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1320   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1321   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1322   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1323   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1324   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1325   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1326   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1327   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1328   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1329   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1330   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1331   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1332   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1333   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1334   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1335   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1336   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1337   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1338   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1339   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1340   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1341   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1342   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1343   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1344   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1345   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1346   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1347   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1348   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1349   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1350   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1351   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1352   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1353   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1354   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1355   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1356   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1357   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1358   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1359   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1360   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1361   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1362   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1363   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1364   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1365   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1366   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1367   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1368   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1369   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1370   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1371   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1372   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1373   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1374   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1375   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1376   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1377   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1378   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1379   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1380   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1381   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1382   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1383   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1384   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1385   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1386   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1387   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1388   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1389   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1390   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1391   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1392   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1393   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1394   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1395   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1396   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1397   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1398   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1399   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1400   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1401   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1402   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1403   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1404   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1405   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1406   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1407   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1408   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1409   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1410   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1411   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1412   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1413   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1414   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1415   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1416   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1417   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1418   Analysis_kri0009   2025-04-01 AA-AA-000-0000
#> 1419   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1420   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1421   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1422   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1423   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1424   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1425   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1426   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1427   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1428   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1429   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1430   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1431   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1432   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1433   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1434   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1435   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1436   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1437   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1438   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1439   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1440   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1441   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1442   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1443   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1444   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1445   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1446   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1447   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1448   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1449   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1450   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1451   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1452   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1453   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1454   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1455   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1456   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1457   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1458   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1459   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1460   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1461   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1462   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1463   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1464   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1465   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1466   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1467   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1468   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1469   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1470   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1471   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1472   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1473   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1474   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1475   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1476   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1477   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1478   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1479   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1480   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1481   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1482   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1483   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1484   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1485   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1486   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1487   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1488   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1489   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1490   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1491   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1492   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1493   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1494   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1495   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1496   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1497   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1498   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1499   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1500   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1501   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1502   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1503   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1504   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1505   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1506   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1507   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1508   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1509   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1510   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1511   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1512   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1513   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1514   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1515   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1516   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1517   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1518   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1519   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1520   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1521   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1522   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1523   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1524   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1525   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1526   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1527   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1528   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1529   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1530   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1531   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1532   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1533   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1534   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1535   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1536   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1537   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1538   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1539   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1540   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1541   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1542   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1543   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1544   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1545   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1546   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1547   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1548   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1549   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1550   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1551   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1552   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1553   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1554   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1555   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1556   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1557   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1558   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1559   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1560   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1561   Analysis_kri0010   2025-04-01 AA-AA-000-0000
#> 1562   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1563   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1564   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1565   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1566   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1567   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1568   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1569   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1570   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1571   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1572   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1573   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1574   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1575   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1576   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1577   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1578   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1579   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1580   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1581   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1582   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1583   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1584   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1585   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1586   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1587   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1588   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1589   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1590   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1591   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1592   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1593   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1594   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1595   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1596   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1597   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1598   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1599   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1600   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1601   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1602   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1603   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1604   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1605   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1606   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1607   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1608   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1609   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1610   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1611   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1612   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1613   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1614   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1615   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1616   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1617   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1618   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1619   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1620   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1621   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1622   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1623   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1624   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1625   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1626   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1627   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1628   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1629   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1630   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1631   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1632   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1633   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1634   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1635   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1636   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1637   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1638   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1639   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1640   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1641   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1642   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1643   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1644   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1645   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1646   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1647   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1648   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1649   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1650   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1651   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1652   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1653   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1654   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1655   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1656   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1657   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1658   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1659   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1660   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1661   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1662   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1663   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1664   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1665   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1666   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1667   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1668   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1669   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1670   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1671   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1672   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1673   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1674   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1675   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1676   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1677   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1678   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1679   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1680   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1681   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1682   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1683   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1684   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1685   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1686   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1687   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1688   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1689   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1690   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1691   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1692   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1693   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1694   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1695   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1696   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1697   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1698   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1699   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1700   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1701   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1702   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1703   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1704   Analysis_kri0011   2025-04-01 AA-AA-000-0000
#> 1705   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1706   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1707   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1708   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1709   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1710   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1711   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1712   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1713   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1714   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1715   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1716   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1717   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1718   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1719   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1720   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1721   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1722   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1723   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1724   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1725   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1726   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1727   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1728   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1729   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1730   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1731   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1732   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1733   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1734   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1735   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1736   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1737   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1738   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1739   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1740   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1741   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1742   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1743   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1744   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1745   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1746   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1747   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1748   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1749   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1750   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1751   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1752   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1753   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1754   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1755   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1756   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1757   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1758   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1759   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1760   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1761   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1762   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1763   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1764   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1765   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1766   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1767   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1768   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1769   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1770   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1771   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1772   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1773   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1774   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1775   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1776   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1777   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1778   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1779   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1780   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1781   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1782   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1783   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1784   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1785   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1786   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1787   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1788   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1789   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1790   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1791   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1792   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1793   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1794   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1795   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1796   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1797   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1798   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1799   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1800   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1801   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1802   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1803   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1804   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1805   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1806   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1807   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1808   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1809   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1810   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1811   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1812   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1813   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1814   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1815   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1816   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1817   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1818   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1819   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1820   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1821   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1822   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1823   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1824   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1825   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1826   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1827   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1828   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1829   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1830   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1831   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1832   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1833   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1834   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1835   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1836   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1837   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1838   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1839   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1840   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1841   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1842   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1843   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1844   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1845   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1846   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1847   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1848   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1849   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1850   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1851   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1852   Analysis_kri0012   2025-04-01 AA-AA-000-0000
#> 1853   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1854   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1855   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1856   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1857   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1858   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1859   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1860   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1861   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1862   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1863   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1864   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1865   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1866   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1867   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1868   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1869   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1870   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1871   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1872   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1873   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1874   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1875   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1876   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1877   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1878   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1879   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1880   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1881   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1882   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1883   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1884   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1885   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1886   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1887   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1888   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1889   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1890   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1891   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1892   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1893   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1894   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1895   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1896   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1897   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1898   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1899   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1900   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1901   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1902   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1903   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1904   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1905   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1906   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1907   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1908   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1909   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1910   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1911   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1912   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1913   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1914   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1915   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1916   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1917   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1918   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1919   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1920   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1921   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1922   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1923   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1924   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1925   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1926   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1927   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1928   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1929   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1930   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1931   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1932   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1933   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1934   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1935   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1936   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1937   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1938   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1939   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1940   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1941   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1942   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1943   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1944   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1945   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1946   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1947   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1948   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1949   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1950   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1951   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1952   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1953   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1954   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1955   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1956   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1957   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1958   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1959   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1960   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1961   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1962   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1963   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1964   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1965   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1966   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1967   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1968   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1969   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1970   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1971   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1972   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1973   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1974   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1975   Analysis_kri0013   2025-04-01 AA-AA-000-0000
#> 1976   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 1977   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 1978   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 1979   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 1980   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 1981   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 1982   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 1983   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 1984   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 1985   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 1986   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 1987   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 1988   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 1989   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 1990   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 1991   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 1992   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 1993   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 1994   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 1995   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 1996   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 1997   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 1998   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 1999   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2000   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2001   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2002   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2003   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2004   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2005   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2006   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2007   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2008   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2009   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2010   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2011   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2012   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2013   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2014   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2015   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2016   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2017   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2018   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2019   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2020   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2021   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2022   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2023   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2024   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2025   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2026   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2027   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2028   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2029   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2030   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2031   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2032   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2033   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2034   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2035   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2036   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2037   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2038   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2039   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2040   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2041   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2042   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2043   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2044   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2045   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2046   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2047   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2048   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2049   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2050   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2051   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2052   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2053   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2054   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2055   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2056   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2057   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2058   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2059   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2060   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2061   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2062   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2063   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2064   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2065   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2066   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2067   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2068   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2069   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2070   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2071   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2072   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2073   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2074   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2075   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2076   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2077   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2078   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2079   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2080   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2081   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2082   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2083   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2084   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2085   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2086   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2087   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2088   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2089   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2090   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2091   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2092   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2093   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2094   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2095   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2096   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2097   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2098   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2099   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2100   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2101   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2102   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2103   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2104   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2105   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2106   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2107   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2108   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2109   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2110   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2111   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2112   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2113   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2114   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2115   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2116   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2117   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2118   Analysis_kri0014   2025-04-01 AA-AA-000-0000
#> 2119   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2120   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2121   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2122   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2123   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2124   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2125   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2126   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2127   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2128   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2129   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2130   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2131   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2132   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2133   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2134   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2135   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2136   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2137   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2138   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2139   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2140   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2141   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2142   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2143   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2144   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2145   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2146   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2147   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2148   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2149   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2150   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2151   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2152   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2153   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2154   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2155   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2156   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2157   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2158   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2159   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2160   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2161   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2162   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2163   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2164   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2165   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2166   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2167   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2168   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2169   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2170   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2171   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2172   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2173   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2174   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2175   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2176   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2177   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2178   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2179   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2180   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2181   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2182   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2183   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2184   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2185   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2186   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2187   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2188   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2189   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2190   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2191   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2192   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2193   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2194   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2195   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2196   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2197   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2198   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2199   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2200   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2201   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2202   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2203   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2204   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2205   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2206   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2207   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2208   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2209   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2210   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2211   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2212   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2213   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2214   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2215   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2216   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2217   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2218   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2219   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2220   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2221   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2222   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2223   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2224   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2225   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2226   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2227   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2228   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2229   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2230   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2231   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2232   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2233   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2234   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2235   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2236   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2237   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2238   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2239   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2240   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2241   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2242   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2243   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2244   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2245   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2246   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2247   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2248   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2249   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2250   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2251   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2252   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2253   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2254   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2255   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2256   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2257   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2258   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2259   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2260   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2261   Analysis_kri0015   2025-04-01 AA-AA-000-0000
#> 2262   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2263   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2264   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2265   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2266   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2267   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2268   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2269   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2270   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2271   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2272   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2273   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2274   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2275   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2276   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2277   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2278   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2279   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2280   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2281   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2282   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2283   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2284   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2285   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2286   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2287   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2288   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2289   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2290   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2291   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2292   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2293   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2294   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2295   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2296   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2297   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2298   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2299   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2300   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2301   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2302   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2303   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2304   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2305   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2306   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2307   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2308   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2309   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2310   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2311   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2312   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2313   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2314   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2315   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2316   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2317   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2318   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2319   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2320   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2321   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2322   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2323   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2324   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2325   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2326   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2327   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2328   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2329   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2330   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2331   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2332   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2333   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2334   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2335   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2336   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2337   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2338   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2339   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2340   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2341   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2342   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2343   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2344   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2345   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2346   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2347   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2348   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2349   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2350   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2351   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2352   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2353   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2354   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2355   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2356   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2357   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2358   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2359   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2360   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2361   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2362   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2363   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2364   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2365   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2366   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2367   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2368   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2369   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2370   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2371   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2372   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2373   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2374   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2375   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2376   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2377   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2378   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2379   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2380   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2381   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2382   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2383   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2384   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2385   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2386   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2387   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2388   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2389   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2390   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2391   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2392   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2393   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2394   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2395   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2396   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2397   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2398   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2399   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2400   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2401   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2402   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2403   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2404   Analysis_kri0019   2025-04-01 AA-AA-000-0000
#> 2405  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2406  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2407  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2408  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2409  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2410  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2411  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2412  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2413  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2414  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2415  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2416  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2417  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2418  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2419  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2420  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2421  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2422  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2423  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2424  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2425  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2426  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2427  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2428  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2429  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2430  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2431  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2432  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2433  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2434  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2435  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2436  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2437  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2438  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2439  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2440  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2441  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2442  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2443  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2444  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2445  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2446  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2447  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2448  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2449  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2450  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2451  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2452  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2453  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2454  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2455  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2456  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2457  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2458  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2459  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2460  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2461  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2462  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2463  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2464  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2465  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2466  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2467  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2468  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2469  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2470  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2471  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2472  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2473  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2474  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2475  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2476  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2477  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2478  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2479  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2480  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2481  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2482  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2483  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2484  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2485  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2486  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2487  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2488  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2489  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2490  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2491  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2492  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2493  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2494  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2495  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2496  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2497  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2498  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2499  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2500  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2501  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2502  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2503  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2504  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2505  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2506  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2507  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2508  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2509  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2510  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2511  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2512  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2513  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2514  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2515  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2516  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2517  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2518  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2519  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2520  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2521  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2522  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2523  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2524  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2525  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2526  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2527  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2528  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2529  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2530  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2531  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2532  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2533  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2534  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2535  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2536  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2537  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2538  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2539  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2540  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2541  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2542  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2543  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2544  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2545  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2546  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2547  Analysis_kri0020a   2025-04-01 AA-AA-000-0000
#> 2548  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2549  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2550  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2551  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2552  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2553  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2554  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2555  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2556  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2557  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2558  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2559  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2560  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2561  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2562  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2563  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2564  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2565  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2566  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2567  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2568  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2569  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2570  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2571  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2572  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2573  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2574  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2575  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2576  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2577  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2578  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2579  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2580  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2581  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2582  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2583  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2584  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2585  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2586  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2587  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2588  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2589  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2590  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2591  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2592  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2593  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2594  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2595  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2596  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2597  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2598  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2599  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2600  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2601  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2602  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2603  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2604  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2605  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2606  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2607  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2608  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2609  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2610  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2611  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2612  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2613  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2614  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2615  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2616  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2617  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2618  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2619  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2620  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2621  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2622  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2623  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2624  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2625  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2626  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2627  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2628  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2629  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2630  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2631  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2632  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2633  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2634  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2635  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2636  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2637  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2638  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2639  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2640  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2641  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2642  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2643  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2644  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2645  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2646  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2647  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2648  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2649  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2650  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2651  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2652  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2653  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2654  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2655  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2656  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2657  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2658  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2659  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2660  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2661  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2662  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2663  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2664  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2665  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2666  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2667  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2668  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2669  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2670  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2671  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2672  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2673  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2674  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2675  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2676  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2677  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2678  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2679  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2680  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2681  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2682  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2683  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2684  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2685  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2686  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2687  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2688  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2689  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2690  Analysis_kri0020b   2025-04-01 AA-AA-000-0000
#> 2691  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2692  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2693  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2694  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2695  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2696  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2697  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2698  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2699  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2700  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2701  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2702  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2703  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2704  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2705  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2706  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2707  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2708  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2709  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2710  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2711  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2712  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2713  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2714  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2715  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2716  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2717  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2718  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2719  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2720  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2721  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2722  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2723  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2724  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2725  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2726  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2727  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2728  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2729  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2730  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2731  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2732  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2733  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2734  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2735  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2736  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2737  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2738  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2739  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2740  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2741  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2742  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2743  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2744  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2745  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2746  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2747  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2748  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2749  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2750  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2751  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2752  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2753  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2754  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2755  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2756  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2757  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2758  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2759  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2760  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2761  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2762  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2763  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2764  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2765  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2766  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2767  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2768  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2769  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2770  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2771  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2772  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2773  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2774  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2775  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2776  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2777  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2778  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2779  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2780  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2781  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2782  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2783  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2784  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2785  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2786  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2787  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2788  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2789  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2790  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2791  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2792  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2793  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2794  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2795  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2796  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2797  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2798  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2799  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2800  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2801  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2802  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2803  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2804  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2805  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2806  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2807  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2808  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2809  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2810  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2811  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2812  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2813  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2814  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2815  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2816  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2817  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2818  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2819  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2820  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2821  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2822  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2823  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2824  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2825  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2826  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2827  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2828  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2829  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2830  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2831  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2832  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2833  Analysis_kri0020c   2025-04-01 AA-AA-000-0000
#> 2834  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2835  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2836  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2837  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2838  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2839  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2840  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2841  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2842  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2843  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2844  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2845  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2846  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2847  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2848  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2849  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2850  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2851  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2852  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2853  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2854  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2855  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2856  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2857  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2858  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2859  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2860  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2861  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2862  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2863  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2864  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2865  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2866  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2867  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2868  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2869  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2870  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2871  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2872  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2873  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2874  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2875  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2876  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2877  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2878  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2879  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2880  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2881  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2882  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2883  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2884  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2885  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2886  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2887  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2888  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2889  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2890  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2891  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2892  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2893  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2894  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2895  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2896  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2897  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2898  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2899  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2900  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2901  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2902  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2903  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2904  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2905  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2906  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2907  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2908  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2909  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2910  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2911  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2912  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2913  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2914  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2915  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2916  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2917  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2918  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2919  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2920  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2921  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2922  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2923  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2924  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2925  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2926  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2927  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2928  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2929  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2930  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2931  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2932  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2933  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2934  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2935  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2936  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2937  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2938  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2939  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2940  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2941  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2942  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2943  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2944  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2945  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2946  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2947  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2948  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2949  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2950  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2951  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2952  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2953  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2954  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2955  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2956  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2957  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2958  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2959  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2960  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2961  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2962  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2963  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2964  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2965  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2966  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2967  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2968  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2969  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2970  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2971  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2972  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2973  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2974  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2975  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2976  Analysis_kri0020d   2025-04-01 AA-AA-000-0000
#> 2977  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 2978  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 2979  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 2980  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 2981  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 2982  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 2983  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 2984  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 2985  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 2986  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 2987  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 2988  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 2989  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 2990  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 2991  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 2992  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 2993  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 2994  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 2995  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 2996  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 2997  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 2998  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 2999  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3000  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3001  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3002  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3003  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3004  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3005  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3006  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3007  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3008  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3009  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3010  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3011  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3012  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3013  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3014  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3015  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3016  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3017  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3018  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3019  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3020  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3021  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3022  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3023  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3024  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3025  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3026  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3027  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3028  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3029  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3030  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3031  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3032  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3033  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3034  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3035  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3036  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3037  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3038  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3039  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3040  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3041  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3042  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3043  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3044  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3045  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3046  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3047  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3048  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3049  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3050  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3051  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3052  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3053  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3054  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3055  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3056  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3057  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3058  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3059  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3060  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3061  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3062  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3063  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3064  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3065  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3066  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3067  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3068  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3069  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3070  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3071  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3072  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3073  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3074  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3075  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3076  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3077  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3078  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3079  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3080  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3081  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3082  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3083  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3084  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3085  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3086  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3087  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3088  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3089  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3090  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3091  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3092  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3093  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3094  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3095  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3096  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3097  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3098  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3099  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3100  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3101  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3102  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3103  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3104  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3105  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3106  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3107  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3108  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3109  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3110  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3111  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3112  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3113  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3114  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3115  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3116  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3117  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3118  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3119  Analysis_kri0020e   2025-04-01 AA-AA-000-0000
#> 3120  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3121  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3122  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3123  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3124  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3125  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3126  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3127  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3128  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3129  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3130  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3131  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3132  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3133  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3134  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3135  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3136  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3137  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3138  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3139  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3140  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3141  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3142  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3143  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3144  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3145  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3146  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3147  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3148  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3149  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3150  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3151  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3152  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3153  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3154  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3155  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3156  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3157  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3158  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3159  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3160  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3161  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3162  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3163  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3164  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3165  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3166  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3167  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3168  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3169  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3170  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3171  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3172  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3173  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3174  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3175  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3176  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3177  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3178  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3179  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3180  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3181  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3182  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3183  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3184  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3185  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3186  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3187  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3188  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3189  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3190  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3191  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3192  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3193  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3194  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3195  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3196  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3197  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3198  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3199  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3200  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3201  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3202  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3203  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3204  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3205  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3206  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3207  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3208  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3209  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3210  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3211  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3212  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3213  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3214  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3215  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3216  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3217  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3218  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3219  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3220  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3221  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3222  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3223  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3224  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3225  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3226  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3227  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3228  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3229  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3230  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3231  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3232  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3233  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3234  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3235  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3236  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3237  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3238  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3239  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3240  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3241  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3242  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3243  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3244  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3245  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3246  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3247  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3248  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3249  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3250  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3251  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3252  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3253  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3254  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3255  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3256  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3257  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3258  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3259  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3260  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3261  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3262  Analysis_kri0020f   2025-04-01 AA-AA-000-0000
#> 3263   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3264   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3265   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3266   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3267   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3268   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3269   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3270   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3271   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3272   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3273   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3274   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3275   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3276   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3277   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3278   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3279   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3280   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3281   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3282   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3283   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3284   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3285   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3286   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3287   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3288   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3289   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3290   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3291   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3292   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3293   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3294   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3295   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3296   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3297   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3298   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3299   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3300   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3301   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3302   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3303   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3304   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3305   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3306   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3307   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3308   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3309   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3310   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3311   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3312   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3313   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3314   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3315   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3316   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3317   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3318   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3319   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3320   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3321   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3322   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3323   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3324   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3325   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3326   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3327   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3328   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3329   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3330   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3331   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3332   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3333   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3334   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3335   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3336   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3337   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3338   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3339   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3340   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3341   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3342   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3343   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3344   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3345   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3346   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3347   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3348   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3349   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3350   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3351   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3352   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3353   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3354   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3355   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3356   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3357   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3358   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3359   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3360   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3361   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3362   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3363   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3364   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3365   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3366   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3367   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3368   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3369   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3370   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3371   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3372   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3373   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3374   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3375   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3376   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3377   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3378   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3379   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3380   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3381   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3382   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3383   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3384   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3385   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3386   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3387   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3388   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3389   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3390   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3391   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3392   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3393   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3394   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3395   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3396   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3397   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3398   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3399   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3400   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3401   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3402   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3403   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3404   Analysis_srs0001   2025-04-01 AA-AA-000-0000
#> 3405   Analysis_srs0001   2025-04-01 AA-AA-000-0000
```

When results from earlier snapshots are available,
[`CalculateChange()`](https://gilead-public.github.io/gsm.reporting/dev/reference/CalculateChange.md)
adds the previous value, change, and percent change for `Numerator`,
`Denominator`, `Metric`, `Score`, and `Flag`. It returns rows for all
snapshots, so
[`FilterByLatestSnapshotDate()`](https://gilead-public.github.io/gsm.reporting/dev/reference/FilterByLatestSnapshotDate.md)
keeps only the current one.

``` r

dfHistorical <- gsm.core::reportingResults |>
  filter(SnapshotDate < max(SnapshotDate))

dfResultsChanges <- CalculateChange(
  dfResults = dfResults,
  dfResultsLongitudinal = dfHistorical
) |>
  FilterByLatestSnapshotDate()

dfResultsChanges |>
  select(GroupID, MetricID, Score, Score_Previous, Flag, Flag_Previous, Flag_Change)
#> # A tibble: 3,405 × 7
#>    GroupID MetricID         Score Score_Previous  Flag Flag_Previous Flag_Change
#>    <chr>   <chr>            <dbl>          <dbl> <dbl>         <dbl>       <dbl>
#>  1 0X100   Analysis_kri00… -0.189             NA     0            NA          NA
#>  2 0X100   Analysis_kri00… -0.712             NA     0            NA          NA
#>  3 0X100   Analysis_kri00… -0.115             NA     0            NA          NA
#>  4 0X100   Analysis_kri00…  0.339             NA     0            NA          NA
#>  5 0X100   Analysis_kri00… NA                 NA    NA            NA          NA
#>  6 0X100   Analysis_kri00… NA                 NA    NA            NA          NA
#>  7 0X100   Analysis_kri00… NA                 NA    NA            NA          NA
#>  8 0X100   Analysis_kri00… NA                 NA    NA            NA          NA
#>  9 0X100   Analysis_kri00…  0                 NA     0            NA          NA
#> 10 0X100   Analysis_kri00… -0.568             NA     0            NA          NA
#> # ℹ 3,395 more rows
```

### Bounds

[`MakeBounds()`](https://gilead-public.github.io/gsm.reporting/dev/reference/MakeBounds.md)
predicts, for each metric, the metric values at which flags change
across the range of denominators. Charts use these to draw threshold
lines. Metrics whose model has no predicted bounds, such as identity
metrics, contribute no rows. A missing or invalid `Threshold` triggers a
parsing warning; normal-approximation bounds use default thresholds
rather than being skipped.

``` r

dfBounds <- MakeBounds(dfResults = dfResults, dfMetrics = dfMetrics)
#> Warning: Warning: Failed to parse strThreshold ('NA') to a numeric
#> vector.
dfBounds
#> # A tibble: 11,434 × 8
#>    Threshold Denominator LogDenominator Numerator   Metric MetricID      StudyID
#>        <dbl>       <dbl>          <dbl>     <dbl>    <dbl> <chr>         <chr>  
#>  1        -2        94.4           4.55    0.0783 0.000830 Analysis_kri… AA-AA-…
#>  2        -2        97.5           4.58    0.212  0.00218  Analysis_kri… AA-AA-…
#>  3        -2       101.            4.61    0.349  0.00347  Analysis_kri… AA-AA-…
#>  4        -2       104.            4.64    0.487  0.00469  Analysis_kri… AA-AA-…
#>  5        -2       107.            4.67    0.627  0.00587  Analysis_kri… AA-AA-…
#>  6        -2       110.            4.70    0.768  0.00699  Analysis_kri… AA-AA-…
#>  7        -2       113.            4.73    0.912  0.00807  Analysis_kri… AA-AA-…
#>  8        -2       116.            4.76    1.06   0.00910  Analysis_kri… AA-AA-…
#>  9        -2       119.            4.78    1.20   0.0101   Analysis_kri… AA-AA-…
#> 10        -2       122.            4.81    1.35   0.0110   Analysis_kri… AA-AA-…
#> # ℹ 11,424 more rows
#> # ℹ 1 more variable: SnapshotDate <date>
```

### Distributions

A metric can break its numerator and denominator down by category, such
as adverse events by seriousness or participants by IP status. To do so,
its workflow adds an `Analysis_Distributions` step using
[`gsm.core::Input_Rate_Dist()`](https://gilead-public.github.io/gsm.core/reference/Input_Rate_Dist.html)
and includes `Analysis_Distributions` in its output:

``` yaml
- output: Analysis_Distributions
  name: gsm.core::Input_Rate_Dist
  params:
    dfSubjects: Mapped_SUBJ
    dfNumerator: Mapped_AE
    dfDenominator: Mapped_SUBJ
    strSubjectCol: subjid
    strGroupCol: invid
    strGroupLevel: GroupLevel
    strNumeratorMethod: Count
    strDenominatorMethod: Count
    strNumeratorCatCols: aeser
    strDenominatorCatCols: drv_ip_nonstarter_status
```

`Reporting_Distributions` stacks these with
[`BindResults()`](https://gilead-public.github.io/gsm.reporting/dev/reference/BindResults.md),
as for `Reporting_Results`. Each row is one category of one variable for
one group, with the columns `GroupID`, `GroupLevel`, `Source`
(`Numerator` or `Denominator`), `Variable`, `Category`, `Count`,
`Participants`, `Total`, and `Percent`, plus `MetricID`, `SnapshotDate`,
and `StudyID`.

Metrics without `Analysis_Distributions` are skipped. None of the sample
metrics here define distributions, so the result is an empty data frame:

``` r

dfDistributions <- BindResults(
  lAnalysis = lAnalyzed,
  strName = "Analysis_Distributions",
  dSnapshotDate = max(dfLatest$SnapshotDate),
  strStudyID = unique(dfLatest$StudyID)
)
dfDistributions
#> # A tibble: 0 × 3
#> # ℹ 3 variables: MetricID <chr>, SnapshotDate <date>, StudyID <chr>
```

## Running the reporting workflows

The same steps run automatically through the YAML workflows in
`inst/workflow/3_reporting`. Supply `Reporting_Results_Longitudinal` to
include changes from earlier snapshots; without it,
[`CalculateChange()`](https://gilead-public.github.io/gsm.reporting/dev/reference/CalculateChange.md)
logs a message and returns the standard columns, with previous-snapshot
and change values set to `NA`.

``` r

reporting_wf <- workr::MakeWorkflowList(
  strPath = "workflow/3_reporting",
  strPackage = "gsm.reporting"
)
reporting <- workr::RunWorkflows(
  reporting_wf,
  lData = c(
    mapped,
    list(
      lAnalyzed = lAnalyzed,
      lWorkflows = lWorkflows,
      Reporting_Results_Longitudinal = dfHistorical,
      dSnapshotDate = max(dfLatest$SnapshotDate)
    )
  )
)
#> Warning: Warning: Failed to parse strThreshold ('NA') to a numeric
#> vector.
```

``` r

purrr::map(reporting, dim)
#> $Reporting_Distributions
#> [1] 0 3
#> 
#> $Reporting_Groups
#> [1] 1665    4
#> 
#> $Reporting_Metrics
#> [1] 24 27
#> 
#> $Reporting_Results
#> [1] 3405   26
#> 
#> $Reporting_Bounds
#> [1] 11434     8
```

The output is the input for downstream reporting, such as the KRI charts
and reports in [gsm.kri](https://github.com/Gilead-Public/gsm.kri).

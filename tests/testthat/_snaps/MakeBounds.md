# MakeBounds makes dfBounds (#41, #42)

    Code
      MakeBounds(dfResults = dplyr::filter(gsm.core::reportingResults, SnapshotDate ==
        "2025-04-01"), dfMetrics = gsm.core::reportingMetrics)
    Message
      Creating stacked dfBounds data for strMetrics
      Parsed -2,-1,2,3 to numeric vector: -2, -1, 2, 3
      nStep was not provided. Setting default step to 3.116.
      Parsed -2,-1,2,3 to numeric vector: -2, -1, 2, 3
      nStep was not provided. Setting default step to 3.116.
      Parsed -3,-2,2,3 to numeric vector: -3, -2, 2, 3
      nStep was not provided. Setting default step to 3.116.
      Parsed -3,-2,2,3 to numeric vector: -3, -2, 2, 3
      nStep was not provided. Setting default step to 3.116.
      Parsed 2,3 to numeric vector: 2, 3
      nStep was not provided. Setting default step to 18.768.
      Parsed 2,3 to numeric vector: 2, 3
      nStep was not provided. Setting default step to 0.06.
      Parsed 2,3 to numeric vector: 2, 3
      nStep was not provided. Setting default step to 0.06.
      Parsed 2,3 to numeric vector: 2, 3
      nStep was not provided. Setting default step to 0.052.
      Parsed 2,3 to numeric vector: 2, 3
      nStep was not provided. Setting default step to 33.792.
      Parsed 2,3 to numeric vector: 2, 3
      nStep was not provided. Setting default step to 2.112.
      Parsed 2,3 to numeric vector: 2, 3
      nStep was not provided. Setting default step to 8.448.
      Parsed 2,3 to numeric vector: 2, 3
      nStep was not provided. Setting default step to 33.792.
      Parsed -3,-2,2,3 to numeric vector: -3, -2, 2, 3
      nStep was not provided. Setting default step to 0.072.
      Parsed 0.9,0.85 to numeric vector: 0.9, 0.85
      Parsed 1.5,2.5 to numeric vector: 1.5, 2.5
      Parsed 1,2 to numeric vector: 1, 2
      Parsed 1,2 to numeric vector: 1, 2
      Parsed 0.2,0.3 to numeric vector: 0.2, 0.3
      Parsed 0.2,0.3 to numeric vector: 0.2, 0.3
      Parsed 0.2,0.3 to numeric vector: 0.2, 0.3
      Parsed 0.2,0.3 to numeric vector: 0.2, 0.3
      Parsed 0.2,0.3 to numeric vector: 0.2, 0.3
      Parsed 0.2,0.3 to numeric vector: 0.2, 0.3
    Condition
      Warning:
      Warning: Failed to parse strThreshold ('NA') to a numeric vector.
    Output
      # A tibble: 11,434 x 8
         Threshold Denominator LogDenominator Numerator   Metric MetricID      StudyID
             <dbl>       <dbl>          <dbl>     <dbl>    <dbl> <chr>         <chr>  
       1        -2        94.4           4.55    0.0783 0.000830 Analysis_kri~ AA-AA-~
       2        -2        97.5           4.58    0.212  0.00218  Analysis_kri~ AA-AA-~
       3        -2       101.            4.61    0.349  0.00347  Analysis_kri~ AA-AA-~
       4        -2       104.            4.64    0.487  0.00469  Analysis_kri~ AA-AA-~
       5        -2       107.            4.67    0.627  0.00587  Analysis_kri~ AA-AA-~
       6        -2       110.            4.70    0.768  0.00699  Analysis_kri~ AA-AA-~
       7        -2       113.            4.73    0.912  0.00807  Analysis_kri~ AA-AA-~
       8        -2       116.            4.76    1.06   0.00910  Analysis_kri~ AA-AA-~
       9        -2       119.            4.78    1.20   0.0101   Analysis_kri~ AA-AA-~
      10        -2       122.            4.81    1.35   0.0110   Analysis_kri~ AA-AA-~
      # i 11,424 more rows
      # i 1 more variable: SnapshotDate <date>

# MakeBounds uses user-supplied strMetrics (#41)

    Code
      MakeBounds(dfResults = dplyr::filter(gsm.core::reportingResults, SnapshotDate ==
        "2025-04-01"), dfMetrics = gsm.core::reportingMetrics, strMetrics = "Analysis_kri0001")
    Message
      Creating stacked dfBounds data for strMetrics
      Parsed -2,-1,2,3 to numeric vector: -2, -1, 2, 3
      nStep was not provided. Setting default step to 3.116.
    Output
      # A tibble: 1,227 x 8
         Threshold Denominator LogDenominator Numerator   Metric MetricID      StudyID
             <dbl>       <dbl>          <dbl>     <dbl>    <dbl> <chr>         <chr>  
       1        -2        94.4           4.55    0.0783 0.000830 Analysis_kri~ AA-AA-~
       2        -2        97.5           4.58    0.212  0.00218  Analysis_kri~ AA-AA-~
       3        -2       101.            4.61    0.349  0.00347  Analysis_kri~ AA-AA-~
       4        -2       104.            4.64    0.487  0.00469  Analysis_kri~ AA-AA-~
       5        -2       107.            4.67    0.627  0.00587  Analysis_kri~ AA-AA-~
       6        -2       110.            4.70    0.768  0.00699  Analysis_kri~ AA-AA-~
       7        -2       113.            4.73    0.912  0.00807  Analysis_kri~ AA-AA-~
       8        -2       116.            4.76    1.06   0.00910  Analysis_kri~ AA-AA-~
       9        -2       119.            4.78    1.20   0.0101   Analysis_kri~ AA-AA-~
      10        -2       122.            4.81    1.35   0.0110   Analysis_kri~ AA-AA-~
      # i 1,217 more rows
      # i 1 more variable: SnapshotDate <date>

# MakeBounds makes poisson dfBounds (#41)

    Code
      MakeBounds(dfResults = dplyr::filter(gsm.core::reportingResults, SnapshotDate ==
        "2025-04-01"), dfMetrics = reportingMetrics)
    Message
      Creating stacked dfBounds data for strMetrics
      Parsed -2,-1,2,3 to numeric vector: -2, -1, 2, 3
      nStep was not provided. Setting default step to 3.116.
      Parsed -2,-1,2,3 to numeric vector: -2, -1, 2, 3
      nStep was not provided. Setting default step to 3.116.
      Parsed -3,-2,2,3 to numeric vector: -3, -2, 2, 3
      nStep was not provided. Setting default step to 3.116.
      Parsed -3,-2,2,3 to numeric vector: -3, -2, 2, 3
      nStep was not provided. Setting default step to 3.116.
      Parsed 2,3 to numeric vector: 2, 3
      nStep was not provided. Setting default step to 18.768.
      Parsed 2,3 to numeric vector: 2, 3
      nStep was not provided. Setting default step to 0.06.
      Parsed 2,3 to numeric vector: 2, 3
      nStep was not provided. Setting default step to 0.06.
      Parsed 2,3 to numeric vector: 2, 3
      nStep was not provided. Setting default step to 0.052.
      Parsed 2,3 to numeric vector: 2, 3
      nStep was not provided. Setting default step to 33.792.
      Parsed 2,3 to numeric vector: 2, 3
      nStep was not provided. Setting default step to 2.112.
      Parsed 2,3 to numeric vector: 2, 3
      nStep was not provided. Setting default step to 8.448.
      Parsed 2,3 to numeric vector: 2, 3
      nStep was not provided. Setting default step to 33.792.
      Parsed -3,-2,2,3 to numeric vector: -3, -2, 2, 3
      nStep was not provided. Setting default step to 0.072.
      Parsed 0.9,0.85 to numeric vector: 0.9, 0.85
      Parsed 1.5,2.5 to numeric vector: 1.5, 2.5
      Parsed 1,2 to numeric vector: 1, 2
      Parsed 1,2 to numeric vector: 1, 2
      Parsed 0.2,0.3 to numeric vector: 0.2, 0.3
      Parsed 0.2,0.3 to numeric vector: 0.2, 0.3
      Parsed 0.2,0.3 to numeric vector: 0.2, 0.3
      Parsed 0.2,0.3 to numeric vector: 0.2, 0.3
      Parsed 0.2,0.3 to numeric vector: 0.2, 0.3
      Parsed 0.2,0.3 to numeric vector: 0.2, 0.3
    Condition
      Warning:
      Warning: Failed to parse strThreshold ('NA') to a numeric vector.
    Output
      # A tibble: 11,434 x 8
         Threshold Denominator LogDenominator Numerator   Metric MetricID      StudyID
             <dbl>       <dbl>          <dbl>     <dbl>    <dbl> <chr>         <chr>  
       1        -2        94.4           4.55    0.0783 0.000830 Analysis_kri~ AA-AA-~
       2        -2        97.5           4.58    0.212  0.00218  Analysis_kri~ AA-AA-~
       3        -2       101.            4.61    0.349  0.00347  Analysis_kri~ AA-AA-~
       4        -2       104.            4.64    0.487  0.00469  Analysis_kri~ AA-AA-~
       5        -2       107.            4.67    0.627  0.00587  Analysis_kri~ AA-AA-~
       6        -2       110.            4.70    0.768  0.00699  Analysis_kri~ AA-AA-~
       7        -2       113.            4.73    0.912  0.00807  Analysis_kri~ AA-AA-~
       8        -2       116.            4.76    1.06   0.00910  Analysis_kri~ AA-AA-~
       9        -2       119.            4.78    1.20   0.0101   Analysis_kri~ AA-AA-~
      10        -2       122.            4.81    1.35   0.0110   Analysis_kri~ AA-AA-~
      # i 11,424 more rows
      # i 1 more variable: SnapshotDate <date>


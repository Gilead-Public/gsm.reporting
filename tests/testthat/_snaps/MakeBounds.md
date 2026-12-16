# MakeBounds makes dfBounds (#41, #42)

    Code
      MakeBounds(dfResults = dplyr::filter(gsm.core::reportingResults, SnapshotDate ==
        "2025-04-01"), dfMetrics = gsm.core::reportingMetrics)
    Message
      Creating stacked dfBounds data for strMetrics
      Parsed -2,-1,2,3 to numeric vector: -2, -1, 2, 3
      nStep was not provided. Setting default step to 3.04.
      Parsed -2,-1,2,3 to numeric vector: -2, -1, 2, 3
      nStep was not provided. Setting default step to 3.04.
      Parsed -3,-2,2,3 to numeric vector: -3, -2, 2, 3
      nStep was not provided. Setting default step to 3.04.
      Parsed -3,-2,2,3 to numeric vector: -3, -2, 2, 3
      nStep was not provided. Setting default step to 3.04.
      Parsed 2,3 to numeric vector: 2, 3
      nStep was not provided. Setting default step to 17.592.
      Parsed 2,3 to numeric vector: 2, 3
      nStep was not provided. Setting default step to 0.064.
      Parsed 2,3 to numeric vector: 2, 3
      nStep was not provided. Setting default step to 0.064.
      Parsed 2,3 to numeric vector: 2, 3
      nStep was not provided. Setting default step to 0.06.
      Parsed 2,3 to numeric vector: 2, 3
      nStep was not provided. Setting default step to 32.768.
      Parsed 2,3 to numeric vector: 2, 3
      nStep was not provided. Setting default step to 2.048.
      Parsed 2,3 to numeric vector: 2, 3
      nStep was not provided. Setting default step to 8.192.
      Parsed 2,3 to numeric vector: 2, 3
      nStep was not provided. Setting default step to 32.768.
      Parsed -3,-2,2,3 to numeric vector: -3, -2, 2, 3
      nStep was not provided. Setting default step to 0.088.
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
      Parsed 80,90 to numeric vector: 80, 90
      Parsed 5,10 to numeric vector: 5, 10
      Parsed 16,21 to numeric vector: 16, 21
    Condition
      Warning:
      Warning: Failed to parse strThreshold ('NA') to a numeric vector.
    Output
      # A tibble: 11,362 x 8
         Threshold Denominator LogDenominator Numerator   Metric MetricID      StudyID
             <dbl>       <dbl>          <dbl>     <dbl>    <dbl> <chr>         <chr>  
       1        -2        129.           4.86     0.123 0.000959 Analysis_kri~ AA-AA-~
       2        -2        132.           4.88     0.251 0.00190  Analysis_kri~ AA-AA-~
       3        -2        135.           4.90     0.380 0.00282  Analysis_kri~ AA-AA-~
       4        -2        138.           4.93     0.510 0.00370  Analysis_kri~ AA-AA-~
       5        -2        141.           4.95     0.641 0.00455  Analysis_kri~ AA-AA-~
       6        -2        144.           4.97     0.774 0.00538  Analysis_kri~ AA-AA-~
       7        -2        147.           4.99     0.908 0.00618  Analysis_kri~ AA-AA-~
       8        -2        150.           5.01     1.04  0.00696  Analysis_kri~ AA-AA-~
       9        -2        153            5.03     1.18  0.00771  Analysis_kri~ AA-AA-~
      10        -2        156.           5.05     1.32  0.00844  Analysis_kri~ AA-AA-~
      # i 11,352 more rows
      # i 1 more variable: SnapshotDate <date>

# MakeBounds uses user-supplied strMetrics (#41)

    Code
      MakeBounds(dfResults = dplyr::filter(gsm.core::reportingResults, SnapshotDate ==
        "2025-04-01"), dfMetrics = gsm.core::reportingMetrics, strMetrics = "Analysis_kri0001")
    Message
      Creating stacked dfBounds data for strMetrics
      Parsed -2,-1,2,3 to numeric vector: -2, -1, 2, 3
      nStep was not provided. Setting default step to 3.04.
    Output
      # A tibble: 1,207 x 8
         Threshold Denominator LogDenominator Numerator   Metric MetricID      StudyID
             <dbl>       <dbl>          <dbl>     <dbl>    <dbl> <chr>         <chr>  
       1        -2        129.           4.86     0.123 0.000959 Analysis_kri~ AA-AA-~
       2        -2        132.           4.88     0.251 0.00190  Analysis_kri~ AA-AA-~
       3        -2        135.           4.90     0.380 0.00282  Analysis_kri~ AA-AA-~
       4        -2        138.           4.93     0.510 0.00370  Analysis_kri~ AA-AA-~
       5        -2        141.           4.95     0.641 0.00455  Analysis_kri~ AA-AA-~
       6        -2        144.           4.97     0.774 0.00538  Analysis_kri~ AA-AA-~
       7        -2        147.           4.99     0.908 0.00618  Analysis_kri~ AA-AA-~
       8        -2        150.           5.01     1.04  0.00696  Analysis_kri~ AA-AA-~
       9        -2        153            5.03     1.18  0.00771  Analysis_kri~ AA-AA-~
      10        -2        156.           5.05     1.32  0.00844  Analysis_kri~ AA-AA-~
      # i 1,197 more rows
      # i 1 more variable: SnapshotDate <date>

# MakeBounds makes poisson dfBounds (#41)

    Code
      MakeBounds(dfResults = dplyr::filter(gsm.core::reportingResults, SnapshotDate ==
        "2025-04-01"), dfMetrics = reportingMetrics)
    Message
      Creating stacked dfBounds data for strMetrics
      Parsed -2,-1,2,3 to numeric vector: -2, -1, 2, 3
      nStep was not provided. Setting default step to 3.04.
      Parsed -2,-1,2,3 to numeric vector: -2, -1, 2, 3
      nStep was not provided. Setting default step to 3.04.
      Parsed -3,-2,2,3 to numeric vector: -3, -2, 2, 3
      nStep was not provided. Setting default step to 3.04.
      Parsed -3,-2,2,3 to numeric vector: -3, -2, 2, 3
      nStep was not provided. Setting default step to 3.04.
      Parsed 2,3 to numeric vector: 2, 3
      nStep was not provided. Setting default step to 17.592.
      Parsed 2,3 to numeric vector: 2, 3
      nStep was not provided. Setting default step to 0.064.
      Parsed 2,3 to numeric vector: 2, 3
      nStep was not provided. Setting default step to 0.064.
      Parsed 2,3 to numeric vector: 2, 3
      nStep was not provided. Setting default step to 0.06.
      Parsed 2,3 to numeric vector: 2, 3
      nStep was not provided. Setting default step to 32.768.
      Parsed 2,3 to numeric vector: 2, 3
      nStep was not provided. Setting default step to 2.048.
      Parsed 2,3 to numeric vector: 2, 3
      nStep was not provided. Setting default step to 8.192.
      Parsed 2,3 to numeric vector: 2, 3
      nStep was not provided. Setting default step to 32.768.
      Parsed -3,-2,2,3 to numeric vector: -3, -2, 2, 3
      nStep was not provided. Setting default step to 0.088.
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
      Parsed 80,90 to numeric vector: 80, 90
      Parsed 5,10 to numeric vector: 5, 10
      Parsed 16,21 to numeric vector: 16, 21
    Condition
      Warning:
      Warning: Failed to parse strThreshold ('NA') to a numeric vector.
    Output
      # A tibble: 11,362 x 8
         Threshold Denominator LogDenominator Numerator   Metric MetricID      StudyID
             <dbl>       <dbl>          <dbl>     <dbl>    <dbl> <chr>         <chr>  
       1        -2        129.           4.86     0.123 0.000959 Analysis_kri~ AA-AA-~
       2        -2        132.           4.88     0.251 0.00190  Analysis_kri~ AA-AA-~
       3        -2        135.           4.90     0.380 0.00282  Analysis_kri~ AA-AA-~
       4        -2        138.           4.93     0.510 0.00370  Analysis_kri~ AA-AA-~
       5        -2        141.           4.95     0.641 0.00455  Analysis_kri~ AA-AA-~
       6        -2        144.           4.97     0.774 0.00538  Analysis_kri~ AA-AA-~
       7        -2        147.           4.99     0.908 0.00618  Analysis_kri~ AA-AA-~
       8        -2        150.           5.01     1.04  0.00696  Analysis_kri~ AA-AA-~
       9        -2        153            5.03     1.18  0.00771  Analysis_kri~ AA-AA-~
      10        -2        156.           5.05     1.32  0.00844  Analysis_kri~ AA-AA-~
      # i 11,352 more rows
      # i 1 more variable: SnapshotDate <date>


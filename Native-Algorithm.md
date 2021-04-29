The sensor has no direct access to blood.  It has access to interstitial fluid.  The interstitial fluid glucose and blood glucose are corelated.  The sensor measures glucose in interstitial fluid.  From that, we can calculate the blood glucose.  A formula is used to do the calculation.  Creating, and maintaining, this formula is "calibration".  When we perform a blood glucose measurement, with our glucose meter, and enter the reading into the continuous glucose monitoring system (CGM), the CGM updates the formula using the current interstitial fluid glucose and the blood glucose reading we just entered.  

When we use the native algorithm, the transmitter does the calibration.  In non-native mode, xDrip does the calibration.  The following table provides a comparison.  

| Requirement / <br/> behavior | Native | Non-Native | Notes |
|  :--------------:            | :----: |   :----:   |-------|
|Activate                      |Enable  |Disable     |Settings -> G5/G6 Debug Settings
|    Backfill                  | Yes    |  No        |Last 3 hours
|Restart sensor                |Need to | No need    |The only way to avoid a restart, in native <br/> mode, is preemptive restart

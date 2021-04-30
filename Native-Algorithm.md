The sensor has no direct access to blood.  It has access to interstitial fluid.  The interstitial fluid glucose and blood glucose are corelated.  The sensor measures glucose in interstitial fluid.  From that, we can calculate the blood glucose.  A formula is used to do the calculation.  Creating, and maintaining, this formula is "calibration".  When we perform a blood glucose measurement, with our glucose meter, and enter the reading into the continuous glucose monitoring system (CGM), the CGM updates the formula using the current interstitial fluid glucose and the blood glucose reading we just entered.  

When we use the native algorithm, the transmitter does the calibration.  In non-native mode, xDrip does the calibration.  The following table provides a comparison.  

If the second character of a G6 transmitter serial number is not 0 or 1, it does not transmitter raw values.  Therefore, it cannot be used in non-native mode.  All G5 transmitters can be used in either native or non-native mode.  
A G6 can only be used in non-native mode (only 80XXXX or 81XXXX) in [engineering mode](https://github.com/Navid200/xDrip/wiki/Engineering-mode).   
<br/><br/>
 

| Behavior | Native | Non-Native | Notes |
|  :--------------:            | :----: |   :----:   |-------|
|Activate                      |Select  |Deselect     |Settings -> G5/G6 Debug Settings <br/> -> Native Algorithm
|    Backfill                  | Yes    |  No        |Last 3 hours
|Sensors keep going            |No      | Yes        |In native mode, only [preemptive restart](https://github.com/Navid200/xDrip/wiki/Preemptive-Restart) <br/> will keep the sensor going.
|G6 factory calibration        |Yes     |No          |
|Transmitter stops after <br/> 110 days (112 for G5) | Yes | No |Transmitter [hard reset](https://github.com/Navid200/xDrip/wiki/Hard-Reset-a-Dexcom-Transmitter) will reset the <br/> number of days to 0.

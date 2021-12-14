You should use an xDrip release not older than the current stable release.  You can see the update procedure [here](https://github.com/Navid200/xDrip/wiki/Updates).  

Your readings will start after the warm up and will be significantly higher than the correct values.    
   - If you make a calibration to correct the large error in one shot, you may get a confused calibration error, which stops readings and may never come back.  To avoid that, you should limit the correction to 20% of the reading, and delay the second calibration to 25 minutes after the first.  Two calibrations should bring the readings close enough.  If you insist to perform a third, delay it by 45 minutes from the second.     

   - Only calibrate when the trend is flat or close to flat.  

   - You will see logs containing "Received backfill packet out of sequence", which you can ignore.  

   - The following image shows how two consecutive calibrations were used to bring the readings close enough to the correct values after a restart.  
![](https://github.com/Navid200/xDrip/blob/master/Documentation/images/cal-rstrt.png)  

   - You should check your blood glucose occasionally and make calibrations if needed.    
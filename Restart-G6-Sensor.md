# Work in progress


**Please read the entire page before starting.  If you use the original code, your readings will be significantly high in error after warm-up possibly resulting is hypoglycemia in a closed-loop system.**    

You can use the original calibration code for restart or you can restart in no-code mode.  The pros and cons of each are summarized in the following table as well as the consequences for a closed-loop system.  

|   | No-Code Mode | Original Code |  
| - | ------------ | ------------- |  
| How | Enter 0000 as calibration code after start. | Enter original calibration code after start. |  
| Pro  | Readings will be correct after warm-up. | You will not need to calibrate once a day. |  
| Con  | You will have to calibrate once a day. | Readings will be considerably in error (high) after warm-up. |  
| Consequence | Can close loop right after 2-hour warm-up. | Need an extra hour after warm-up (calibrations) before closing loop. |  
<br/>  

1. Ensure xDrip [settings](https://github.com/Navid200/xDrip/wiki/G6-Recommended-Settings) are correct first.  
2. Tap on stop sensor (top left menu). Tap on "STOP SENSOR".  You should do this even if the sensor has already stopped if the "start sensor" option is not available. Wait 5 minutes.  
3. Remove the transmitter without causing damage to the sensor ([see how](https://github.com/Navid200/xDrip/wiki/Removing-G6-Transmitter-without-damaging-the-sensor)).  There is dielectric grease on the transmitter and sensor contacts. Don't wipe it off.  
4. Wait 10 minutes from when you removed the transmitter.
After you stopped sensor, there would be "stop sensor" in a queue item on the System status page. The queue would clear in about 10 to 15 minutes. Then, you would see Sensor: Stopped on the system status page. If you had a sensor start failed message, you may still see that message instead.
Only after the "stop sensor" note has cleared the queue should you proceed.  
5. Snap the transmitter back into the sensor.  
6. Start Sensor.  Enter 0000 calibration code for no-code mode.  Use the original code otherwise.  See table above for pros and cons.  
7. How to calibrate  

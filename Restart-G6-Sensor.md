**Please read the entire page before starting.  You should not restart if you are not aware of the risks and consequences.  If you use the original code, your readings will be significantly high in error after warm-up possibly leading to hypoglycemia.**    

If the first two characters of the transmitter serial number are 80, or if they are 81 and the firmware version is 1.6.5.25, you can use preemptive restart.  Then, you will not need to follow these instructions to restart.  Preemptive restart will automatically restart the sensor and you will not need to do anything.  

Ensure xDrip [settings](https://github.com/Navid200/xDrip/wiki/G6-Recommended-Settings) are correct first.   If your sensor has unexpectedly stopped, restarting will not resolve the underlying problem.  You should resolve any connectivity issues first.  If the value shown in front of "Last Connected", on the G5/G6 status page, goes over 5 minutes, or if there is no "Last Connected" shown, there is a connectivity issue.  You don't need to restart before the sensor stops on day 10.  

You can use the original calibration code for restart or you can restart in no-code mode.  The pros and cons of each are summarized in the following table as well as the consequence on a closed-loop system.  

|   | No-Code Mode | Original Code |  
| - | ------------ | ------------- |  
|Double Calibration *|Enable|Disable|
| How | Enter 0000 as calibration code after start. | Enter original calibration code after start. |  
| Pro  | Correct readings after warm-up | No need to calibrate once a day |  
| Con  | Calibrate once a day (more first 2 days) | Considerably incorrect (high) readings after warm-up&nbsp;** |  
| Close loop after warm-up | Right away | An extra hour for calibrations |  
<br/>  

 
1. Tap on stop sensor (top left menu). Tap on "STOP SENSOR".  You should do this even if the sensor has already stopped if the "start sensor" option is not available. Wait 5 minutes.  If day 10 has ended and the sensor has already stopped, and the "Start Sensor" option is already available under the top left menu, you can skip step 1.  
2. Remove the transmitter without causing damage to the sensor ([see how](https://github.com/Navid200/xDrip/wiki/Removing-G6-Transmitter-without-damaging-the-sensor)).  There is dielectric grease on the transmitter and sensor contacts. Don't wipe it off.  
3. Wait 15 minutes from when you removed the transmitter.
After you stopped sensor, there would be "stop sensor" in a queue item on the G5/G6 status page. The queue would clear in about 10 to 15 minutes. Then, you would see Sensor: Stopped on the G5/G6 status page. If you had a sensor start failed message, you may still see that message instead.
Only after the "stop sensor" note has cleared the queue should you proceed.  
4. Snap the transmitter back into the sensor.  
5. Start Sensor.  Enter 0000 code for no-code mode, or the original code otherwise.  See table above for pros and cons.    
6. After the 2-hour warm-up, you will need to calibrate.  In case of the original code option, you should calibrate in small steps to avoid a confused calibration error ([see how](https://github.com/Navid200/xDrip/wiki/Calibrate-G6-after-a-Sensor-Restart)).  

<br/>  

----

\* Settings -> Less common settings -> Advanced Calibration -> Double Calibrations  

----

\**  When we restart a G6 sensor, we fool the transmitter to think that we are starting a new sensor.  If we use the original calibration code, the transmitter thinks the sensor is on day 1 when in reality, the sensor is on day 11 if we restarted after 10 days.  The impact of the immune system on the sensor is different on day 1 versus day 11.  This discrepancy results in incorrectly high readings after warm-up.  

----

The manufacturer does not approve the restart of sensors.  

As a sensor ages, the accuracy diminishes. You should occasionally check your blood glucose, with your glucose meter, to verify accuracy, and calibrate to reduce error when needed.
Eventually, the noise level may increase as well. Noise is the rapid oscillatory fluctuation of readings that is not a real representation of your blood glucose.


### Transmitter Expiry
When you receive a new transmitter, pay attention to the dates printed on the box. The first date is the date of manufacture. The second date is either a Ship-By or a Use-By Date.  
![](https://github.com/Navid200/xDrip/blob/master/Documentation/images/tx_box_dates.png)

If the Ship-By or Use-By date is passed, you should not accept the transmitter. It would be like receiving a box of insulin with a passed expiry date.  
In addition, the warranty is valid only if you start using the transmitter less than 5 months from the date it was sent to you.

Don't start a transmitter unless you intend to use it. As soon as you start it, an internal counter starts counting the number of days. You cannot stop it. The last day you can start, or restart, a sensor in native mode is day 99 for a G6 and day 105 for a G5.  
<br/>
  
### Uninstall Dexcom app
You cannot have both xDrip and Dexcom app (or modified Dexcom app) receiving directly from the same transmitter at the same time. You can use one or the other.

If you want to use xDrip, you should ideally uninstall the Dexcom app first. If you need to use both, only one can be a collector and the other must be a follower.  
<br/>

### Phone Time Accuracy
Sync your phone clock to the network (Android Settings).  
![](https://github.com/Navid200/xDrip/blob/master/Documentation/images/phone_time.png)  
If you don't, the transmitter could malfunction and it will not be easy to figure out why.  
<br/>

### Battery Optimization
Disable battery optimization of xDrip in Android.  
Generally, this is at Android settings -> Apps -> xDrip+ -> Advanced -> Battery.  
![](https://github.com/Navid200/xDrip/blob/master/Documentation/images/dis-bat-opt.png)  

However, depending on device and Android version, you may need to look elsewhere or disable more than one item. It's best to search online for how to disable battery optimization on your device.  
<br/>

### Location and Bluetooth
In Android, you should have Location and Bluetooth active. If you put your phone in Airplane mode, you need to enable Bluetooth if you want xDrip to work.

For Android 11, you should enable background location access.  
Android Settings -> App Settings -> xDrip -> Location  
Choose "Allow all the time".  
![](https://github.com/Navid200/xDrip/blob/master/Documentation/images/location-android11.png)  
<br/>

### Don't initiate Android pair
Don't attempt to pair your transmitter from Android Bluetooth settings page. Allow xDrip to trigger an Android pair request. Give permission when requested.

Don't look under the list of paired devices expecting to see your transmitter. The transmitter only transmits a short burst once every 5 minutes. Most of the time, the transmitter is silent. Therefore, Android may show your transmitter as something that was, rather than is, paired.  
<br/>

### System Status
Access the System Status page from the top left menu. There, you can swipe left and right to access two different system status pages, when collecting from a Dexcom transmitter, with headings "Classic Status Page" and "G5/G6 Status".  

The Classic Status page shows the xDrip version including date.  
![](https://github.com/Navid200/xDrip/blob/master/Documentation/images/classic-status-pg.png)  

The G5/G6 Status Page contains important parameters including transmitter ID, time from last connection, firmware version, number of days on the transmitter, and transmitter battery voltages.  
![](https://github.com/Navid200/xDrip/blob/master/Documentation/images/system-status-pg.png)  
<br/>

### Connectivity
The value shown in front of "Last Connected" on the G5/G6 status page, under normal conditions, gradually rises but, rolls over back to 0 just before reaching 5 minutes. The only time it should increase beyond 5 minutes is if the phone is outside the range of the transmitter.

When there is a connectivity issue, this value will grow beyond 5 minutes, or there will be no "Last Connected:" shown, even when the transmitter and the phone are next to each other.

If there is no proper connectivity, you should not start a sensor. Neither should you attempt to perform a hard reset, calibrate, or stop sensor. You need to first solve the connectivity issue. Most likely, your xDrip settings are incorrect.  
<br/>

### Transmitter Battery
The battery voltage at which the transmitter fails varies considerably from transmitter to transmitter. For a G6, a Voltage B (system status page) of 270 should be fine.

But, it's a better idea to keep an eye on this voltage. You can record the value in a spreadsheet along with the date. Later, you can create a graph showing Voltage B versus date. The value decreases over time. But, as the battery approaches end of life, the rate at which the voltage drops increases, and you can clearly see it in the graph.  
<br/>

### G6 Transmitter end of life
You can see "Transmitter Days" on the G5/G6 system status page. When "Transmitter Days" is 99, it's your last chance to start (or restart) a sensor. Such a sensor will continue to work for 10 days. If the second character of your G6 serial number is a letter (or if it is 1 and the firmware version is 1.6.5.27) , you will not be able to hard reset the transmitter to reset the number of days to 0.

If "Transmitter Days" is 100 or greater, you will not be able to start or restart a sensor any longer in native mode.  
<br/>

### Native Mode
You will be using the native mode by enabling "Native Algorithm" on the Settings -> G5/G6 Debug Settings page. The transmitter converts raw values to blood glucose values and transmits those.  In native mode, xDrip shows the blood glucose values sent by the transmitter.

If you walk away from your phone for a short while, when you return, on the next read cycle, the missing readings will be backfilled (up to 3 hours).

The calibration graph is not relevant in native mode because it is the transmitter that does the calibration, not xDrip. You can calibrate. But, don't manipulate the calibration graph hoping for an impact.

The main advantage of G6 over G5, factory calibration, exists in native mode only.

Proper, and complete, operation in Native mode will cease at the end of day 99 (105 for G5) when the system status page shows 100 (106 for G5) transmitter days. Then, when the current sensor stops, to continue in Native mode, you will need to hard reset the transmitter.  

The sensor will stop on day 7 for G5 and day 10 for G6 unless you enable preemptive restart.  You can only use preemptive restart with G6 if the firmware version is 1.6.5.25 or prior.  
<br/>

### Non‐Native Mode
You will be using the non-native mode by disabling "Native Algorithm" on the Settings -> G5/G6 Debug Settings page. You have the option of disabling the Native Algorithm on G5. You can also do that with G6, in Engineering mode only, if the second character of the G6 serial number is 0 or 1.

In non-native mode, xDrip receives raw values from the transmitter and converts them to blood glucose values and shows those.

If there are missed readings, they will not be backfilled.

The G6 factory calibration is not present in non-native mode.

In non-native mode, the sensor will not stop until the user stops it.

The transmitter's full functionality will not end after 100 days (or 106 days with G5).  
<br/>

### Queue
There will be a queue entry shown on the G5/G6 status page after you issue a command.  
![](https://github.com/Navid200/xDrip/blob/master/Documentation/images/tx-queue.png)  
Typical commands are "Start Sensor", "Stop Sensor", or "Calibrate". Hard reset transmitter is also a command. Wait for the queue to clear before you issue another command. Commands are sent from your phone to the transmitter. The transmitter needs to acknowledge (resulting in no queue shown on system status page) before you can issue another command if you expect the second command to be executed as well.    

If you submit a command when there is no proper connectivity, you may end up with the command stuck in the queue.  After you establish connectivity, the command may be sent to the transmitter.  There is no problem with submitting "stop sensor" if there is no active session.      
If you need to clear the queue, tap on the syringe symbol on the main screen to open the treatment menu. Long press the microphone symbol at the bottom right corner. Enter "clear transmitter queue" without the quotes.  

A common mistake is to replace an old transmitter with a new one, stop sensor, change transmitter ID, and start sensor right away. This could result in the new transmitter never receiving the start command at the right time. The outcome is no readings after the 2-hour warm-up.  
<br/>

### Dexcom G6 Receiver
If you have a Dexcom G6 receiver and like to use it, you have to be careful. The intelligence is in the transmitter. If you have started a sensor from the receiver, you don't need to also start it from xDrip. If you have entered the calibration code when you started the sensor from the receiver, you don't need to enter it also from xDrip.  It's best to send commands to the transmitter only from xDrip or only from the receiver to avoid the possibility of sensing redundant or contradictory commands.  
<br/>

### Engineering Mode  
In engineering mode, you can access some capabilities that are not available otherwise.  But, such settings are not needed under normal circumstances.  Therefore, you should not enable engineering mode by default.  
To enable engineering mode, tap on the syringe symbol on the main screen.  Long press the microphone symbol at the bottom right corner of the form.  Enter "enable engineering mode", without the quotes.  
You can disable engineering mode on the page: Settings -> Less common settings -> Other misc options  

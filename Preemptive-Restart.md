When you use [native mode](https://github.com/Navid200/xDrip/wiki/Native-Algorithm), the sensor will stop after 10 days (7 days for G5).  To avoid that, you will need to use preemptive restart, which will automatically restart the sensor before it stops.  
All G5 transmitters can use preemptive restarts.
Only G6 transmitters whose firmware version is 1.6.5.25 can use preemptive restart.  That is all 80XXXX transmitters and some of 81XXXX transmitters.  

If you use a G6 that cannot use preemptive restart, and you don't disable preemptive restarts, your sensors will stop on day 9 instead of day 10.  In order to disable preemptive restarts, you need to tap on preemptive restarts on the G5/G6 Debug Settings page:  
Settings -> G5/G6 Debug Settings -> Preemptive restarts    
![](https://github.com/Navid200/xDrip/blob/master/Documentation/images/preemptive_restart_settings.png)
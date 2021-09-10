Don't randomly tweak the xDrip settings hoping to get it going.  

If you are using G5 or G6, please ensure your settings match the recommended [G5 settings](https://github.com/Navid200/xDrip/wiki/G5-Recommended-Settings) or [G6 settings](https://github.com/Navid200/xDrip/wiki/G6-Recommended-Settings) respectively.  

Then, have a look at the [general information](https://github.com/Navid200/xDrip/wiki/Basics) to familiarize yourself with the interface and requirements and limitations.  

If there is another mobile device set to collect from the same transmitter (not a follower, but a master), you need to disconnect that first.    

The G5/G6 status page gives you most of the information you need about how your system (xDrip, Dexcom transmitter and sensor) is doing.  
![](https://github.com/Navid200/xDrip/blob/master/Documentation/images/system-status-pg.png)  

Is there [proper connectivity](https://github.com/Navid200/xDrip/wiki/Proper-Connectivity)?  If not, you need to resolve that before anything else. 
 Don't waste your time starting the sensor.  If there is a command stuck in the queue, [clear](https://github.com/Navid200/xDrip/wiki/Clear-Queue) the queue.  

If there is no proper connectivity, if you don't see "scanning" on the G5/G6 status page, you should tap on "Restart Collector" on the classic status page.  You may need to approve a pair request, which may come up any time up to 5 minutes after tapping on restart collector.  
If there is still no proper connectivity, change the last character of the transmitter ID and apply.  Then, change it back.  Now, the system status page should show hunting transmitter.  It should connect.  

**Asking for Help**  
If you are still having trouble, you can [ask for help](https://github.com/Navid200/xDrip/wiki/No-Readings).  

**Intermittent connectivity**  
If you follow all of the above and have readings, but, have intermittent connectivity, you need to ensure that you have no battery optimization settings enabled.  There is more than one setting, on some phones, that could affect this.  
The main battery optimization setting, for xDrip, is shown here (also explained in [Basics](https://github.com/Navid200/xDrip/wiki/Basics#battery-optimization)).  
![](https://github.com/Navid200/xDrip/blob/master/Documentation/images/dis-bat-opt.png)  
But, your phone may also have a setting to enable "Adaptive Battery" for example.  Unfortunately, you need to disable such settings.   

If after following the above directions, you still experience intermittent connectivity, go to the logs, enable all categories and search (magnifying glass symbol) for "marked as bonded but we are being asked" without the quotes.  Do you see any hits coinciding with when you had the intermittent connectivity?  If yes, disable Settings -> G5/G6 Debug Settings -> Allow OB1 unbonding.  
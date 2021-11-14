A better repository for your readings is [Nightscout](https://github.com/Navid200/xDrip/wiki/Nightscout).  Because it is independent of your phone, which you may replace or lose.  You can use Nightscout to access previous readings and perform statistical analyses and use them for creating reports.  
But, if you like to have your previous readings on your phone also, either from an older phone or from the same phone after an uninstall, this is about how you should do it.    

Be very careful. xDrip cannot _import_ a database.  It has a restore database function.  What it does is to replace the existing database with the one being restored.  
Effectively, xDrip deletes the entire existing database and then replaces it with the new database.  

The best course of action is to restore the database into the phone before setting it up as a collector.  Otherwise, if you start collection on the phone, restoring a database after will overwrite every collection.  The following list shows the recommended order.  

1. [Export](https://github.com/Navid200/xDrip/wiki/Backup-Database) the database from the old phone, or from your current phone before an uninstall.  
2. Install xDrip on the new phone, or on your current phone after an uninstall.  
3. Transfer the exported database to the new phone.  You can email it to yourself, or use a USB cable and a computer.  For install on the same phone, you don't need to move the file.   
4. Create an xdrip folder on the new phone, if it doesn't exist, and place the database file in it.    
5. Restore the database only if you have not already started collection, or if you are willing to lose the new readings.  
This will restore the readings history and your alerts.  
6. Set up the phone as your new collector.  You should disable collection on the old phone first.  
7. If you want to bring in more settings from the previous installation, you need to load the settings file.  
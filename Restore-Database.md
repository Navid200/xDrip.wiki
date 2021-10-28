A better repository for your readings is [Nightscout](https://github.com/Navid200/xDrip/wiki/Nightscout).  Because it is independent of your phone, which you may replace or lose.  You can use Nightscout to access previous readings and perform statistical analyses and use them for creating reports.  
But, if you like to have your previous readings on your new phone also, this is about how you should do it.    

Do you need to load an xDrip database?  Be very careful.
Currently, xDrip cannot _import_ a database.  It has a database import function (recently, renamed to restore).  But, what it really does is to replace the existing database with the one being imported.
The word _import_ may imply that the existing database will only be overwritten when there is data in the imported file, but, where there is no data in the imported file, the existing data will be maintained.  Unfortunately, that's not what xDrip does.
xDrip deletes the entire existing database and then imports the new database.  

Let's say you have bought a new phone.  The best course of action is to import the database into the new phone before setting it up as a collector.  Otherwise, if you start collection on the new phone, importing the database from the old phone after will overwrite every collection the new phone has made.  The following list shows the recommended order.  

1. Export the database from the old phone.  The exported database will be placed in a zip file in the xdrip folder on the old phone.  The settings are also saved when you export the database in your "Download" folder (xDrip-export folder).  
2. Install the same [version](https://github.com/Navid200/xDrip/wiki/xDrip-Version) of xDrip as you have on the old phone on the new phone for the transfer.  
3. Transfer the exported database and the settings folder to the new phone.  You can email them to yourself, or use a USB cable and a computer.   
4. Create an xdrip folder on the new phone, if it doesn't exist, and place the database file in it.  Place the saved settings folder in the Downloads folder on the new phone if you want to import all settings as well.  
5. Restore (import) the database on the new phone only if you have not already started collection on the new phone.  
6. Set up the new phone as your new collector.  You should disable collection on the old phone first.  
There are several options for following someone's readings.  
<br/>

#### 1. xDrip Sync Follower
This is easy to set up.  But, it relies on Google.  
On master, go to Settings -> xDrip+ Sync settings, and tap on "Be master for followers".  
Disable "Allow follower actions".  Otherwise, the follower will be able to stop the sensor on master.  
Ensure "Disable all sync features", at the bottom of the page, is disabled.  
Tap on Settings -> Show Settings QR codes.  
Tap on xDrip plus security key settings only.  

On the follower, tap on Settings -> Auto configure.  
Scan the QR code shown on the master screen.  This will change all the settings, on the follower, to follow the master.  
Ensure Settings -> xDrip+ Sync settings -> Disable all sync features is disabled.  

In some cases, the scan does not work.  You can manually set up the follower.  
Under Settings -> Hardware Data Source, select xDrip+ Sync Follower.  
Then, go to Settings -> xDrip+ Sync Settings and tap on "Handset Group Security Sync Key".  Make sure the key matches the key on the same page on the master.  

On both master and follower ensure that Settings -> xDrip+ Sync Settings -> Disable all sync features is disabled.
<br/>

#### 2. Nightscout Follower
This requires Nightscout to be [set up](https://github.com/Navid200/xDrip/wiki/Nightscout) for the master.  
After a Nightscout account has been created and set up, enter the required [settings](https://github.com/Navid200/xDrip/wiki/Nightscout-Settings) so that the master starts uploading to Nightscout.  

On the follower, tap on Settings -> Hardware Data Source -> Nightscout Follower.  
Tap on Settings -> Nightscout Follow URL, and enter https://userID.herokuapp.com, where userID is the master Nightscout user ID.  
<br/>

#### 3. Dex Share Follower
This is an option if the master must be a Dexcom app, for example, if the master is an iPhone.   

On the follower, tap on Settings -> Hardware Data Source -> Dex Share Follower.  
Tap on Settings -> Share Username, to enter username.  
Tap on Settings -> Share Password, to enter the Dex share password.  
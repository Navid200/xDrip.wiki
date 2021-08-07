See [Calibration](https://github.com/Navid200/xDrip/wiki/Calibration) for details about what calibration is and when and why you should calibrate.  

If you have a G6 whose serial number does not start with 80 or 81, and if your version of xDrip is older than August 4, 2021, when you look at the options under the top left menu, you will not find "Add Calibration".  The only calibration option you find there is "Initial Calibration".  And no matter how many times you use it, it will still show initial.  
You should disable double calibration in order to use "Initial Calibration" for entering a regular calibration.  
To do that, disable the following.  
Settings -> Less common settings -> Advanced Calibration -> Double Calibrations  
If you don't, when you enter a calibration, it will be replicated.  

Now, you can use the "Initial Calibration" option for entering calibrations (a single value for every calibration).  
Every time you do that, you will see the following error message:  
Got invalid impossible slope calibration!  
You can ignore that error message.  
The calibration will go through and accepted by the transmitter.  

However, you should only calibrate when the trend is flat or at least, very close to flat.  

You should never enter a calibration that would attempt to perform a correction greater than 20% of the current reading.  For example, if the reading is 10.0, you can calibrate to 8.0 even if your blood glucose meter shows 7.0.  
To perform multiple consecutive calibrations to achieve the required, greater, correction, you need to space the consecutive calibrations by at least 25 minutes.  If you want to calibrate a third time, delay it even more (45 minutes).  
If you don't follow those recommendations, you may get a confused calibration error.  You will then have to wait hours and hope that the readings may come back.  The problem is that they may not.  So, the best course of action is to avoid causing that error.  

Ideally, you will not need to calibrate a G6.  If you are new to G6, you should give it (factory calibration) a chance.  
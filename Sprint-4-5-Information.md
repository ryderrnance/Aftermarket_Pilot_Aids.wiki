Sprint 4/5's goal was to get a printout of altitude and heading information from the purchases sensors. It was successful!
First the good- Below is an image of the successful test of the magnetometer 

![](https://github.com/ryderrnance/Aftermarket_Pilot_Aids/blob/main/Test_Alt.png)
The Pi grabs the data over I2C in the form of X,Y,Z measurements of the magnetic field in uT. I then have an algorithm that converts this into a human-readable form using trigonometry. There is still some weird data being fed from the sensor, so I have to look into that to try to determine where the odd data is coming from. I think it may be due to the precision of the sensor. If this is the case, I will likely have to add the GPS data back into the mix, or take a static heading while level on the ground and then use the gyro/magnetometer to correct the data enroute. I also have to investigate more closely how the magnetometer works, and whether it will be subject to the turning errors that normal compasses are stuck with. 

Next is an image of the altimeter reading. 
![](https://github.com/ryderrnance/Aftermarket_Pilot_Aids/blob/main/Test_Mag.png)
This script reads from the ever popular Bosch BMP280 Barometer chip. It ascertains the current pressure that is measured and then compares it to a preset variable that is the pressure at sea level. I will have to determine the best way to set this variable, as it must be done before every flight. My current thought is to use the accelerometer data, and when the accelerometer senses that the engine is running, it will output an auditory warning saying that the pressure needs to be set. Until that is completed it will play an occasional tone or chirp (similar to a smoke detector) to indicate to the pilot that the settings have not yet been updated. This could easily be entered into the system by taking the current local altimeter setting (a value the pilot should be aware of) and converting to hPa with : 
`hPa = Local_Altimeter/33.843`


I also ran into a strange issue within python when I was trying to read from the sensors at a rate faster than 1 Hz, which was showing up as a "nothing detected on the port error". After some digging and probing with a logic analyzer, I was able to determine that the issue is with a functionality of I2C called clock pulse stretching. This functionality allows the slave to pull the clock line in order to signal to the master that it is not ready for new commands, and is still processing something or buffering. However, the Raspberry Pi does not support this feature. It is a  limitation of the OS and hardware, as the Broadcom chip that runs the Pi fully supports the feature however the design engineers have chosen not to enable it. I dug through forums and a TI engineer who worked to develop the broadcom chip said that it simply could not be done, so I trust his judgement. 


Bugs to work out:
Changeover to SPI for all functions to get past I2C clock pulse stretching issue.  (This was successful) 
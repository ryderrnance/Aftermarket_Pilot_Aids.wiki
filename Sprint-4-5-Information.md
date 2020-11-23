Sprint 4/5's goal was to get a printout of altitude and heading information from the purchases sensors. It was successful!




I also ran into a strange issue within python when I was trying to read from the sensors at a rate faster than 1 Hz, which was showing up as a "nothing detected on the port error". After some digging and probing with a logic analyzer, I was able to determine that the issue is with a functionality of I2C called clock pulse stretching. This functionality allows the slave to pull the clock line in order to signal to the master that it is not ready for new commands, and is still processing something or buffering. However, the Raspberry Pi does not support this feature. It is a  limitation of the OS and hardware, as the Broadcom chip that runs the Pi fully supports the feature however the design engineers have chosen not to enable it. I dug through forums and a TI engineer who worked to develop the broadcom chip said that it simply could not be done, so I trust his judgement. 


Bugs to work out:
Changeover to SPI for all functions to get past I2C clock pulse stretching issue. 
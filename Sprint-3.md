* Get Working code to interface with sensors. This could be accomplished by reading the data directly over serial from the Stratux, or over Wi-Fi from another Raspberry Pi. If neither of those is feasible, we can implement our own sensor system on a Pi Zero. 


 Note for sprint 3: some code that I worked on is not in the GitHub because it was worked on locally on the Raspberry Pi. I have not yet found a good workflow for editing the files on a computer and transferring them to the Pi because the Pi is running Stratux which takes over the Wi-Fi functionality. With the new methodology of communicating however, it may be possible to push files to the Pi over a network. This is definitely something I should look into and ask for suggestions on from the class. 

Sprint 3 Activities:

First, we attempted to locate the space in the Stratux code where the information is dumped so that we could directly access it. This proved to be too difficult. Additionally, I looked at the CPU usage of the PI while it was operating with the Stratux code and noticed that it was particularly high ~ 65%. This suggests that we may have run into issues trying to run code on the same PI. 

As a second attempt, we are trying to read data from the Stratux using another Raspberry PI (or in this case a laptop running Python)
The methodology for this was simple. Initially I attempted to communicate using UDP and the GDL90 protocol that is specified by Stratux, and is standard in the industry. However, this proved to be inefficient and slow. I was never able to get this working properly. The second methodology was to use the built-in web server that is provided to client devices by the Stratux. I was made aware of this feature by a contributor to the Stratux Reddit page. The system utilizes a simple WS that takes GET commands and spits back a status method in JSON. 

The `getSituation.json` file contains all the necessary information for creating the alerts including altitude information from both the GPS and barometer. It also contains heading information from the two aforementioned sources as well. For ease of testing the code, I implemented the code on a PC and made a copy of the JSON file to work with locally. I have included a snippet of the response below:

`{"GPSLastFixSinceMidnightUTC":13753.3,"GPSLatitude":42.346054,"GPSLongitude":-71.09413,"GPSFixQuality":1,"GPSHeightAboveEllipsoid":-72.17848,"GPSGeoidSep":-108.92389,"GPSSatellites":6,"GPSSatellitesTracked":13,"GPSSatellitesSeen":8,"GPSHorizontalAccuracy":15.6,"GPSNACp":9,"GPSAltitudeMSL":36.745407,"GPSVerticalAccuracy":31.2,"GPSVerticalSpeed":-0.5183727,"GPSLastFixLocalTime":"0001-01-01T00:00:18.48Z","GPSTrueCourse":0,"GPSTurnRate":0,"GPSGroundSpeed":0.5216429090722203,"GPSLastGroundTrackTime":"0001-01-01T00:00:18.48Z","GPSTime":"2020-11-04T03:49:12.8Z","GPSLastGPSTimeStratuxTime":"0001-01-01T00:00:17.98Z","GPSLastValidNMEAMessageTime":"0001-01-01T00:00:18.48Z","GPSLastValidNMEAMessage":"$PUBX,03,13,1,U,165,20,19,000,4,e,190,02,,000,7,-,281,70,09,000,8,U,048,75,24,000,9,-,221,18,,000,11,U,161,57,20,000,13,-,333,03,,000,16,U,085,17,28,023,20,-,035,-2,,000,21,U,128,44,35,024,27,U,049,37,24,000,28,-,280,12,,000,30,-,306,43,12,000*54","GPSPositionSampleRate":0,"BaroTemperature":34.75,"BaroPressureAltitude":-381.98776,"BaroVerticalSpeed":2.1174612,"BaroLastMeasurementTime":"0001-01-01T00:00:18.55Z","AHRSPitch":10.10430070343259,"AHRSRoll":5.812598714909686,"AHRSGyroHeading":3276.7,"AHRSMagHeading":3276.7,"AHRSSlipSkid":-6.162135180442233,"AHRSTurnRate":3276.7,"AHRSGLoad":0.9736198599611823,"AHRSGLoadMin":0.973215863351917,"AHRSGLoadMax":0.97456815644009,"AHRSLastAttitudeTime":"0001-01-01T00:00:18.54Z","AHRSStatus":7}`

I initially was using the `BeautifulSoup` package in Python to process the data, but quickly realized this was overkill and went back to using simple python methods. I loaded all the fields in the JSON into a dictionary in Python and began to print them out as seen below. 
![](https://raw.githubusercontent.com/ryderrnance/Aftermarket_Pilot_Aids/main/Screenshot%20(133).png)
![](https://raw.githubusercontent.com/ryderrnance/Aftermarket_Pilot_Aids/main/Screenshot%20(134).png)
![](https://raw.githubusercontent.com/ryderrnance/Aftermarket_Pilot_Aids/main/Screenshot%20(135).png)

 While this worked, it ended up producing results that were invalid as can be seen in the images below. I spent time digging through the stratux documentation trying to determine why the values are coming back as invalid and was unable to determine why. Some people in the slack suggested that I needed to move in order for the GPS track to develop, or in other words the GPS needs to detect a significant velocity and then it will spit out a direction. They were unable however to tell me why the magnetic heading is not working.

At this point we are going to move onto plan C, which is to implement our own sensor system from scratch. I was able to order a replacement for the MPU9250 IMU from Adafruit which should come in relatively soon. 

![](https://cdn-shop.adafruit.com/1200x900/4554-01.jpg)

The specifications for this board are very impressive. It uses an upgraded version of the sensors that are available to the Stratux and boasts the following specs:

• 3-Axis Gyroscope with Programmable FSR of ±250 dps, ±500 dps, ±1000 dps, and ±2000 dps

• 3-Axis Accelerometer with Programmable FSR of ±2g, ±4g, ±8g, and ±16g

• 3-Axis Compass with a wide range to ±4900 µT

However, this board does not include a barometer, so I will have to look into adding one. A BMP280 would serve this purpose well. 


I also ordered an I2S converter board that will allow for audio output. A photo is included below. This is due to the fact that a Pi Zero does not have an integrated audio output. 
![](https://cdn-shop.adafruit.com/1200x900/3678-00.jpg)



Tasks for sprint 4:
* Get custom sensor setup working
* Work on algorithm for alerts
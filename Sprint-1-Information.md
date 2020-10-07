Welcome to the Aftermarket_Pilot_Aids wiki!

Our goal is to create a feature for older planes to enhance their safety features to recognizes if the planes system has deviations in altitude, directions, and any other data pilots then to analyzes while directing a plane. The user will ideally interface with an app or webpage that will analyze the planes progress throughout it's journey and also uses voice recognition to monitor the conversation between the pilot and the control tower operator so it will already know if any deviation was meant purposely or due to error.


Background: While piloting an aircraft, there are many distractions and things to focus on. As air traffic in the US and across the world increases, as well as drone traffic, decreasing the amount of "head down" time (time when the pilot is looking inside the aircraft rather than outside for traffic) is critical. We aim to create some tools that will aid pilots in this goal. 


# MVP
An acceptable MVP for this project would be a functioning altitude/heading alert bug. The MVP will not need to integrate the voice recognition component, however - that will be a later addition.

# MVP User Stories:
As a private pilot I want a tool that will alert me if I am about to deviate from my ATC assigned heading or altitude

As a steam gauge pilot, I want a tool that will alert me if I deviate from my heading and I need to reset my directional gyro

As a student pilot, I want a tool that will help me develop good habits of keeping my eyes outside the cockpit without deviating from my assigned altitude and heading. 

Flying a long cross country trip, I want a tool that will provide me with the altitude alerting features of a modern autopilot without the expensive install and retrofit. 

# Technologies
For the physical hardware, we anticipate using Raspberry Pi for the processing power. We will need to evaluate which model is best for us. Ultimately the smallest and lowest power consumption model (the Zero) would be ideal, but we need to ensure that we have enough processing power to complete this. For coding, we will be using Python and C, as we are both reasonable familiar. 

For sensing technologies we intend to use an IMU, a barometer, and a magnetometer. We may also decide to use a GPS. As the Raspberry Pi has an OS onboard that has libraries for communicating over various protocols, we hope to utilize SPI or I2C sensors to ease the communication process. SPI would be preferable because the I2C bus on the RasPi does not support clock pulse stretching which many sensors require. 

## Speech Recognition
The biggest unknown in the project currently is the speech recognition. While there are many open source speech recognition libraries out there, our specific circumstances will present two challenges that will control how we select a solution:
*  The system must be able to operate in an environment where there is no internet access
* The cockpit is a noisy environment  

However, there are also some factors that may make the speech recognition process easier:  



* We only require "hot word" identification, and then transcription of numbers. The dictionary for the system does not need to be vast meaning it will not need to look things up or occupy a large volume of storage. 
* The noise that exists in the cockpit (mainly wind noise and engine noise) are both predictable and regular. We may find that we can filter out a certain frequency range and provide a clean signal to the system that it can decipher without any noise
* We do not need high speed transcription. Unlike speech to text, or a response system like Siri or Alexa, a response time of 10-20 seconds is perfectly reasonable for processing the speech signal. This may allow us to process the speech through multiple libraries and make sure they agree. 

During our research, there were a few speech recognition systems that we found and intend to look into further:  Steve Hickson's Raspberry Pi Library, Respeaker, CMU Sphinx, and Jasper. Of the three, Jasper is the only one that supports offline transcription, however Respeaker seems to be regarded as one of the more accurate as it utilizes Mozilla’s deep speech engine.

# Development Environment
For the software, we will be using git for version control, and then we will both be working separately on the code on our own systems. We intend to use either Pycharm or Sublime for code editing. 


# "Literature Review"
As we are developing a new use for existing technologies, there was not very much "literature" to review. We mostly reviewed the documentation for another open source pilot aid, the Stratux. 


These diagrams illustrate the power and data flow of the current hardware components – both operational and nonoperational. The green denotes successfully added or reattached parts (since its removal from the octocopter). The red illustrates components that still need to be integrated into the system. 

Note: The 7.70V power supply can be easily adapted to an adjustable step-down converter and attached to a battery. The only reason we did not use one here is that there was not another in the lab. 
<p align="center">
  <img src="http://s22.postimg.org/ldic0a5xd/Lidar_Hardware_data_Updated_Page_1.png" height="580" width="880">
  <br>
<p align="center">
  <img src="http://s22.postimg.org/662cfxe2p/Lidar_Hardware_power_Updated_Page_1.png" height="580" width="880">
  <br>

####External GPS
The main problem attaching the GPS through the PPS cable to the interface box is the voltage drop that accompanies it. In order for the interface box to correctly differentiate the signals, the square wave input must be at 5V logic. Measured separately, the GPS’s output from the level converter is a 5V square wave as expected. However, once incorporated into the system the square wave registers around 3.2V.(Note for testing: the serial data will work inside, but the time pulse will only be seen if the GPS has a fix outside.) 

A dual supply op amp acting as a buffer has been tested and bumps up the voltage to about 4.5V (with a current of 2mA). This was not practical outside, since it required two additional voltage supplies (a negative and a positive one). To solve this problem, a single supply op amp was used instead (LM386). It was then recommended (Velodyne said another customer discovered this) that the current needed to be at least 5 mA in order to be recognized by the LiDAR’s system. A non-inverting op amp was added, bumping up the current to about 6mA for the GPS Receive cable and 5mA for the GPS Pulse.  None of these changes produced the correct timestamp when tested outside using VeloView. 

Velodyne did send a pre-programmed GPS (Garmin 18x-5hz) that output a correct timestamp. From this, we can conclude that the LiDAR is not the problem; it must be our attached GPS unit. We are now trying to make our GPS signal look exactly like that of the Garmin GPS. This involves making our signal polar using the RS-232 configuration, instead of transistor-transistor logic. The Garmin GPS signal has a polar serial data signal ranging from 5V to -4V. However, its PPS output signal was unipolar at ~5V, just like ours. 

####External INS
The INS can be incorporated into the system in one of two ways. A ROS publisher can be written to add the data into the outputting bag file, or the data can be written to a text file. For the latter option, the LiDAR (with external GPS) data is collected using Wireshark. The timestamps are assumed to be the same here. Using VectorNav Sensor Explorer, the INS has been configured with a baud rate of 460,800 and set to output LLA INS data. When testing outside, make sure to walk around to obtain a fix on the GPS signal.    
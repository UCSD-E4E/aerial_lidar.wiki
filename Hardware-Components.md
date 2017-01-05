This details all of the main electrical components used so far. The diagram below illustrates the current hardware components – both operational and nonoperational. The green denotes successfully added or reattached parts (since its removal from the octocopter). The blue indicates systems that are partially incorporated. The red illustrates components that still need to be integrated into the system.

The most updated system configuration is shown below:
<p align="center">
  <img src="https://s1.postimg.org/4814nnk5r/Lidar_Hardware_Final_Page_1.png" height="580" width="880">
  <br>

An intermediate configuration: 
<p align="center">
  <img src="https://s22.postimg.org/q1ybvgv41/Lidar_Hardware_Updated_Page_1.png" height="580" width="880">
  <br>

The original configuration:
<p align="center">
  <img src="https://s2.postimg.org/otmif3bzd/Lidar_Hardware_Page_1.png" height="580" width="880">
  <br>

####LiDAR
<p align="center">
  <img src="http://velodynelidar.com/images/news/susb.png" height="300">
  <br>
  [Lidar datasheet](http://velodynelidar.com/docs/datasheet/63-9229_VLP16_Datasheet_Rev-A_Web.pdf)
  <br>

The LiDAR (Light Detection and Ranging) pictured above is Velodyne’s VLP-16 model. It works similar to radar, measuring how long it takes for each laser to return back to its source once the first object in its pathway has been found. Sixteen lasers are spinning around, collecting three hundred thousand points per second. In addition to this, it has approximately one hundred meters of range. 

####Interface Box
<p align="center">
<img src="https://s17.postimg.org/ul2y3mva7/Screen_Shot_2015_08_20_at_1_26_39_PM.png"height="420" width="420">
  <br>
[Using the VLP-16 Interface Box](http://www.slideshare.net/BrettJohnson1/hdl32-e-vlp16interfaceboxv1)

As the name suggests, the interface box acts as the interface between an external GPS/INS and the LiDAR. It requires an operating voltage between 9-32V. To attach an external system a PPS cable must be added. This is composed of three output cables – ground (black cable), GPS Pulse (red) and GPS Receive (white). 

####Minnowboard Max
<p align="center">
<img src="http://wiki.minnowboard.org/images/thumb/1/14/MinnowBoardMAX-A2-top.png/510px-MinnowBoardMAX-A2-top.png">
  <br>

This is the main control unit of the system. It has been equipped with Ubuntu 14.04 and uses an attached hard drive for the storage of the LiDAR's large data files.

####Pixhawk Autopilot
<p align="center">
<img src="http://www.dslrpros.com/media//catalog/product/features/Pixhawk.gif">
  <br>
[Pixhawk Quick Start Guide] (http://3drobotics.com/wp-content/uploads/2014/03/pixhawk-manual-rev7.pdf)

The Pixhawk autopilot logs GPS and IMU data just as it did when it flew on the octocopter (has ArduCopter firmware). ROS takes this collected data and files it under the /mavros/global_position/local topic. 

####External GPS Unit
<p align="center">
  <img src="https://s1.postimg.org/5cec0txr3/IMG_2450.png" height="375" width="400">
  <br>
[u-blox 6 GPS Receiver Datasheet] (https://www2.u-blox.com/images/downloads/Product_Docs/NEO-6_DataSheet_(GPS.G6-HW-09005).pdf)
  <br>

The external GPS provides the timestamp necessary to specifically categorize each of the LiDAR’s data points. It must be synchronized with the interface box through the PPS cable using 5V logic and the NMEA protocol sentence $GPRMC. Unfortunately, there is still a synchronization issue with our GPS. It is currently set up using transistor-transistor logic with a unipolar output signal. The output signals for the PPS cable are set up for UART serial communication. 

####RS232 Converter
<p align="center">
  <img src="http://www.karlssonrobotics.com/cart/prodimages/11189-01.jpg" height="350" width="400">
  <br>
 [3232EB datasheet] (http://cdn.sparkfun.com/datasheets/Components/General%20IC/SP3232EBCA-L.pdf)
  <br>
 [RS232 Converter schematic] (https://cdn.sparkfun.com/datasheets/BreakoutBoards/MAX3232_Breakout_v11.pdf)
  <br> 
  [RS232 Converter website link] (https://www.sparkfun.com/products/11189)
  <br>

This part converts the serial data signal (the white cable or GPS Receive) from transistor-transistor logic (unipolar) to the RS232 format (polar), that way the interface box can recognize it. 

####Adjustable Voltage Step-Down Converter
<p align="center">
  <img src="http://www.elecfreaks.com/store/images/product_images/Breakout/BK_DC-DC_01.jpg" height="300" width="450">
  <br>

Three are currently used in the system - 2.7V, 5V, and 12V converters. As shown in the (final) flow chart above, these regulators supply the external GPS, RS232 converter, and interface box with adequate power.    

####External INS
<p align="center">
  <img src="http://www.unmannedsystemstechnology.com/wp-content/uploads/2013/01/VN-200-Rugged-Inertial-Navigation-System.gif" height="300" width="325">
  <br>
  [INS Product Overview] (http://www.unmannedsystemstechnology.com/wp-content/uploads/2013/12/VN-300-Product-Brief.pdf)
  <br>
  [INS User Manual] (http://www.vectornav.com/docs/default-source/documentation/vn-300-documentation/vn-300-user-manual-(um005).pdf?sfvrsn=6)
 <br>

The INS is composed of both an IMU and GPS. Once this is integrated correctly, both the orientation and position data will automatically have the same timestamp, making post-processing the images to be much easier.  

####Garmin GPS
<p align="center">
  <img src= "http://www.gpsnation.com/media/catalog/product/cache/1/image/9df78eab33525d08d6e5fb8d27136e95/0/8/08be6088-6e55-426b-97ee-f7007476c1f9.jpg" height="450" width"350">
  <br>
[Garmin User Manual] (http://www.sput.nl/time/425_TechnicalSpecification.pdf)
  <br>

This GPS can be used in place of the RS232 converter, the connecting GPS, 2.7V converter, and 5V converter. 

####Non-inverting Op Amp and Buffer Circuit
<p align="center">
  <img src="https://s10.postimg.org/l9qww7xy1/IMG_2454.png" height="450" width="350">
  <br>
  [LM124 datasheet](http://www.ti.com/lit/ds/symlink/lm124-n.pdf)
  <br>
  [LM386 datasheet] (http://www.ti.com/lit/ds/symlink/lm386.pdf)
  <br>

Note: This circuitry is no longer required, the RS232 converter solved the problem that this was attempting to fix.

The non-inverting op amp increases the output voltage to a consistent 5.6 volts, if the supply voltage is high enough. The ideal supply voltage is 7.70V, for this causes the output voltages from the buffers to be 5.0-5.3 volts. The resistors used are 10 kOhms and 1 kOhm, for an expected gain of 1.1 (1+1,000/10,000).

The second op amp is set up as a unity gain buffer (or voltage follower). This is an attempt to fix any impedance issues between the GPS and LiDAR circuits. No information on the LiDAR’s input impedance could be obtained. Both op amps are single supply, which makes it easier to operate outside. 

####Logic Level Converter
<p align="center">
  <img src="https://cdn.sparkfun.com/assets/6/7/8/5/f/5228f8cf757b7f90588b456e.png" height="400" width="425">
  <br>
  [LLC schematic] (http://cdn.sparkfun.com/datasheets/BreakoutBoards/Logic_Level_Converter.pdf)
  <br> 
  [LLC website link] (https://www.sparkfun.com/products/retired/11978)
  <br>

Note: This part is no longer required, since the RS232 converter outputs signals at 5V logic.

This converts the 3.3V signals from the external GPS into 5V, so that the interface box can recognize it. However, it does not function correctly when connected to the LiDAR. 
## Welcome to the Aerial LiDAR wiki!

LiDAR (Light Detection and Ranging) is a technology that generates a point cloud by using an array of lasers to measure distance. For archaeologists, a LiDAR scan can be extremely useful for surveying and mapping an unexplored area. Though LiDAR scanning services are available, hiring a pilot and renting the equipment necessary to generate one data set will generally cost a year’s worth of funding for an archaeologist.  

<p align="center">
  <img src="http://s7.postimg.org/s8fmantm3/sys.jpg" height="480" width="680">
  <br>
LiDAR System

A more reasonable alternative is the Velodyne Puck LiDAR. At 300,000 points per second, a detailed point cloud can be generated without siphoning an archaeologist’s funding. Traversing dense underbrush with a machete in the heat can take weeks and does not guarantee results. A LiDAR system attached to a drone can provide archaeologists with an easy way to collect millions of data points in a matter of hours, saving both time and resources. As an aerial platform, it can quickly and accurately survey large areas of land for the potential identification of ancient sites. The system pictured above was flown over the jungles of Guatemala in the hopes of detecting the Mayan temples buried within. 

<p align="center">
  <img src="http://s27.postimg.org/505r2dtxv/Screen_Shot_2015_08_19_at_2_42_01_PM.png" height="480" width="680">
  <br>
Point Cloud data of the campsite in Guatemala

The aim of this summer project was to successfully post-process the data collected from the Guatemala expedition and to reconfigure the hardware to include an external INS and GPS. Because the LiDAR was received only a few days before the trip, not all of the components were integrated completely. Correcting the scans first involves realignment. To achieve this, the GPS and IMU data were applied to the point cloud scans to create a transformed file. The transformed point clouds were then compared with consecutive scans using an iterative closest point algorithm. This process calibrates point cloud scans that are potentially skewed due to unforeseen errors, such as sudden wind causing the drone to bank. Once roughly realigned, the point clouds were combined to create a final point cloud scan of the area of interest. From this, the canopy can be subtracted and the ground can be analyzed for possible archaeological sites, in our case Mayan temples. 
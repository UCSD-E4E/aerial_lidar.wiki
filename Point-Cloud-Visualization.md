<p align="center">
  <br>
  <img src="http://sdk.rethinkrobotics.com/mediawiki-1.22.2/images/c/c2/Rviz_2014.png">

A visual software in ROS, RViz subscribes to the transformation data and point cloud data in the .bag file and plays it back in real time. Although it’s useful for viewing data, RViz cannot process the point cloud so it must be exported to another program. Programs of interest include Meshlab, CloudCompare, and LiForest. 

<p align="center">
  <br>
  <img src="http://meshlab.sourceforge.net/images/icons/eye_cropped.png" height="480" width="480">
Meshlab and CloudCompare can only open .ply files so the point cloud needs to be extracted from the bag file with the transformations applied so the program can display the point cloud correctly. Meshlab is a program build for processing point clouds. It includes a variety of tools for editing point clouds. Though useful in the number of tools the program offers, most of these tools cannot process the data acquired from Guatemala. Because the VLP-16 has 16 lasers, the resolution of the scans decrease as the drone gains elevation. Because of the resolution, Meshlab cannot correctly align two scans even if the scans are identical. This is probably related to the iterative closest point (ICP) algorithm that Meshlab uses.

<p align="center">
  <br>
  <img src="http://www.liforest.com/img/liforest.jpg">

LiForest is a paid program that only supports .las file formats. CloudCompare can be used to convert from .ply to .las. LiForest is a forestry application that can be used to remove canopy, but for our point cloud scans, the program did not work. Aside from that, LiForest does have the option of changing the point cloud’s color to match elevation, so it is visually more appealing than viewing the point cloud on applications like Meshlab and CloudCompare which displays the point cloud in solid colors because the point clouds do not have RGB color attributed to them. 
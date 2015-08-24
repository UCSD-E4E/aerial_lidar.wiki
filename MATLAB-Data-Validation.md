**IMU and GPS Synchronization**

One of the possible visualization problems with the data collected in Guatemala is that the IMU and GPS data might not be correctly synchronized, which would make our points on the point cloud to be plotted in the wrong position (based on the orientation collected on that position) over time. One of the approaches to solve that is to plot the IMU data separately, verify the orientation of the LiDAR with respect to time, and compare with the data plot on the point cloud. The idea is to see if the data plot on the point cloud matches the orientation plot of the LiDAR. A way of doing that would be to compare the orientation of the LiDAR in relation to the ground, because on the point cloud you can see the ground moving (changing in angulation) while our LiDAR moves and generates the point cloud. This tells us that something might be wrong with that orientation. We should be able to resynchronize it based on the new information obtained.

**Extract IMU data**

The first step towards analyzing the orientation data is to be able to extract the IMU data from the bag file. You can write just the IMU data in a new bag file, running the write_imu_data.py while playing the original bag file. Another option is to write the IMU data on a txt file, using the command “rostopic echo –p /mavros/imu_data > imu.txt”, that way you can easily import the data to MATLAB and analyze it.

**MATLAB analysis of IMU data**

The IMU data is given in quaternion coordinates. For a better interpretation we converted it to Euler angles using the Matlab function quat2angle(). Euler angles gives us the pitch, roll and yaw rotation angles in an airplane, as shown below. 

<p align="center">
<br>
  <img src="https://yaronvazanadotcom.files.wordpress.com/2015/01/yawptchroll.gif?w=595&h=473">                        
Roll, pitch, and yaw angles determine the orientation of the octo-coptor

Looking at the LiDAR as our airplane, and our IMU data as the orientation of this airplane, and recording that, what we are looking for here is the angulation of the LiDAR in relation with the ground. We can easily see that the angulation of the roll axis can tell us exactly this angulation with respect to the ground (at least at the beginning, while the LiDAR is flying straight and not curving).

A way to analyze this is to plot a line on MATLAB (representing the ground) and rotate this line based on the roll angle. Doing that we have a projection of our ground based only on the IMU data. The Matlab code, movie2.m, in the displayQuatCurve folder, accomplishes this task by importing the IMU data exported from the .bag file and projecting the information onto a line that represents the orientation of the octo-coptor. The Matlab code will export the results as a video. 


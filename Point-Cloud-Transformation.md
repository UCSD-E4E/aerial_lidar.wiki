The Puck VLP-16 LiDAR assumes it is oriented as shown below.
<p align="center">
  <img src="http://s29.postimg.org/5cizv2y53/Puck_Orientation.jpg height="480" width="480"">
  <br>
Velodyne Puck VLP-16 LiDAR’s innate orientation

**Initial Orientation Adjustment**

The problem is the LiDAR is not mounted this way on the Octo-Coptor. Because of this orientation change, an initial static transformation is necessary to reorient the LiDAR data with the fcu's orientation. To apply this fix, run the shell file, static_tf.sh. The shell file takes the given angles and reorients the LiDAR so it matches the fcu’s orientation.
Once the LiDAR is oriented correctly with the fcu, the point cloud data should now be oriented correctly when played back. The final step is to give the LiDAR point clouds GPS data so RViz knows where to plot the data. The shell file “tf.sh” accomplishes this task by running a transformation node that RViz subscribes to. GPS data is obtained by subscribing to “/mavros/global_position/local” and importing “PoseWithCovarianceStamped” from ”geometry_msgs.msg”. “msg.pose.pose.position” gets the Cartesian coordinates from the .bag file. “msg.pose.pose.orientation” gets the quaternion angles from the .bag file. If Euler angles make more sense, use the tf package built into Python to convert from Quaternion to Euler angles. Refer to the Python code, test_broadcaster.py, for more information.  The node uses the first set of GPS data received as a reference origin. All future points are compared with this point so the played back data can be viewed on RViz.

**Point Cloud Extraction and Transformation**

Meshlab was a recommended program to process point cloud data because RViz was only meant to view point cloud data. As mentioned in _Point Cloud Visualization_, Meshlab can't read the .bag file format, and it can only open the .ply file format. In ROS, there is a library called "pcl_ros" 

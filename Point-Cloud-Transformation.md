The Puck VLP-16 LiDAR assumes it is oriented as shown below.
<p align="center">
  <img src="https://s29.postimg.org/5cizv2y53/Puck_Orientation.jpg height="480" width="480"">
  <br>
Velodyne Puck VLP-16 LiDAR’s innate orientation

**Initial Orientation Adjustment**

The problem is the LiDAR is not mounted this way on the octo-coptor. Because of this orientation change, an initial static transformation is necessary to reorient the LiDAR data with the fcu's orientation. To apply this fix, run the shell file, static_tf.sh. The shell file takes the given angles and reorients the LiDAR so it matches the fcu’s orientation.

Once the LiDAR is oriented correctly with the fcu, the point cloud data should now be oriented correctly when played back. The final step is to give the LiDAR point clouds GPS data so RViz knows where to plot the data. The shell file “tf.sh” accomplishes this task by running a transformation node that RViz subscribes to. GPS data is obtained by subscribing to “/mavros/global_position/local” and importing “PoseWithCovarianceStamped” from ”geometry_msgs.msg”. “msg.pose.pose.position” gets the Cartesian coordinates from the .bag file. “msg.pose.pose.orientation” gets the quaternion angles from the .bag file. If Euler angles make more sense, use the tf package built into Python to convert from Quaternion to Euler angles. Refer to the Python code, "test_broadcaster.py", for more information.  The node uses the first set of GPS data received as a reference origin. All future points are compared with this point so the played back data can be viewed on RViz. Refer to the README.txt in the Shell_Files folder for a detailed outline of running transformation nodes.

**Point Cloud Extraction and Transformation**

Meshlab was a recommended program to process point cloud data because RViz was only meant to view point cloud data. As mentioned in _Point Cloud Visualization_, Meshlab can't read the .bag file format, and it can only open the .ply file format. In ROS, there is a library called "pcl_ros" that can conveniently subscribe to the "/velodyne_points" and place the point cloud into individual pcd files. The problem that arises with this is the point cloud in the .bag files do not have IMU data associated with it so none of the pcd files will be oriented correctly. 

One idea to extract the sensor points from the bag file with the right coordinate transformation, is to create a ros listener that subscribes to the tf node (responsible for sending the coordinate transformation to RViz) and from there, extract the right data. Refer to the C++ code, "listener_tf.cpp", for more information. The listener_tf.pp subscribes to the point cloud in "/velodype_points" and the IMU data from the transformation nodes and applies the transformation onto each point cloud from the same time stamp. Once the point cloud is transformed, the new point cloud is placed into a new bag file. 

Once the new bag file is created, pcl_ros can now be used to extract the newly transformed point cloud from the bag file using "pointcloud_to_pcd". A shell file "record_bag_o_pcd.sh" was created to make this process quicker. When using "pointcloud_to_pcd", the function requires a point cloud node to subscribe to so it knows where to search for points. After running "listener_tf.cpp", the point clouds are now stored in "/pointcloud2". To convert the pcd file to ply, pcl_ros has another program call "pcd2ply". For simplicity, use the shell file "pcd2ply.sh" to convert all pcd files in one file to ply files. Now that the point cloud is saved in a file format that Meshlab can open, open Meshlab and load the ply files. 

**_REFER TO THE DATA USAGE FLOWCHART PDF FOR AN OVERVIEW OF HOW DATA IS USED IN THIS PROJECT_**

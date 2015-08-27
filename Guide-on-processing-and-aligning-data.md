**Viewing point cloud data stored in .bag file**
* Step 1: Run roscore
 * If roscore is not running, RViz will not run
 * Transformation nodes also require a ROS master to communicate to
* Step 2: Run shell script "run_rviz.sh"
 * Script opens RViz and sets simulation time to true
 * Setting simulation time to true uses the time when the files were recorded so transformations can be applied correctly
 * RViz will complain about old transformation data if simulation time is not set to true
* Step 3: Run shell script "run_static_tf.sh"
 * This script will reorient the LiDAR with the flight control unit so outputted data will have the correct x y z coordinates
* Step 4: Run shell script "run_tf.sh"
 * This script runs the test_broadcaster.py Python code which gives the point cloud GPS data and orientation data
* Step 5: Run shell script "play_bag_file.sh"
 * This script will play a specific bag file at a specific time in the bag file

**Transforming point cloud in .bag file with transformation data and storing transformed point cloud in new .bag file**
* Step 1: Run roscore
* Step 2: Run shell script "run_static_tf.sh" 
* Step 3: Run shell script "run_tf.sh"
* Step 4: Run shell script "run_pointcloud_tf.sh"
 * Compiles and runs the C++ code "listener_tf.cpp"
 * This code subscribes to velodyne_points and the tf node so it can apply the transformations to the velodyne_points point cloud and outputs it to a specific file with a specific name
 * Specify the directory and the name of the file before you run the code
* Step 5: Run shell script "play_bag_file.sh"

_To verify the transformed point cloud is correct, run RViz and play the bag file. Change the pointcloud2 topic from /velodyne_points to to /pointcloud2 for RViz to display the point cloud._ 

**Getting .ply point cloud scans from .bag file** <br>
_Follow these steps after you have a transformed .bag file_
* Step 1: Run roscore
* Step 2: Run shell script "record_bag_to_pcd.sh"
 * This shell file uses the pcl_ros library to subscribe to a point cloud topic and output what it hears as a .pcd file
* Step 3: Play the transformed bag file using rosbag play <br>
_At this point, you should have a folder of .pcd files named after the scan's timestamp_
* Step 4: Run the shell script "rename_pcd.sh"
 * This script counts all the .pcd files in the folder and renames them in reverse chronological order
 * The purpose of this is so we can conveniently locate a specific scan
* Step 5: Run the shell script "pcd2ply.sh"
 * This script converts every .pcd file in a folder to a .ply file format

**Auto align point cloud scans using tuto_pairwise_incremental_registration** <br>
_The pairwise_incremental_registration code only supports .pcd files_
* Step 1: Copy the files pairwise_incremental_registration.cpp and CMakeLists.txt into a folder called tuto-pairwise
* Step 2: Compile the code 
* Step 3: Run the code using ./pairwise_incremental_registration pointcloudscan1.pcd pointcloudscan2.pcd
 * The code will align pointcloudscan1.pcd with pointcloudscan2.pcd
 * Once complete, the program will output the new point cloud as 1.pcd
 * Be sure to rename the file or the file will be overwritten the next time the registration is used
 * In the C++ code, there are 2 areas where the parameters can be changed to improve the registration.
  * leaf size can be made smaller to improve precision, but the registration will run longer
  * If the leaf size is too big, the point clouds will not align itself
  * Iteration can also be changed to set the number of iterations the code will run
  * A bigger iteration will result in a better aligned point cloud, but it will run longer
  * Iteration set at 99 even though some scans don't require this many iteration. Saves time by not having to recompile the code every time.
  * Depending on the scans, these parameters may be edited to ensure a better alignment

_For a complete guide on how the pairwise_incremental_registration works, refer to the 
[http://pointclouds.org/documentation/tutorials/pairwise_incremental_registration.php (link):_
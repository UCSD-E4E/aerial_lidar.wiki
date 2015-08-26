**Meshlab's Automatic Pair Alignment Functionality**

Meshlab has a built in function that can automatically align two selected point cloud scans with one another. The algorithm requires two user inputs before it begins auto alignment as shown below. The program has never aligned two point cloud scans correctly even after testing this function with different values for overlap and tolerance. As a final verification, a point cloud scan was duplicated and compared with each other on Meshlab. When the automatic pair alignment function was used, it misaligned the two scans even though they were aligned to begin with. This function does not work well for this project. 
<p align="center">
  <img src="http://s22.postimg.org/7jlpmjegh/meshla.png">
  <br>
Meshlab screenshot showing automatic pair alignment settings

**Meshlab's point to point align functionality**

Another built in function in Meshlab, point to point align requires the user to choose at least four points from both scans that are the same points, Meshlab can align two scans based on the chosen points. This function works well if the number of scans were low, but because each data set includes over one thousand scans, this method is impractical. 
<p align="center">
  <img src="http://s13.postimg.org/i86vq7nzb/meshlabb.png">
  <br>
Meshlab's point based alignment

**PCL's Iterative Closest Point (ICP) Algorithm Alignment** 

There is code available online that can take two point clouds in the .pcd file format and align them based on the icp algorithm in the pcl_ros library. This code works, but it requires constant user feedback. If the scans do not align correctly, the user has to edit the code to either adjust the sensitivity or the number of iteration the code should go through before it stops running. In terms of time consumption, this method is the best for aligning the data collected from Guatemala. For the algorithm to work, the user must first go through the individual scans and combine consecutive scans that are oriented correctly. This creates a denser point cloud scan, and it decreases the number of scans that the algorithm will have to go through. 

**Point Cloud Alignment Results**

Below are some results illustrating the different methods used to approach the point cloud misalignment issue. 
<p align="center">
  <img src="https://lh3.googleusercontent.com/DT6SkIWXnoq451qxjU1VcuPP0vqVXrqgl29cvE25ab464h7YzQIaztAHJ2zMVPmaAeWvncrGrMCUAwU=w907-h776">
  <br>
Two consecutive scans before alignment
<p align="center height="480" width="680"">
  <img src="https://lh3.googleusercontent.com/pd0uwx4SMG9Cg1_pYSGlKEp7lRVHRRSiBU4lZbw1BP1atp8vwjrMd_xR2vb8PivU1JF-ce7FVc4OrFg=w907-h776">
  <br>
Alignment after using Meshlab’s point to point function
<p align="center height="480" width="680"">
  <img src="https://lh6.googleusercontent.com/LsEpvmU1itQXZDQcgzUU5SqZP8XDhULrljjsrl5tQk7iqy2nqc2Liu1mg6SCcBrCAv8IqbHUyWRtD2Q=w907-h776 height="480" width="680"">
  <br>
Alignment after running PCL’s ICP algorithm
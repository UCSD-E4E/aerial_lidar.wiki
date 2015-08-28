**How to Connect the Minnowboard to a Monitor**
* Note: You may need to press "I" (to Ignore) at some point during this tutorial to continue. Make sure you use the minnowboard keyboard to do this.
* Step 1: Attach monitor and keyboard to the minnowboard
* Step 2: Open terminal to set up a sudo screen
 * For a Mac
   cd /dev
   Use 'ls' to find USB port numbers, use them in place of the X's below
   sudo screen /dev/tty.usbserial-XXXXXXXX 115200
 * For Ubuntu
   ls /dev/tty*
   sudo picocom -b 115200/dev/ttyUSB0
* Step 3: Press the down arrow, then enter. Repeat
* Step 4: Boot into Rootshell
* Step 5: Open a new terminal to get the date 
 * date "+%m%d%H%M%Y.%S"
* Step 6: In original terminal window write 'date' followed by the numbers returned from the previous step
* Step 7: Reboot, then resume
* Step 8: Enter minnowboard login - eric
* Step 9: Enter password - dronelab
* Stemp 10: cd eric
 * ls to see scripts
* Step 11: Use ./1080display.sh or ./minidisplay.sh to connect

**How to Check the External GPS Timestamp**
* Note: You must be outside to acquire a GPS satellite fix. Try to be in a relatively open area. Make sure GPS is not obstructed or too close to the LiDAR. 
* You will need: An oscilloscope, to cables to connect to the scope, a computer, ethernet cable and the lidar
* Step 1: Hook up scope
 * 1st channel - white PPS cable and ground for the GPS Receive signal (this is the serial data)
 * 2nd channel - red PPS cable and ground for the GPS Pulse signal (this is the time pulse)   
* Step 2: Attach ethernet to your computer and interface box
* Step 3: Turn lidar on
 * The scope should look like this
<p align="center">
  <img src="http://s24.postimg.org/ejffq42v9/TEK0000.png">
  <br>
* Step 4: Open Velodyne's VeloView
* Step 5: Click on sensor stream icon
 * Select VLP-16 model
<p align="center">
  <img src="http://s28.postimg.org/5nrb42zi5/Sensor_Config_shot.png">
  <br>
* Step 6: A window should pop up
 * Click 'allow' to connect to lidar
 * If you select 'deny', the program will not see attached lidar
 * If it's working correctly, a 3D image should be visible
<p align="center">
  <img src="http://s28.postimg.org/wbib07uwt/allow_deny_shot.png">
  <br>
* Step 7: Click on spreadsheet icon to see incoming data
<p align="center">
  <img src="http://s28.postimg.org/v7y6o9a9p/spreadsheet_shot.png">
  <br>
* Step 8: Pause incoming datastream, shown below
<p align="center">
  <img src="http://s28.postimg.org/xf2fc6fjx/timestamp_shot.png">
  <br>
* Step 9: Record corresponding minute number (make sure it's not on the hour, this could lead to falsely correct readings)
* Step 10: From the timestamp column of the spreadsheet, choose the most recent data log
 * This number is in microseconds
* Step 11: Convert timestamp to minutes
 * Divide by 1,000,000
 * Divide by 60
 * If this number matches the minute number recorded in step 9, the GPS is synced correctly
 * If this number does not match, the GPS is not integrated 

**How to Check the INS data**
* Step 1: Connect INS to your computer's USB port
* Step 2: Open VectorNav Sensor Explorer
 * This can only be downloaded in Windows unfortunately)
* Step 3: Go to File, Connect to Sensor
 * Select the correct COM port and set baud rate to 460,800
* Step 4: Under Properties, set 'LLA' as the data output under the INS heading 
* Step 5: Walk around outside to obtain GPS fix
* Step 6: Open terminal and run 'vn300.py' file to see data output
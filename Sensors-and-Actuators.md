### Hokuyo lidar

*If you get weird errors:* power off, and on again. 

* rosrun urg_node urg_node /dev/ttyACM0
* try laser filtering package later : http://wiki.ros.org/laser_pipeline 

_Sensor info_
* Hokuyo urg 04lx ug01: https://www.hokuyo-aut.jp/02sensor/07scanner/urg_04lx_ug01.html 
* Hokuyo ust-10lx: https://www.hokuyo-aut.jp/02sensor/07scanner/ust_10lx_20lx.html 

### IMU
* Roslaunch razor_imu_9dof razor-pub-and-display.launch brings up a gui and also publishes an /imu topic in format sensor_msgs/imu http://docs.ros.org/api/sensor_msgs/html/msg/Imu.html 
* Get covariance matrix from datasheet: http://robotics.stackexchange.com/questions/382/how-to-fuse-linear-and-angular-data-from-sensors 
* If having a hard time connecting to IMU, open arduino and check port (or ls/devtty* and unplug/plug in). Make sure the port specified in yaml file and 56400 baud rate.

### VESC
* Almost everything necessary to start working is here:
http://www.electric-skateboard.builders/t/new-vesc-user-read-this-complete-walktrough-of-the-vesc/2980

_BLDC Motor Detection Results:_

Detection results (MST, 11/04):
* Integrator limit: 80.41
* BEMF Coupling: 605.88
* Hall sensor detection failed:
-1, -1, -1, -1, -1, -1, -1, 3


Remember to reboot VESC after every configuration write!

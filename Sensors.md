Working with Hokuyo lidar
rosrun urg_node urg_node /dev/ttyACM0
* try laser filtering package later : http://wiki.ros.org/laser_pipeline 

Sensor info
Hokuyo urg 04lx ug01: https://www.hokuyo-aut.jp/02sensor/07scanner/urg_04lx_ug01.html 
Hokuyo ust-10lx: https://www.hokuyo-aut.jp/02sensor/07scanner/ust_10lx_20lx.html 


IMU
Roslaunch razor_imu_9dof razor-pub-and-display.launch brings up a gui and also publishes an /imu topic in format sensor_msgs/imu http://docs.ros.org/api/sensor_msgs/html/msg/Imu.html 
Get covariance matrix from datasheet
http://robotics.stackexchange.com/questions/382/how-to-fuse-linear-and-angular-data-from-sensors 


If having a hard time connecting to IMU, open arduino and check port. Make sure the port specified in yaml file and 56400 baud rate.

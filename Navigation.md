





Navigation stack
Useful reference for frame conventions (odom, map, etc.): http://www.ros.org/reps/rep-0105.html#coordinate-frames 
Confused about map, odom frames? http://answers.ros.org/question/222567/specific-odom-frame-responsibility/ 


To-do:
http://wiki.ros.org/navigation/Tutorials/RobotSetup/Odom (this tutorial for odometry_publisher)
http://wiki.ros.org/navigation/Tutorials/RobotSetup/TF


Need to give it:
Sensor transforms (tf)
Odometry source (nav_msgs/odometry)
Basically an integrator
Contains pose, twist (velocity)
This is where we’ll use our kinematic model
Base controller
Receives velocity commands and turns them into motor commands
Need to write our own?
Sensor source (sensor_msgs/LaserScan)


Nav stack maintains a local costmap independent of mapping, based on laser scans. Set ray-trace distance larger than obstacle detection distance. 


Robot_pose_ekf provides fusion of odometry data between wheel odometry (or scanmatch odometry) and imu readings. For the correction step, they use difference between predictions instead of an absolute correction step. 


Odometry publisher is in imu_odom/src/odometry_publisher.cpp on imu_odometry branch 


Tutorials: http://wiki.ros.org/husky_navigation/Tutorials/Husky%20Move%20Base%20Demo 
Will have to clone from github/husky/husky and husky_simulator. I got some weird errors and sudo apt-get isntall ros-indigo-[package] for a bunch of unknown dependencies.








TF
Writing a tf broadcaster: http://wiki.ros.org/tf/Tutorials/Writing%20a%20tf%20broadcaster%20(C%2B%2B) 
For error “plugin not found”: http://answers.ros.org/question/91231/rqt-plugin-not-listedfound-in-list-returned-by-rqt-list-plugins/?answer=91386#post-id-91386 


Rosrun rqt_tf_tree rqt_tf_tree
Rosrun tf view_frames : returns pdf file of tf tree at that time
Rosrun tf tf_monitor: print out info about current tf tree to terminal
Rosrun tf tf_echo <source frame> <target frame> 


Transform between parent frame, child frame corresponds to Hchildparent ? 
Yep I think this is right, it’s “in parent frame, child frame looks like H”. Check here: http://wiki.ros.org/navigation/Tutorials/RobotSetup/Odom 
The /odom frame is the place where your robot is initialized, while the /map frame is the origin of your map. Those are usually NOT the same (except your robot is standing at the exact origin of your map when beeing initialized).
In general, hierarchy is world->map->odom


Our tf tree will most likely look like this one: 








Robot_localization
Ekf node
Subscribes to tf, imu
Published nav_msgs/Odometry 


Robot_pose_ekf
Used to construct a better estimate of odometry from multiple odometry sensors. 
Tutorial: https://chidambaramsethu.wordpress.com/2013/07/15/a-beginners-guide-to-the-the-ros-robot_pose_ekf-package/ 
Remap /imu_data subscription topic? 
Published nav_msgs/Odometry: http://docs.ros.org/api/nav_msgs/html/msg/Odometry.html 
Only uses IMU to get orientation vector -> this won’t work for pure IMU integration 

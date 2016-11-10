###Navigation stack
* Useful reference for frame conventions (odom, map, etc.): http://www.ros.org/reps/rep-0105.html#coordinate-frames 
* Confused about map, odom frames? http://answers.ros.org/question/222567/specific-odom-frame-responsibility/ 
* http://wiki.ros.org/navigation/Tutorials/RobotSetup/Odom (this tutorial for odometry_publisher)
* http://wiki.ros.org/navigation/Tutorials/RobotSetup/TF

Need to give it:
* Sensor transforms (tf)
* Odometry source (nav_msgs/odometry)
* Basically an integrator
* Contains pose, twist (velocity)
* This is where we’ll use our kinematic model
* Base controller
* Receives velocity commands and turns them into motor commands
* Need to write our own?
* Sensor source (sensor_msgs/LaserScan)

Nav stack maintains a local costmap independent of mapping, based on laser scans. Set ray-trace distance larger than obstacle detection distance. 

Robot_pose_ekf provides fusion of odometry data between wheel odometry (or scanmatch odometry) and imu readings. For the correction step, they use difference between predictions instead of an absolute correction step. 

IMU odometry publisher (abandoned, for now) is in imu_odom/src/imu_odometry_publisher.cpp 

**Robot_pose_ekf**

Used to construct a better estimate of odometry from multiple odometry sensors. 
Tutorial: https://chidambaramsethu.wordpress.com/2013/07/15/a-beginners-guide-to-the-the-ros-robot_pose_ekf-package/ 
Remap /imu_data subscription topic? 
Published nav_msgs/Odometry: http://docs.ros.org/api/nav_msgs/html/msg/Odometry.html 
Only uses IMU to get orientation vector -> this won’t work for pure IMU integration 

###TF
* Writing a tf broadcaster: http://wiki.ros.org/tf/Tutorials/Writing%20a%20tf%20broadcaster%20(C%2B%2B) 
* For error “plugin not found”: http://answers.ros.org/question/91231/rqt-plugin-not-listedfound-in-list-returned-by-rqt-list-plugins/?answer=91386#post-id-91386 

* rosrun rqt_tf_tree rqt_tf_tree
* rosrun tf view_frames : returns pdf file of tf tree at that time
* rosrun tf tf_monitor: print out info about current tf tree to terminal
* rosrun tf tf_echo <source frame> <target frame> 

* Transform between parent frame, child frame corresponds to child -> parent ? 
* Yep I think this is right, it’s “in parent frame, child frame looks like H”. Check here: http://wiki.ros.org/navigation/Tutorials/RobotSetup/Odom 
* The /odom frame is the place where your robot is initialized, while the /map frame is the origin of your map. Those are usually NOT the same (except your robot is standing at the exact origin of your map when beeing initialized).
* In general, hierarchy is world->map->odom

Our tf tree will most likely look like this one:

![](https://kazuotani14.github.io/images/mrsd_teamd_wiki/navstack1.png)

Overall navigation stack architecture: 

![](https://kazuotani14.github.io/images/mrsd_teamd_wiki/navstack2.png)


###Robot_localization
Ekf node
Subscribes to tf, imu
Published nav_msgs/Odometry 

###Notes from 'Learning ROS' book###
* global navigation is used to create paths for a goal in the map or a far-off distance
* local navigation is used to create paths in the nearby distances and avoid obstacles; for example, a sqquare window of 4x4 meters around the robot
* separate costmaps for global and local navigation, with parameters editables in costmap_common_params.yaml, global_costmap_params.yaml, local_costmap_params.yaml

###teb_local_planner
* Source code: https://github.com/rst-tu-dortmund/teb_local_planner
* Tutorial source code: https://github.com/rst-tu-dortmund/teb_local_planner_tutorials
* input: /odom, /scan, /tf, /map; output: /cmd_vel
* roslaunch teb_local_planner_tutorial robot_carlike_in_stage.launch will give a demonstration of the path planner using stage simulator for inputs. Given a navigation goal point in rviz, global path and local path will be created. It is also capable of avoiding unknown obstacles (tested by shifting the maze in stage).

We used a Hokuyo 2D lidar for localization in our project. This page contains pointers for running some of the third-party ROS packages available for this purpose.

__Hector SLAM__

http://wiki.ros.org/hector_slam?distro=indigo 

If you want to make a 2D map from Lidar, this is the fastest way to get up and running. Hector SLAM does not require odometry from other sensors - it works purely by scan-matching.

For setup, I mainly followed this: https://hackaday.io/project/7284-oscar-omni-service-cooperative-assistant-robot/log/26164-first-foray-into-ros 

Make sure to set up a tf static transform between base_frame and laser. (0 0 0 0 0 0) works for now. 
I also changed odom_frame = default nav to odom_frame = default base_footprint
 
_Internal packages_
* Hector_mapping: the SLAM node Publishes: map in form of nav_msgs/OccupancyGrid, estimated robot pose. A bunch of parameters to tweak
* Hector_map_server: “hector_map_server provides a service for retrieving the map, as well as for raycasting based obstacle queries (finds next obstacle in the map, given start and endpoint in any tf coordinate frame)”
Sounds important… 
* Hector_geotiff: saves map and robot trajectory to geotiff image files
* Hector_trajectory_server: saves tf-based trajectories
* Hector_nav_msgs: contains messages and services used in hector_slam stack
* Hector_imu_attitude_to_tf: publishes roll/pitch from imu to tf. Don’t really need this for car. 

To publish odometry from Hector SLAM, set parameter “pub_odometry” to “true”. There's also some coordinate frame changes you have to make in the launch file; the working file is in hector_mapping/launch/hector_odom.launch. This parameter is undocumented, but it works….

http://answers.ros.org/question/104966/using-hector-mapping-for-odometry-with-amcl-for-localization-in-a-pre-given-map/ 


__AMCL (part of the navigation stack)__

http://wiki.ros.org/amcl 

AMCL requires a known map: To make one, run gmapping or hector slam, then “rosrun map_server map_saver” to save the map to a yaml and pgm. http://wiki.ros.org/map_server 

When launching AMCL: "rosrun map_server map_server your_map.yaml" to load the map.

_Launching AMCL_
1. SSH into Jetson, set up ROS_MASTER_URI, ROS_IP on Jetson and local machine
2. On Jetson: _roslaunch loco amcl.launch_
3. On local machine: _roslaunch loco rviz.launch_ (Launches rviz with config file to visualize AMCL stuff. This assumes that you have the latest loco_car repo on your computer)
4. Give it an initial pose estimate in rviz by clicking '2D pose estimate' on top toolbar and telling it approximately where it is. The localization estimate should converge after some movement.

__Canonical Scan Matcher__
ROS package laser_scan_matcher: http://wiki.ros.org/laser_scan_matcher 
Can provide standalone odometry with keyframe-based scan-to-scan matching (much faster vs. Hector’s scan-to-map matching), but matching speed can be improved with other sensors (ex. IMU yaw). 

We used this to improve our AMCL localization.


__Cartographer__
Want to try cartographer? https://google-cartographer-ros.readthedocs.io/en/latest/#cartographer-ros-integration
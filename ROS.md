ETH Zurich’s ROS best practices: https://github.com/ethz-asl/ros_best_practices/wiki 


loco directory
There is a loco directory in the ros workspace on the jetson. This directory is meant for holding all of the high-level launch files for our SBCs (launch files that call launch files of subsystems). 
roslaunch loco jetson_test.launch


Running rviz on local machine
On odroid:
export ROS_MASTER_URI=http://[odroid ip]:11311
export ROS_IP=[odroid ip]


On local machine:
export ROS_MASTER_URI=http://[odroid ip]:11311
export ROS_IP=[localmachineip]


If you’re confused about this stuff like I was: http://wiki.ros.org/ROS/EnvironmentVariables 
export sets environment variables in Linux. 
_
[run whatever stuff you want]
rosrun rviz rviz (visualize laserscan, set fixed\ frame to /laser for hokuyo testing)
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


General ros notes
rostopic echo [topic name] -c to echo without scrolling
rosdep install --from-paths src --ignore-src --rosdistro indigo -y to install dependencies for everything
rqt_graph  to see node graph. Convenient for figuring out how system works




Misc
rostopic hz [topic_name] 
roslaunch teleop_twist_joy teensy_teleop.launch

rosdep install --from-paths [path to WORKSPACE src] --ignore-src --rosdistro=[ROSDISTRO] -y
Ex. rosdep install --from-paths src --ignore-src --rosdistro=indigo -y


AF_INET issue: http://answers.ros.org/question/163556/how-to-solve-couldnt-find-an-af_inet-address-for-problem/ 
“Error while crawling issue” for roscd: http://answers.ros.org/question/76896/permission-denied-gvfs/ 
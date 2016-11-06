ETH Zurich’s ROS best practices: https://github.com/ethz-asl/ros_best_practices/wiki 

**Commonly used launch files**

* loco amcl.launch
* loco hector_slam.launch
* loco odometry.launch

**Running rviz on local machine** 

_On Jetson:_

* SSH in first 
* export ROS_MASTER_URI=http://[jetson ip]:11311
* export ROS_IP=[jetson ip]
* roslaunch [something]

_On local machine:_

* export ROS_MASTER_URI=http://[jetson ip]:11311
* export ROS_IP=[localmachineip]
* rosrun rviz rviz (visualize laserscan, set fixed\ frame to /laser for hokuyo testing)

You have to do this every time you open a new terminal. Hopefully at some point, we'll get our own router to set up static IPs and bash scripts for this. 

If you’re confused about this stuff like I was: http://wiki.ros.org/ROS/EnvironmentVariables 
export sets environment variables in Linux. 



**General ros notes**

* rostopic echo [topic name] -c to echo without scrolling
* rosdep install --from-paths src --ignore-src --rosdistro indigo -y to install dependencies for everything
* rqt_graph  to see node graph. Convenient for figuring out how system works
* rostopic hz [topic_name] 
* roslaunch teleop_twist_joy teensy_teleop.launch
* rosdep install --from-paths [path to WORKSPACE src] --ignore-src --rosdistro=[ROSDISTRO] -y (ex. rosdep install --from-paths src --ignore-src --rosdistro=indigo -y)
* AF_INET issue: http://answers.ros.org/question/163556/how-to-solve-couldnt-find-an-af_inet-address-for-problem/ 
“Error while crawling issue” for roscd: http://answers.ros.org/question/76896/permission-denied-gvfs/ 
**Best practices**
* ETH Zurich’s ROS best practices: https://github.com/ethz-asl/ros_best_practices/wiki 
* C++ Style Guide: http://wiki.ros.org/CppStyleGuide
* Auto-formatting for ROS code! : https://github.com/davetcoleman/roscpp_code_format
     * command+shift+k to autoformat in atom

**Commonly used launch files**

* loco amcl.launch
* loco hector_slam.launch
* loco odometry.launch
* roslaunch teleop_twist_joy teensy_teleop.launch 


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

**Making a new node**

1. Write c++ node. Refer to ETHZ best practices, as well as some of their code in https://github.com/ethz-asl/rotors_simulator/tree/master/rotors_control. For a simplified example of these practices, see our code for imu_odom/src/imu_odometry_publisher. 
2. Put this code in src folder in appropriate directory. If it's a small node that performs a function specific to our robot, it should be in loco. 
3. In package.xml for package, add build_depend and run_depend for everything the node depends on, if it's not there already.
4. In CMakeLists.txt for package, add the same dependencies you added in step 3 to the part within find_package(catkin REQUIRED COMPONENTS ....)
5. Declare a c++ executable in CMakeLists.txt. For example: 

     add_executable(old_odometry_publisher src/old_odometry_publisher.cpp)
target_link_libraries(old_odometry_publisher ${catkin_LIBRARIES})
6. Do final tests on node, including tests within robot system. 
7. Commit and push to team repo. Refer to git workflow in Linux section. Make sure node is documented in wiki.


__Other pointers__
* Test the node, perhaps with fake/simulated inputs with a fake data publisher or 'rostopic pub'. 
* Make sure code has parameters (not hard-coded in c++) so that its behavior can be adjusted without recompiling. This can be done by making a launch file that reads parameters from a yaml file, then starts the node. 

**General ros notes**

* rostopic echo [topic name] -c to echo without scrolling
* In catkin_ws: **rosdep install --from-paths src --ignore-src --rosdistro indigo -y** to install dependencies for everything
* rosrun rqt_logger_level rqt_logger_level to set logger levels with GUI
* rqt message publisher to publish test messages, ex. for cmd_vel
* rqt_graph  to see node graph. Convenient for figuring out how system works
* rostopic hz [topic_name] 
* rostopic echo -p [topic_name] to output data in matlab-readable format. Just copy and paste
* roslaunch teleop_twist_joy teensy_teleop.launch
* rosdep install --from-paths [path to WORKSPACE src] --ignore-src --rosdistro=[ROSDISTRO] -y (ex. rosdep install --from-paths src --ignore-src --rosdistro=indigo -y)
* Another thing to do when getting cmake dependency errors: sudo apt-get install ros-indigo-[whatever package you didn't have, with underscores replaced with dashes]
* Filter topics from ROS bags: rosbag filter manytopics.bag fewtopics.bag 'topic=="/topic1","/topic2","/topic3"'
* Bag to CSV/Text: rostopic echo -b file.bag -p /topic > filename.csv

**Issues**
* AF_INET issue: http://answers.ros.org/question/163556/how-to-solve-couldnt-find-an-af_inet-address-for-problem/ 
* “Error while crawling issue” for roscd: http://answers.ros.org/question/76896/permission-denied-gvfs/ 
* Extracting bag file data: http://answers.ros.org/question/9102/how-to-extract-data-from-bag/?answer=63877#post-id-63877
* "ERROR: the following packages/stacks could not have their rosdep keys resolved
to system dependencies" : https://github.com/mikepurvis/ros-install-osx/issues/9
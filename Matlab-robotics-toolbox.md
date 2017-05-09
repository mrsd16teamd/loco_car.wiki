A Mathworks representative came to CMU to give a tutorial on their Robotic Systems Toolbox, these are notes that we took there. We used some of these tools to publish test control sequences on the robot, record data for analysis in matlab, and run system identification tests. 

__MATLAB w/ ROS__

* Can run ROS master on MATLAB Windows/Mac without a VM
* Use rosrate(rate) in matlab to synchronize with ROS time.
* Access rosparam, tf_tree (can query latest , buffered transformations)
* Create a subscriber message -> accessing latest message without a blocking function
* CV toolbox has pointCloud object -> can retrieve pt cloud from ROS, toolbox contains many functions -> downsampling, de-noising, ground plane detection, find normals
* 3D point cloud registration and stitching example available -> pcshow()
* Can load rosbags-> rb = rosbag(‘$PATH\file.bag’);
* select() to choose which part of the bag to load
* load() to actually load it into memory.
* rb.availableTopics()
* Can filter bags by topics
* Plot timeseries on some times of data like IMU
* Simulink
* Can do PID control, state machine visualization and control
* Matlab robotics toolbox -> has function to wrap angles between -pi and pi!
* Simulink plant can have matlab functions inside
* Automagically generate ROS nodes - choose ros as hardware implementation 

**Unit testing in simulink**
* ‘Processor in the loop’ feature to validate simulation
* Can be tied to a requirement document for traceability.


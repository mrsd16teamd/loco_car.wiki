#Simple Kinematic Model	
* https://www.mathworks.com/matlabcentral/fileexchange/54852-simple-2d-kinematic-vehicle-steering-model-and-animation
* This is a simple bicycle model, assume constant speed, no wheel slip, does not consider CoG, inertia or friction
* Translate steering angle δ to heading angle ψ and terrain frame coordinates

#Dynamic Model
* https://github.com/mrsd16teamd/loco_simulation
* Modeled based on https://drive.google.com/drive/u/1/folders/0B_OMcWEb-tALVHlQTy1saU1zakU
* _original follows closely with the formulas in the paper, _accurate reversed the simplification made in the original model. _accurate is more reliable in terms of avoiding division by zero, should also be more accurate.
* The model is a close-loop state-space model. The states variables are [β, r, Ux]. β is the angle between Vcog and the heading of the vehicle. r is the yaw rate of the vehicle. Ux is the longitude component of the vehicle's velocity. The model also takes in some physical parameters such as friction coefficient, vehicle mass, cornering stiffness.
* At this point, the inputs to this model are throttle (force in Newton), and steering angle (in rad). Throttle force is only applied on the rear wheels. Note this is also a bicycle model, cornering stiffness, throttle forces should be twice the value of a single wheel.
* The animation function is ported in from the simple kinematics model.
* Concern about this model:
    * The vehicle will only lose speed when drifting, meaning it's not considering rolling friction, mechanical friction, air drag.

* To run the model:
    1. run setup.m to initialize parameters and initial state
    2. open _accurate.slx
    3. run model

#Pure Pursuit Controller
* https://www.mathworks.com/help/robotics/ug/pure-pursuit-controller.html
* Some MATLAB files to look at (enter these matlab commands in matlab console):
    * edit PathFollowingControllerExample
    * edit /Applications/MATLAB_R2016a.app/toolbox/robotics/robotalgs/+robotics/PurePursuit.m
* Inputs: path (set of coordinates), current pose
* Parameters: desired linear velocity, maximum angular velocity, lookahead distance
* Outputs: [v, omega] (linear and angular velocity)
This page is specific to our project. 

We collected this data via CAD, physical experiments, and simulation. If you are implementing model-based control or planning, we recommend that you rigorously perform similar tasks to get a good dynamics model of your robot. 

### Chassis Parameters

* Wheelbase (front to rear wheels) = 0.255m
* Wheel width = 0.175m 
* Mass = 2622g
* Front wheels to COM = 0.135m
* COM to rear wheels = 0.122m
* Kinetic friction coefficient: 0.36971310263 ~ 0.38917168698 
* Footprint = 0.3m x 0.43m
* Lidar scanning plane: 0.127m
* Robot height = 0.145m
* Rotational inertia about z-axis (origin at com): 
1/12 x 2.622kg x (0.255^2+0.175^2) = .020899525 [kg x m^2]
     * This value is probably larger than the actual value; this model assumes uniform mass distribution within this rectangular prism defined by the wheels, but most of the mass on the robot is concentrated in a smaller volume than that. Can improve estimate by making width, length smaller, or looking at CAD model.

### Chassis Parameters (New Platform)

* Wheelbase (front to rear wheels) = 0.257m
* Wheel width = 0.164m 
* Mass = 2350g
* Front wheels to COM = 0.1203m
* COM to rear wheels = 0.1367m
* friction coefficient (sliding): 0.4077
* friction coefficient (peak): 0.4819
* Rotational inertia (Yaw):
   * Uniform Box Estimate: 0.01677293 ~ 0.0180173
   * Experimental: 0.03589621 ~ 0.04654871
   * CAD: ~ 0.015

### ESC Parameters
**PWM signal - Real Velocity Relationship:** PWM = 20.08v + 1527.06

* Vmin = 0.3 m/s, Vmax = 2m/s (Tested Range)

* [ESC speed test results](https://drive.google.com/drive/u/0/folders/0B9h_z3zQcjADY3ZsSXYyNl9vZ1E)

Still need:

* Wheel friction coefficients 
* Side slip coefficient (or something like that? Cyrus can you confirm)
**How to get VESC working with ROS**

ROS drivers for the VESC are provided by the MIT RACECAR team.

https://github.com/mit-racecar/vesc

After cloning, you might need to install the ros serial package for it to compile.

`sudo apt-get install ros-indigo-serial`

Once installed, catkin_make

The vesc_driver package establishes a connection to the VESC via UART.


Be sure to check the default port in the launch file:
`roscd vesc_driver/launch`

Edit the vesc_driver_node.launch file.
Once done, do
`roslaunch vesc_driver vesc_driver_node.launch`

Now, do a `rostopic list` and you will be able to see several topics be published/listened on

> * /commands/motor/brake
> * /commands/motor/current
> * /commands/motor/duty_cycle
> * /commands/motor/position
> * /commands/motor/speed
> * /commands/servo/position
> * /sensors/core
> * /sensors/servo_position_command

Do a `rostopic echo /sensors/core` to view certain sensor information like:
> * state: 
> *   voltage_input: 12.0
> *   temperature_pcb: 28.7
> *   current_motor: -0.06
> *   current_input: 0.0
> *   speed: -193.0
> *   duty_cycle: -0.014
> *   charge_drawn: 18.0
> *   charge_regen: 0.0
> *   energy_drawn: 223.0
> *   energy_regen: 2.0
> *   displacement: -2077.0
> *   distance_traveled: 16301.0
> *   fault_code: 0
 
Next, we can publish on the /commands/motor/speed topic to execute RPM commands.
From the CLI, you can do:

`rostopic pub -r 20 /commands/motor/speed -- std_msgs/Float64  -200`

The syntax is `rostopic pub --args <topic> <msg type> <value>`

In this case, the -r 20 argument makes it publish at a constant rate of 20Hz, the -- after the topic is needed to specify that there are no further arguments so that it can parse negative values correctly.

This will cause the wheel to spin at -200 RPM, given that the VESC motor params have be set correctly with the BLDC_Tool.


**TODO: Odom from VESC**



When the unav_node start more topics are launched. These can be divided into:
* Generic topics
* Motor control topics
* Dynamic reconfigurator topics

# Generic Topics

This topics are used to know the system status and peripheral informations (example GPIO status)

**Publisher**
```bash
 * /<UNAV_PATH>/system     [orbus_interface/BoardTime]
 * /<UNAV_PATH>/peripheral [orbus_interface/Peripheral]
```
**Subscribers**
```bash
 * /<UNAV_PATH>/cmd_peripheral [orbus_interface/Peripheral]
```
## System information
The `/<UNAV_PATH>/system [orbus_interface/BoardTime]` show the information from the board. The time of execution for all standard routine inside the board:
* Idle
* ADC
* Serial parsing
* I2C

**This message is updated in the *diagnostic* frequency loop**

An example of a standard **system** message
```bash
header: 
  seq: 9318
  stamp: 
    secs: 1477136489
    nsecs: 109954610
  frame_id: ''
idle: 0
ADC: 64615
led: 2088
serial_parser: 28512
I2C: 0
```

## Peripherals
The `/<UNAV_PATH>/peripheral [orbus_interface/Peripheral]` and `/<UNAV_PATH>/cmd_peripheral [orbus_interface/Peripheral]` show and control the gpio and other peripheral inside the board.

**The *peripheral* message is updated in the *control* frequency loop**

There are written inside an array the status of all IO available inside the board.
* **0** for Low level voltage
* **1** for High level voltage

An example of a standard **Peripheral** message
```bash
header: 
  seq: 12
  stamp: 
    secs: 1477137031
    nsecs: 657112622
  frame_id: ''
gpio: [0, 0, 0, 0, 0, 0, 0, 0, 0]
```
# Motor control topics
The unav_node print the status of control for all motors. Inside all topics are collected the information from motor status example: position, velocity, torque, current, pwm. In the *status* topic are showed the the diagnostic motor information, example: type of control running, Watt ...

**For all *joints* are generated this topics:**
```bash
 * /<UNAV_PATH>/<JOINT_NAME>/status    [orbus_interface/MotorStatus]
 * /<UNAV_PATH>/<JOINT_NAME>/reference [orbus_interface/ControlStatus]
 * /<UNAV_PATH>/<JOINT_NAME>/control   [orbus_interface/ControlStatus]
 * /<UNAV_PATH>/<JOINT_NAME>/measure   [orbus_interface/ControlStatus]
```
## Status
The status message print the information of the motor, the type of control, Voltage in [V], Watt in [W] and the time of execution in [nS].

**This message is updated in the *diagnostic* frequency loop**

An example of status message is:
```bash
header: 
  seq: 15162
  stamp: 
    secs: 1477137657
    nsecs: 902507264
  frame_id: ''
state: Velocity control
voltage: 10.563
watt: 3.327
time_execution: 18336
temperature: 0.0
```
## Reference, control and measure
These topics show the information of the motor status, from reference inside the board, control and measure and  are updated this information:
* PWM in **+/- 100% of value** [+/-100%]
* Position in **radiant** [rad]
* Velocity in **radiant to second** [rad/s]
* Current in **Ampere** [A]
* Effort in **Newton to meter** [Nm]

**This message is updated in the *control* frequency loop**

```bash
header: 
  seq: 23
  stamp: 
    secs: 1477137945
    nsecs: 140295213
  frame_id: ''
pwm: -4.443359375
position: 0.0
velocity: 0.0
current: 1.753
effort: 0.0
```

# Dynamic reconfigurator

In Booth for all dynamic reconfigure this node build one *[dynamic_reconfigure/ConfigDescription]* and one *[dynamic_reconfigure/Config]* publisher.

This topics are required to updated update all paramaters with [Dynamic reconfigurator](http://wiki.ros.org/dynamic_reconfigure) interface.

**For all *joints* are generated this topics:**
```bash
 * /<UNAV_PATH>/<JOINT_NAME>/emergency/parameter_descriptions
 * /<UNAV_PATH>/<JOINT_NAME>/emergency/parameter_updates

 * /<UNAV_PATH>/<JOINT_NAME>/diagnostic/current/parameter_descriptions
 * /<UNAV_PATH>/<JOINT_NAME>/diagnostic/current/parameter_updates

 * /<UNAV_PATH>/<JOINT_NAME>/diagnostic/temperature/parameter_descriptions
 * /<UNAV_PATH>/<JOINT_NAME>/diagnostic/temperature/parameter_updates

 * /<UNAV_PATH>/<JOINT_NAME>/pid/velocity/parameter_descriptions
 * /<UNAV_PATH>/<JOINT_NAME>/pid/velocity/parameter_updates

 * /<UNAV_PATH>/<JOINT_NAME>/pid/current/parameter_descriptions
 * /<UNAV_PATH>/<JOINT_NAME>/pid/current/parameter_updates

 * /<UNAV_PATH>/<JOINT_NAME>/parameter_descriptions
 * /<UNAV_PATH>/<JOINT_NAME>/parameter_updates

 * /<UNAV_PATH>/<JOINT_NAME>/encoder/parameter_descriptions
 * /<UNAV_PATH>/<JOINT_NAME>/encoder/parameter_updates

 * /<UNAV_PATH>/<JOINT_NAME>/bridge/parameter_descriptions 
 * /<UNAV_PATH>/<JOINT_NAME>/bridge/parameter_updates

 * /<UNAV_PATH>/<JOINT_NAME>/limits/parameter_descriptions
 * /<UNAV_PATH>/<JOINT_NAME>/limits/parameter_updates
```
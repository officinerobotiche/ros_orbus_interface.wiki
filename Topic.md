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

# Motor control topics

**For all *joints* are generated this topics:**
```bash
 * /<UNAV_PATH>/<JOINT_NAME>/status    [orbus_interface/MotorStatus]
 * /<UNAV_PATH>/<JOINT_NAME>/reference [orbus_interface/ControlStatus]
 * /<UNAV_PATH>/<JOINT_NAME>/control   [orbus_interface/ControlStatus]
 * /<UNAV_PATH>/<JOINT_NAME>/measure   [orbus_interface/ControlStatus]
```

## Status

## Reference, control and measure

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
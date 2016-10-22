When the unav_node start more topics are launched. These can be divided into:
* Generic topics
* Motor control topics
* Dynamic reconfigurator topics

## Generic Topics

```bash
 * /unav/system [orbus_interface/BoardTime] 1 publisher
 * /unav/peripheral [orbus_interface/Peripheral] 1 publisher
```
```bash
 * /unav/cmd_peripheral [orbus_interface/Peripheral] 1 subscriber
```

## Motor control Topics

```bash
 * /unav/right_joint/reference [orbus_interface/ControlStatus] 1 publisher
 * /unav/right_joint/control [orbus_interface/ControlStatus] 1 publisher
 * /unav/right_joint/measure [orbus_interface/ControlStatus] 1 publisher
```

```bash
 * /unav/right_joint/status [orbus_interface/MotorStatus] 1 publisher
```

## Dynamic reconfigurator

In Booth for all dynamic reconfigure this node build one *[dynamic_reconfigure/ConfigDescription]* and one *[dynamic_reconfigure/Config]* publisher.

This topics are required to updated update all paramaters with [Dynamic reconfigurator](http://wiki.ros.org/dynamic_reconfigure) interface.

**For all *joint* are generated this topics**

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
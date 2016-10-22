When the unav_node start more topics are launched. These can be divided into:
* Generic topics
* Motor control topics
* Dynamic reconfigurator topics

## Generic Topics

**Publisher**
```bash
 * /<UNAV_PATH>/system     [orbus_interface/BoardTime]
 * /<UNAV_PATH>/peripheral [orbus_interface/Peripheral]
```
**Subscribers**
```bash
 * /<UNAV_PATH>/cmd_peripheral [orbus_interface/Peripheral]
```

## Motor control Topics

```bash
 * /<UNAV_PATH>/<JOINT_NAME>/status [orbus_interface/MotorStatus] 1 publisher
```

```bash
 * /<UNAV_PATH>/<JOINT_NAME>/reference [orbus_interface/ControlStatus] 1 publisher
 * /<UNAV_PATH>/<JOINT_NAME>/control [orbus_interface/ControlStatus] 1 publisher
 * /<UNAV_PATH>/<JOINT_NAME>/measure [orbus_interface/ControlStatus] 1 publisher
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
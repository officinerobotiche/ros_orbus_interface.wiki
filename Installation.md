1) clone the "ros_orbus_interface" package into the catkin source directory
```bash
cd ~/catkin_ws/src
git clone https://github.com/officinerobotiche/ros_orbus_interface.git
```
2) clone the uNav serial communication library "[or_bus_c.X](https://github.com/officinerobotiche/or_bus_c.X)"
```bash
cd ros_orbus_interface
git clone https://github.com/officinerobotiche/or_bus_c.X
```
3) go back to the catkin root directory and compile the project
```bash
cd ~/catkin_ws
catkin_make
```
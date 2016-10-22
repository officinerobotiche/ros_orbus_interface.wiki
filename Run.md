In your first run I suggest to run only the rosnode after launched the **roscore**
```bash
rosrun orbus_interface unav_node
```
In your shell you can read:
``` bash
[ INFO] [1477133594.260678840]: -------------------------------------
[ INFO] [1477133594.260817477]: ------------- UNAV_NODE -------------
[ INFO] [1477133594.264446389]: Control:1Hz - Diagnostic:1Hz
[ INFO] [1477133594.269668508]: Open Serial /dev/ttyUSB0:115200
[ WARN] [1477133594.321607961]: No joint list!
[ WARN] [1477133594.329497816]: Default number selected for Motor: joint_0 is 0
[ INFO] [1477133594.336873377]: Motor[0] name: joint_0
[ WARN] [1477133594.572601880]: Default number selected for Motor: joint_1 is 1
[ INFO] [1477133594.573075925]: Motor[1] name: joint_1
[ INFO] [1477133594.766836759]: Name board: uNAV - v0.6
[ERROR] [1477133594.769571610]: Could not find parameter /robot_description on parameter server
[ERROR] [1477133594.769664815]: Failed to parse urdf file
[ WARN] [1477133594.773860885]: LOAD [joint_0] with DEFAULT limit = |5| rad/s & |2| Nm
[ WARN] [1477133594.796289652]: LOAD [joint_1] with DEFAULT limit = |5| rad/s & |2| Nm
[ INFO] [1477133594.845326652]: Started /unav_interface
```


## ROS rqt
Open another shell and run
```bash
rqt
```
and open the 
You will be see a window with this look like


## ROS param
In another shell dump all variable
```bash
rosparam get /unav_interface
```

## ROS topic

## ROS service
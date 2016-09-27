In your first run I suggest to run only the rosnode after launched the **roscore**
```bash
rosrun orbus_interface unav_node
```
In your shell you can read:
``` bash
[ INFO] [1475010816.201430203]: Connected to master at [localhost:11311]
[ INFO] [1475010816.204065937]: Open Serial /dev/ttyUSB0:115200
[ INFO] [1475010816.204606791]: Serial Port correctly initialized: /dev/ttyUSB0
[ INFO] [1475010816.204625349]: Serial port ready
[ WARN] [1475010816.206202297]: /robot_description NOT found!
[ INFO] [1475010816.390875140]: Name: unav
[ INFO] [1475010816.455941738]: Register Control interfaces
[ INFO] [1475010816.456045822]: Hardware interface: motor_0
[ WARN] [1475010816.456087063]: Setup limits, URDF NOT available
[ WARN] [1475010816.456909782]: Setup limits, PARAM NOT available
[ INFO] [1475010816.456943475]: Load motor_0 with limit = |5| rad/s
[ INFO] [1475010816.456964330]: Hardware interface: motor_1
[ WARN] [1475010816.456983134]: Setup limits, URDF NOT available
[ WARN] [1475010816.457427661]: Setup limits, PARAM NOT available
[ INFO] [1475010816.457450126]: Load motor_1 with limit = |5| rad/s
[ INFO] [1475010816.457472229]: Send all Constraint configuration
[ INFO] [1475010816.488849981]: Started /unav_interface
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
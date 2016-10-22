When the unav_node start, more service are availables. These can be divided into:
* Generic services
* Motor control services
* Dynamic reconfigurator services

# Generic services
With these services you can reconfigure the input/output of the *gpio* or read information about the board.
```bash
/<UNAV_PATH>/system
/<UNAV_PATH>/gpio
```
##System
The list of command availables when you launch the system service.

To run run the help write in the bash: `rosservice call /<UNAV_PATH>/system help`.
```bash
List of commands availables: 
* info  - information about this board 
* reset - uNAV board software reset
* help  - this help.
```
If you run **info** you can read a message with this look:
```bash
Name board: uNAV
Board type: Motor Control
Author: Officine Robotiche
Version: v0.6
Build: Oct 22 2016 12:13:17
```
And if you run **reset** the board will be resetted.
## GPIO
From this service you can reconfigure the Input/Output of the GPIO inside the unav. In the service request you must write the type of the port:
* **0** for OUTPUT level
* **1** for INPUT level

To run run the help write in the bash: `rosservice call /<UNAV_PATH>/gpio []`.
```bash
information: 
Usage: [X,X,...,X]
PORT is the input value for your port
0 for OUTPUT level
1 for INPUT level
Example: [1,0,1,1,1]
```

# Motor control services
**WILL BE IMPLEMENTED**

With this service you can update the joints loaded in the unav interface or launch again the robot_description loader.
```bash
/<UNAV_PATH>/board
```

To run run the help write in the bash: `rosservice call /<UNAV_PATH>/board help`.
```bash
List of commands availabes: 
* help  - this help.
```

# Dynamic reconfigurator
For all dynamic reconfigure used in the unav board generated this services. **This services are repeated for all joints**

```bash
/<UNAV_PATH>/<JOINT_NAME>/emergency/set_parameters
/<UNAV_PATH>/<JOINT_NAME>/diagnostic/current/set_parameters
/<UNAV_PATH>/<JOINT_NAME>/diagnostic/temperature/set_parameters
/<UNAV_PATH>/<JOINT_NAME>/pid/velocity/set_parameters
/<UNAV_PATH>/<JOINT_NAME>/pid/current/set_parameters
/<UNAV_PATH>/<JOINT_NAME>/set_parameters
/<UNAV_PATH>/<JOINT_NAME>/encoder/set_parameters
/<UNAV_PATH>/<JOINT_NAME>/bridge/set_parameters
/<UNAV_PATH>/<JOINT_NAME>/limits/set_parameters
```
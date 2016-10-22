When the unav_node start more params are initalized. These can be divided into:
* Node params
* Generics params
* Motor control params

# Node params
Form this params you can selected the information about name of the serial port or the baud rate. These params are invisibile with this default configuration `/dev/ttyUSB0:115200`. If you want change this configuration you can add in your rosparam list these lines, example:
```bash
/<UNAV_PATH>/serial_port: /dev/ttyUSB0
/<UNAV_PATH>/serial_rate: 115200
```
If you want change the frequency of the control or diagnostic loop you can add in your ros param list:
```bash
/<UNAV_PATH>/control_frequency: 50.0
/<UNAV_PATH>/diagnostic_frequency: 5.0
```
If the configuration is well written you can read the new configuration when the node start:

`[ INFO] [1477140927.696952784]: Control:50Hz - Diagnostic:5Hz`

# Generics params



# Motor control params

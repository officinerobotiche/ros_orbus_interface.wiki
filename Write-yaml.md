In another shell dump all variable
```bash
rosparam get /unav_interface
```
and dump all variables:
```bash
rosparam dump unav.yaml /unav_interface
```
now you can read a file with this structure:
```
joint: [joint_0, joint_1]
joint_0:
  Store_in_EEPROM: false
  bridge: {PWM_dead_zone: 0.0, PWM_frequency: 1, Store_in_EEPROM: false, current_gain: 1.0,
    current_offset: 0.0, h_bridge_enable: 0, restore_defaults: false, volt_gain: 1.0,
    volt_offset: 1.0}
  diagnostic:
    current: {Store_in_EEPROM: false, autorestore: 0, critical: 0.0, restore_defaults: false,
      timeout: 100, warning: 0.0}
    temperature: {Store_in_EEPROM: false, autorestore: 0, critical: 0.0, restore_defaults: false,
      timeout: 100, warning: 0.0}
  emergency: {Bridge_off: 2.0, Slope_time: 1.0, Store_in_EEPROM: false, Timeout: 100,
    restore_defaults: false}
  encoder: {CPR: 1, Store_in_EEPROM: false, channels: 2, position: 1, restore_defaults: false,
    z_index: 0}
  limits: {PWM: 100.0, Store_in_EEPROM: false, current: 2147483.647, effort: 2.0,
    position: 6.28, restore_defaults: false, velocity: 5.0}
  number: 0
  pid:
    current: {Enable: false, Frequency: 1, Kaw: 0.0, Kd: 0.0, Ki: 0.0, Kp: 0.0, Store_in_EEPROM: false,
      restore_defaults: false}
    velocity: {Enable: false, Frequency: 1, Kaw: 0.0, Kd: 0.0, Ki: 0.0, Kp: 0.0, Store_in_EEPROM: false,
      restore_defaults: false}
  ratio: 1.0
  restore_defaults: false
  rotation: 1
joint_1:
  Store_in_EEPROM: false
  bridge: {PWM_dead_zone: 0.0, PWM_frequency: 1, Store_in_EEPROM: false, current_gain: 1.0,
    current_offset: 0.0, h_bridge_enable: 0, restore_defaults: false, volt_gain: 1.0,
    volt_offset: 1.0}
  diagnostic:
    current: {Store_in_EEPROM: false, autorestore: 0, critical: 0.0, restore_defaults: false,
      timeout: 100, warning: 0.0}
    temperature: {Store_in_EEPROM: false, autorestore: 0, critical: 0.0, restore_defaults: false,
      timeout: 100, warning: 0.0}
  emergency: {Bridge_off: 2.0, Slope_time: 1.0, Store_in_EEPROM: false, Timeout: 100,
    restore_defaults: false}
  encoder: {CPR: 1, Store_in_EEPROM: false, channels: 2, position: 1, restore_defaults: false,
    z_index: 0}
  limits: {PWM: 100.0, Store_in_EEPROM: false, current: 2147483.647, effort: 2.0,
    position: 6.28, restore_defaults: false, velocity: 5.0}
  number: 1
  pid:
    current: {Enable: false, Frequency: 1, Kaw: 0.0, Kd: 0.0, Ki: 0.0, Kp: 0.0, Store_in_EEPROM: false,
      restore_defaults: false}
    velocity: {Enable: false, Frequency: 1, Kaw: 0.0, Kd: 0.0, Ki: 0.0, Kp: 0.0, Store_in_EEPROM: false,
      restore_defaults: false}
  ratio: 1.0
  restore_defaults: false
  rotation: 1
```
In this file are stored different futile variables, **if you want** you can delete all fields with name
* Store_in_EEPROM: false
* restore_defaults: false

your cleaned configuration file will be the same look:
```
joint: [joint_0, joint_1]

joint_0:
  number: 0
  ratio: 1.0
  rotation: 1
  bridge: {PWM_dead_zone: 0.0, PWM_frequency: 1, h_bridge_enable: 0, 
    current_gain: 1.0, current_offset: 0.0, 
    volt_gain: 1.0, volt_offset: 1.0}
  diagnostic:
    current: {warning: 0.0, critical: 0.0, timeout: 100, autorestore: 0}
    temperature: {warning: 0.0, critical: 0.0, timeout: 100, autorestore: 0}
  emergency: {Bridge_off: 2.0, Slope_time: 1.0, Timeout: 100}
  encoder: {CPR: 1, channels: 2, position: 1, z_index: 0}
  limits: {position: 6.28, velocity: 5.0, effort: 2.0, 
    current: 2147483.647, PWM: 100.0}
  pid:
    current: {Enable: false, Frequency: 1, Kaw: 0.0, Kp: 0.0, Ki: 0.0, Kd: 0.0}
    velocity: {Enable: false, Frequency: 1, Kaw: 0.0, Kp: 0.0, Ki: 0.0, Kd: 0.0}

joint_1:
  number: 1
  ratio: 1.0
  rotation: 1
  bridge: {PWM_dead_zone: 0.0, PWM_frequency: 1, h_bridge_enable: 0, 
    current_gain: 1.0, current_offset: 0.0, 
    volt_gain: 1.0, volt_offset: 1.0}
  diagnostic:
    current: {warning: 0.0, critical: 0.0, timeout: 100, autorestore: 0}
    temperature: {warning: 0.0, critical: 0.0, timeout: 100, autorestore: 0}
  emergency: {Bridge_off: 2.0, Slope_time: 1.0, Timeout: 100}
  encoder: {CPR: 1, channels: 2, position: 1, z_index: 0}
  limits: {position: 6.28, velocity: 5.0, effort: 2.0,
    current: 2147483.647, PWM: 100.0}
  pid:
    current: {Enable: false, Frequency: 1, Kaw: 0.0, Kp: 0.0, Ki: 0.0, Kd: 0.0}
    velocity: {Enable: false, Frequency: 1, Kaw: 0.0, Kp: 0.0, Ki: 0.0, Kd: 0.0}
```
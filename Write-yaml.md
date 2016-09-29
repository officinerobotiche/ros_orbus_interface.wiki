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
motor_0:
  name_joint: motor_0
  Store_in_EEPROM: false
  bridge: {PWM_dead_zone: 0.0, PWM_frequency: 1, Store_in_EEPROM: false, current_gain: 1.0,
    current_offset: 0.0, h_bridge_enable: 0, restore_defaults: false, volt_gain: 1.0,
    volt_offset: 1.0}
  diagnostic:
    current: {critical: 0.0, restore_defaults: false, warning: 0.0}
    temperature: {critical: 0.0, restore_defaults: false, warning: 0.0}
  emergency: {Bridge_off: 2.0, Slope_time: 1.0, Store_in_EEPROM: false, Timeout: 100,
    restore_defaults: false}
  encoder: {CPR: 1, Store_in_EEPROM: false, channels: 2, position: 1, restore_defaults: false,
    z_index: 0}
  pid:
    current: {Enable: false, Frequency: 1, Kd: 0.0, Ki: 0.0, Kp: 0.0, Store_in_EEPROM: false,
      restore_defaults: false}
    velocity: {Enable: false, Frequency: 1, Kd: 0.0, Ki: 0.0, Kp: 0.0, Store_in_EEPROM: false,
      restore_defaults: false}
  ratio: 1.0
  restore_defaults: false
  rotation: 1
motor_1:
  name_joint: motor_1
  Store_in_EEPROM: false
  bridge: {PWM_dead_zone: 0.0, PWM_frequency: 1, Store_in_EEPROM: false, current_gain: 1.0,
    current_offset: 0.0, h_bridge_enable: 0, restore_defaults: false, volt_gain: 1.0,
    volt_offset: 1.0}
  diagnostic:
    current: {critical: 0.0, restore_defaults: false, warning: 0.0}
    temperature: {critical: 0.0, restore_defaults: false, warning: 0.0}
  emergency: {Bridge_off: 2.0, Slope_time: 1.0, Store_in_EEPROM: false, Timeout: 100,
    restore_defaults: false}
  encoder: {CPR: 1, Store_in_EEPROM: false, channels: 2, position: 1, restore_defaults: false,
    z_index: 0}
  pid:
    current: {Enable: false, Frequency: 1, Kd: 0.0, Ki: 0.0, Kp: 0.0, Store_in_EEPROM: false,
      restore_defaults: false}
    velocity: {Enable: false, Frequency: 1, Kd: 0.0, Ki: 0.0, Kp: 0.0, Store_in_EEPROM: false,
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
motor_0:
  name_joint: motor_0
  bridge: {PWM_dead_zone: 0.0, PWM_frequency: 1, current_gain: 1.0,
     current_offset: 0.0, h_bridge_enable: 0, volt_gain: 1.0, 
     volt_offset: 1.0}
  diagnostic:
    current: {critical: 0.0, warning: 0.0}
    temperature: {critical: 0.0, warning: 0.0}
  emergency: {Bridge_off: 2.0, Slope_time: 1.0, Timeout: 100}
  encoder: {CPR: 1, channels: 2, position: 1, z_index: 0}
  pid:
    current: {Enable: false, Frequency: 1, Kd: 0.0, Ki: 0.0, Kp: 0.0}
    velocity: {Enable: false, Frequency: 1, Kd: 0.0, Ki: 0.0, Kp: 0.0}
  ratio: 1.0
  rotation: 1
motor_1:
  name_joint: motor_1
  bridge: {PWM_dead_zone: 0.0, PWM_frequency: 1, current_gain: 1.0,
     current_offset: 0.0, h_bridge_enable: 0, volt_gain: 1.0, 
     volt_offset: 1.0}
  diagnostic:
    current: {critical: 0.0, warning: 0.0}
    temperature: {critical: 0.0, warning: 0.0}
  emergency: {Bridge_off: 2.0, Slope_time: 1.0, Timeout: 100}
  encoder: {CPR: 1, channels: 2, position: 1, z_index: 0}
  pid:
    current: {Enable: false, Frequency: 1, Kd: 0.0, Ki: 0.0, Kp: 0.0}
    velocity: {Enable: false, Frequency: 1, Kd: 0.0, Ki: 0.0, Kp: 0.0}
  ratio: 1.0
  rotation: 1
```
This is an example launch file for your orbus_device. Detailed information are available in [example_robot](https://github.com/officinerobotiche/example_robot.git)

```xml
<launch>
    <!-- Your script with your URDF file -->
    <!-- Follow the guide or try with https://github.com/officinerobotiche/example_robot.git file -->
    <param name="robot_description" file="$(find example_robot)/urdf/myrobot.urdf"/>

    <!-- ORBus hardware driver -->
    <node pkg="orbus_interface" type="unav_node" name="unav" output="screen">
        <!-- You can write the definition about the serial port configuration -->
        <!-- and the controller and diagnostic frequency. -->
        <rosparam subst_value="true">
            serial_port: /dev/ttyUSB0
            serial_rate: 115200
            control_frequency: 10.0
            diagnostic_frequency: 1.0
        </rosparam>
        <!-- Add your personal definition when the unav_node start -->
        <rosparam command="load" file="$(find example_robot)/config/unav.yaml" />
    </node>

    <!-- Differential controller parameters and basic localization -->
    <rosparam command="load" file="$(find example_robot)/config/control.yaml" />
    
    <!-- Run the controller available in the uNav -->
    <!-- Follow the demo in https://github.com/officinerobotiche/example_robot.git -->
    <node name="base_controller_spawner" pkg="controller_manager" type="spawner" 
            args="unav_joint_publisher unav_velocity_controller --shutdown-timeout 3"/>
    
    <!-- Diagnostic Aggregator -->
    <!-- Follow the demo in https://github.com/officinerobotiche/example_robot.git -->
    <node pkg="diagnostic_aggregator" type="aggregator_node" name="diagnostic_aggregator">
        <rosparam command="load" file="$(find example_robot)/config/diagnostics.yaml"/>
    </node>
</launch>
```
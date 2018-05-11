Now you are ready to go. Connect your sensor to your PC and make sure which port is assigned to it.  
Then set the value of device parameter inside the dmu11.launch file to the name of the port assigned to your sensor:  
    
    <param name="device" default="/dev/ttyUSB0"/>

Now just run this command:
  
    $ roslaunch dmu_ros dmu11.launch

Sensor data is published at a rate of 200Hz on the /imu/data_raw topic as sensor_msgs/Imu message.
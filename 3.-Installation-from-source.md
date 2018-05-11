The package we have developed, contains the driver of DMU11, and a launch file which visualizes readings coming from the sensor.
This package is built on Ubuntu 16.04.1 LTS x64 running ROS Kinetic.
To install, clone the repository into catkin workspace.  

    $  cd ~/catkin_ws/src  
    $  git clone https://gitlab.com/leo-cogito/dmu11_ros  

After copying source files into src directory, you build it from root directory as follows:

    $ cd ~/catkin_ws
    $ catkin_make

After building, you source the setup.bash:

    $ source ./devel/setup.bash

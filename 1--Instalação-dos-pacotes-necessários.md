### REMOVENDO PACOTES BÁSICOS

`$ sudo apt-get remove ros-``*`

`$ sudo apt-get remove gazebo*`

`$ rm -rf ~/catkin_ws`

### INSTALAR ANTES
`$ sudo apt-get  install libgeographic-dev`

`$ sudo sudapt-get  install libgeographic-dev`

`$ git clone https://github.com/catkin/catkin_tools.git`

`$ cd catkin_tools/`

`$ pip install -r requirements.txt --upgrade`

`$ cd ..`

### INSTALAR PIP 
`$ sudo apt-get update && sudo apt-get -y upgrade`

`$ sudo apt-get install python-pip`

`$ pip -V`

`$ sudo apt-get install autoconf`

###  INSTALAR AS FERRAMENTAS DO CATKIN-TOOLS
`$ sudo pip install -U catkin_tools`

`$ sudo apt-get install python-catkin-tools`

`$ sudo pip install -U catkin_tools`

`$ cd catkin_tools/`

`$ pip install -r requirements.txt --upgrade`

`$ sudo python setup.py install --record install_manifest.txt`

`$ sudo python setup.py develop`

`$ sudo python setup.py develop -u`

`$ cd ..`

### ADICIONAR O ROS AOS PACOTES DEBIAN(UBUNTO16.04)
`$ sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu ``lsb_release -sc`` main" > /etc/apt/sources.list.d/ros-latest.list'`

`$ wget http://packages.ros.org/ros.key -O - | sudo apt-key add -`

`$ sudo apt-get update`

`$ sudo apt-get install ros-kinetic-desktop-full ros-kinetic-joy ros-kinetic-octomap-ros ros-kinetic-mavlink python-wstool python-catkin-tools protobuf-compiler libgoogle-glog-dev ros-kinetic-control-toolbox`

`$ sudo rosdep init`

`$ rosdep update`

`$ source /opt/ros/kinetic/setup.bash`

-------------- INICIALIZANDO WORKSPACE -----------------
$ mkdir -p ~/catkin_ws/src
$ cd ~/catkin_ws/src
$ catkin_init_workspace # initialize your catkin workspace
$ wstool init
$ wget https://raw.githubusercontent.com/ethz-asl/rotors_simulator/master/rotors_hil.rosinstall
$ wstool merge rotors_hil.rosinstall
$ wstool update
------------------

$ cd ~/catkin_ws/src
$ git clone -b master https://github.com/ethz-asl/glog_catkin.git
$ git clone -b master https://github.com/catkin/catkin_simple.git
$ git clone https://github.com/ethz-asl/mav_comm.git
$ git clone https://github.com/ethz-asl/rotors_simulator.git
$ git clone https://github.com/ros-geographic-info/geographic_info.git
$ git clone https://github.com/ros-geographic-info/unique_identifier.git
$ python2.7 -m pip install future
$ ~/cd catkin_ws
$ catkin build mavros --cmake-args -DCMAKE_BUILD_TYPE=Release -DMAVLINK_DIALECT=ASLUAV
$ catkin build
---------------------------------------------

YOU GO TO THIS DIR IF HIL_INTERFACE FAIL
cd ~/catkin_ws/src/rotors_simulator/rotors_hil_interface/include/rotors_hil_interface
gedit hil_interface.h
  Just after
  #include <mav_msgs/Actuators.h>
  #include <mav_msgs/default_topics.h>
  #include <mavros_msgs/HilControls.h>
  #include <mavros_msgs/mavlink_convert.h>

  PASTE
  #ifndef MAVLINK_H
   typedef mavlink::mavlink_message_t mavlink_message_t;
   #include <mavlink/v2.0/common/mavlink.h>
  #endif
MIGHT BUILD NOW
IF WORKS:
$ echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
$ source ~/.bashrc

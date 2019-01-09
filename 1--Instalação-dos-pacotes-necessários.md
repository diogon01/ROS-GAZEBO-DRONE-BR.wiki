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

### INSTALAR PIP Future
`$ sudo apt-get update && sudo apt-get -y upgrade`

`$ sudo apt-get install python-pip`

`$ pip -V`

`$ sudo apt-get install autoconf`

`$ python2.7 -m pip install future`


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

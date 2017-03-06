Following are the steps to install [Gazebo 7](http://gazebosim.org/) with ROS Indigo in Ubuntu 14.04LTS:

1. Gazebo 2.0 comes pre- installed with ROS Indigo, so we first need to remove all existing files:

`sudo apt-get purge gazebo*`

2. Add repository to your source list:

`sudo sh -c 'echo "deb http://packages.osrfoundation.org/gazebo/ubuntu-stable lsb_release -cs main" > /etc/apt/sources.list.d/gazebo-stable.list'`

`wget http://packages.osrfoundation.org/gazebo.key -O - | sudo apt-key add -`

3. Update the binaries:

`sudo apt-get update`

4. Install Gazebo7 with its ROS packages using:
 
`sudo apt-get install ros-$ROS_DISTRO-gazebo7-ros-pkgs`

5. After above installation is complete, run the [`setup.sh`](https://github.com/AUV-IITK/auv/blob/master/utils/setup.sh) script two times (first normally and then with `sudo`). After that execute the [`build.sh`](https://github.com/AUV-IITK/auv/blob/master/utils/build.sh) script.
First of all remove all the versions of gazebo.
`sudo apt-get purge gazebo*`

Then add repository:

`sudo sh -c 'echo "deb http://packages.osrfoundation.org/gazebo/ubuntu-stable > lsb_release -cs>  main" > /etc/apt/sources.list.d/gazebo-stable.list'`

`wget http://packages.osrfoundation.org/gazebo.key -O - | sudo apt-key add -`

Then update

`sudo apt-get update`

Then install gazebo7 with ros packages using `sudo apt-get install ros-$ROS_DISTRO-gazebo7-ros-pkgs`

After installing gazebo follow the steps given at the end of the setup.sh script and finally run build script.
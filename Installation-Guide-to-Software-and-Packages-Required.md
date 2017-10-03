A useful installation, by one of our developers ([Mayank Mittal](https://github.com/Mayankm96)), to setup your ubuntu is available [here](https://github.com/Mayankm96/setup-ubuntu). It might come in handy! 

#### List of software we use frequently are as follows:

The list below has been updated as per the code version in December 2016. 

1. [Ubuntu 14.04 LTS](http://releases.ubuntu.com/14.04/) (Other versions might not support *)
2. [Git](https://help.ubuntu.com/lts/serverguide/git.html)
3. [Sublime text 3](https://www.sublimetext.com/3) (Any other editor like [vim](http://www.vim.org/) can also be used, but this seems to fit the best)
4. [ROS Indigo](http://wiki.ros.org/indigo) (In full desktop version, Gazebo 2 gets installed so uninstall that package after the complete installation *)
5. [OpenCV 2.4.3](http://docs.opencv.org/2.4/doc/tutorials/introduction/linux_install/linux_install.html)
6. [Arduino](https://www.arduino.cc/en/Guide/Linux) (won't work if you install from ubuntu store)
7. [Gazebo 7 with ROS Indigo](https://github.com/AUV-IITK/AUVWiki/wiki/Installing-gazebo)

#### List of ROS Packages required:
1. [rosserial arduino](https://github.com/AUV-IITK/AUVWiki/wiki/Setting-up-rosserial_arduino) 
2. [rosserial](http://wiki.ros.org/rosserial) python 

After above installation is complete, run the [`setup.sh`](https://github.com/AUV-IITK/auv/blob/master/utils/setup.sh) script two times (first normally and then with `sudo`). After that execute the [`build.sh`](https://github.com/AUV-IITK/auv/blob/master/utils/build.sh) script.




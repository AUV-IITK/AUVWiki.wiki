__NOTE:__ This page is now depracted. Kindly check the other documentations present.

The following are the steps required to setup the microprocessor: Odroid XU4 or Intel NUC for mobile systems

## get internet
Add proxy to apt so that you can install other things
```
Acquire::http::proxy "http://user:password@nknproxy.iitk.ac.in:3128";
Acquire::https::proxy "https://user:password@nknproxy.iitk.ac.in:3128";
```
## install os
for xu4 burn img to sd card / emmc card
[instruction](http://odroid.com/dokuwiki/doku.php?id=en:odroid_flashing_tools)
for nuc installation is similar to laptop. Boot from a live usb to install os.  
You can use `sudo tasksel` to choose between desktop environments and easily switch between lubuntu, kubuntu, gnome, lxde.

## add user
`addusr odroid`
add to sudoes https://www.digitalocean.com/community/tutorials/how-to-create-a-sudo-user-on-ubuntu-quickstart

## setup openssh server and gui

1sudo apt-get install openssh-server`
`sudo apt-get install lubuntu-desktop`
or run `sudo tasksel` and select options for servers and lubuntu.

## install ros and opencv

For ROS follow instruction on website.
For openCV use `sudo apt-get install libopencv-dev`

## install other important softwares

avahi daemon for ease in ssh  
git, vim, wifi module drivers.

## configure first time config of git, ros

## setup workspace
clone auv repo and run `setup.sh` script
followed by `build.sh` in utils folder.

## install useful servers
ftp https://help.ubuntu.com/lts/serverguide/ftp-server.html,  
vnc server https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-vnc-on-ubuntu-14-04

## install arduino ide
`sudo apt-get install arduino`
Also add user to dialout group and install ros_serial_arduino
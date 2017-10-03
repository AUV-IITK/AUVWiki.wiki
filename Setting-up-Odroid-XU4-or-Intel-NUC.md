__NOTE:__ This page is now deprecated. Kindly check the other documentations present.

The following are the steps required to setup the microprocessor: [Odroid XU4](http://www.hardkernel.com/main/products/prdt_info.php?g_code=G143452239825) or [Intel NUC](https://www.intel.com/content/www/us/en/products/boards-kits/nuc.html) for mobile systems

## Get Internet
Add proxy to `apt` so that you can install other things
```
Acquire::http::proxy "http://user:password@nknproxy.iitk.ac.in:3128";
Acquire::https::proxy "https://user:password@nknproxy.iitk.ac.in:3128";
```
## Install OS

* For Odroid XU4 burn the img to a sd/emmc card. The instructions are available [here](http://odroid.com/dokuwiki/doku.php?id=en:odroid_flashing_tools)
* In Intel NUC, the installation is similar to that for a laptop. Boot from a live USB to install the OS.
  
_NOTE:__ You can use `sudo tasksel` to choose between desktop environments and easily switch between `lubuntu`, `kubuntu`, `gnome`, and `lxde`.

## Add User
Add a sudi user as per the instructions [here](https://www.digitalocean.com/community/tutorials/how-to-create-a-sudo-user-on-ubuntu-quickstart)
```
addusr odroid
```
## Setup openssh server and GUI
* Method I
```
sudo apt-get install openssh-server
sudo apt-get install lubuntu-desktop
```
* Method 2: Run `sudo tasksel` and select options for servers and lubuntu.

## Install ROS and Opencv

Look at the setup script available [here](https://github.com/Mayankm96/setup-ubuntu)

## Install other important Softwares

* [avahi daemon](https://www.systutorials.com/docs/linux/man/8-avahi-daemon/) for ease in ssh  
* Useful tools and drivers: git, vim, wifi module drivers.

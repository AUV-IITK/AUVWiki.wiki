# Quick starter guide for rosserial_arduino

## Install Arduino IDE: 

    sudo apt-get install arduino

## Install ros packages:

    sudo apt-get install ros-indigo-rosserial-arduino
    sudo apt-get install ros-indigo-rosserial

## Install ros_lib into the Arduino Environment:

In the steps below, sketchbook is the directory where the Linux Arduino environment saves your sketches. Typically this is a directory called sketchbook in your home directory.

<b>Note</b>: you have to delete libraries/ros_lib in order to regenerate as its existence causes an error.

    cd <sketchbook>/libraries
    rm -rf ros_lib
    rosrun rosserial_arduino make_libraries.py .

You can ignore the warning if you encounter it 
`*** Warning, failed to generate libraries for the following packages: ***
    urdf_tutorial (missing dependency)`
 
## Finishing Up

After install you should see ros_lib in the arduino IDE:

![ros_lib_arduino](http://wiki.ros.org/rosserial_arduino/Tutorials/Arduino%20IDE%20Setup?action=AttachFile&do=get&target=arduino_ide_examples_screenshot.png)

## Usage

[Official Tutorials](http://wiki.ros.org/rosserial_arduino/Tutorials)
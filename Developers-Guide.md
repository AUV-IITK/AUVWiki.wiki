# Code style
* _Cpp_ follow ROS [Cpp Style Guide](http://wiki.ros.org/CppStyleGuide) rigorously.  
* _CMake_ follow Caktin [CMake Style Guide](http://docs.ros.org/jade/api/catkin/html/user_guide/standards.html).  
* _Python_ code should follow [pep8](http://www.python.org/dev/peps/pep-0008/). Please see [ROS PyStyleGuide](http://wiki.ros.org/PyStyleGuide) for details. Use `Anaconda` plugin for sublime text editor for style check.  
* _Bash_ Use this [python script](http://arachnoid.com/python/beautify_bash_program.html).  
* _Roslint_
All pkgs (except `commons` pkgs which don't have cpp or py code) depend on [roslint](http://wiki.ros.org/roslint) for static code analysis.  

__Note:__ [Utils](https://github.com/AUV-IITK/auv2017/tree/master/utils) contains scripts for formatting `cpp`, `python`, `xml`, `CMakeLists` files. Since these are bash scripts, there is a formatting script for `bash`.

***

# Documentation

We maintain two forms of online documentation for ROS packages:  
* _wiki pages_ / External docs: This is the AUVWiki repo. Home for tutorials, design documents and other sorts of information. This is mainly for people running your code. In general anything that people need to know outside source i.e. while only running auv code goes in the auv-wiki, anything else goes to package doc. 

* _auto-generated code documentation_ Internal docs: This is mainly for people integrating with or editing your code. There are auto generated from source code comments using doxygen. Travis CI generated and auto deploys to gh-pages branch. Located at http://auv-iitk.github.io/auv/ . Look at [sample commit](https://github.com/AUV-IITK/auv/pull/103/commits/c23d7efdadbfd611276e20509f98e6b39328fa20) to see how to add documentation. Also [Doxygen manual](https://www.stack.nl/~dimitri/doxygen/manual/docblocks.html) is good for quick start.

***

# Source control
We use Git. Read the wiki page on git.

***

# Bug tracking
We use github issues on auv repo for tracking bugs.

***
# (_Still missing_)  Testing
We use two level of testing:  
* Library: At the library level, we use standard unit-test frameworks. In C++, we use [gtest](http://wiki.ros.org/gtest). In Python, we use [unittest](http://wiki.ros.org/unittest).  
* Message: At the message level, we use [rostest](http://wiki.ros.org/rostest) to set up a system of ROS nodes, run a test node, then tear down the system. 
 
ROS has established best [practices and policies](http://wiki.ros.org/UnitTesting) for writing and running tests.  
Auv code is structured in layers, with each layer interacting with the other using `actionlib`. For testing each layer separately we use unit tests nodes which are part of the concerning layer itself.  

***

# Standardization
Code should use ROS services, follow guidelines for their use:  
use [rosout](http://wiki.ros.org/rosout) for printing messages  
uses the ROS [Clock](http://wiki.ros.org/Clock) for time-based routines

***

# Large data files
Large files (anything over 1MB, really) often don't belong in the auv repositories, especially if they are just used for tests. These large files affect the time that it takes to checkout the repository.

#  (_still missing_) Naming Convention
Please refer to [ROS CppStyleGuide](http://wiki.ros.org/CppStyleGuide#Naming) and [ROS Conventions](http://wiki.ros.org/ROS/Patterns/Conventions#Naming_ROS_Resources).
  
Other than following ROS naming convention:
* Topics and nodes should be names keeping in mind the ros namespace. For keeping it noob friendly, global names should be assigned to nodes and topics.  
* Package folder name should be same as package name.  
* Node file name, executable name and ros node name should be same.  
* Dynamic Reconfigure cfg files should be related to what it helps configuring.  
* Action files should be named after what action or task is done through them.  
* Launch files should be named after what state it will launch the nodes in.  

***
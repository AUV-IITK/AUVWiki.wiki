# _still missing_ Code style

### Cpp

### CMake

### Python
Python code should follow [pep8](http://www.python.org/dev/peps/pep-0008/). Please see [ROS PyStyleGuide](http://wiki.ros.org/PyStyleGuide) for details.

### Bash


***

# _Still missing_ Documentation

ROS Package Documentation
We maintain two forms of online documentation for ROS packages:
_wiki pages_ External docs: home for tutorials and other sorts of information. This is mainly for people running your code.
_auto-generated code documentation_ Internal docs: This is mainly for people integrating with or editing your code. Using Doxygen. Use this guide [guide](http://wiki.ros.org/Doxygen) while documenting new code.

***

# Source control
We use Git. Read the wiki page on git.
***

# Bug tracking
We use github issues on auv repo for tracking bugs.
***

# _Still missing_  Testing
We use two level of testing:
Library: At the library level, we use standard unit-test frameworks. In C++, we use [gtest](http://wiki.ros.org/gtest). In Python, we use [unittest](http://wiki.ros.org/unittest).  
Message: At the message level, we use [rostest](http://wiki.ros.org/rostest) to set up a system of ROS nodes, run a test node, then tear down the system.
ROS has established best [practices and policies](http://wiki.ros.org/UnitTesting) for writing and running tests.
***
# _still missing_ Standardization
Code should use ROS services, follow guidelines for their use
use [rosout](http://wiki.ros.org/rosout) for printing messages
uses the ROS [Clock](http://wiki.ros.org/Clock) for time-based routines
***
# Large data files
Large files (anything over 1MB, really) often don't belong in the auv repositories, especially if they are just used for tests. These large files affect the time that it takes to checkout the repository.

# _Still missing_ Naming Convention

# _Still missing_ 

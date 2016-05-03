# Code style
### Cpp
Follow ROS [Cpp Style Guide](http://wiki.ros.org/CppStyleGuide) rigorously.
### CMake
Follow Caktin [CMake Style Guide](http://docs.ros.org/jade/api/catkin/html/user_guide/standards.html).
### Python
Python code should follow [pep8](http://www.python.org/dev/peps/pep-0008/). Please see [ROS PyStyleGuide](http://wiki.ros.org/PyStyleGuide) for details. Use `Anaconda` plugin for sublime text editor for style check.
### Bash
Use this [python script](http://arachnoid.com/python/beautify_bash_program.html).
### Roslint
All pkgs (except `commons` pkgs which don't have cpp or py code) depend on [roslint](http://wiki.ros.org/roslint) for static code analysis.  
To fix basic whitespace issues in Cpp files, use [astyle](http://astyle.sourceforge.net/).
``` bash
sudo apt-get install astyle
find -regextype egrep -regex '.*\.[ch](pp)?$' -exec astyle '{}' --style=allman --indent=spaces=2 --pad-oper --unpad-paren --pad-header --convert-tabs \;
```
Similarly for python use [pep8ify](https://github.com/spulec/pep8ify)
```
sudo pip install pep8ify
pep8ify -nw .
```
[Note - `Utils` directory contains scripts for formatting cpp, python, xml, CmakeList files. Since these are bash scripts I have also added formatting script for bash]
***
# (_Still missing_) Documentation
We maintain two forms of online documentation for ROS packages:  
_wiki pages_ / External docs: This is the AUVWiki repo. Home for tutorials and other sorts of information. This is mainly for people running your code.  
_auto-generated code documentation_ Internal docs: This is mainly for people integrating with or editing your code. Use [Doxygen](http://wiki.ros.org/Doxygen) while documenting new code.
***
# Source control
We use Git. Read the wiki page on git.
***
# Bug tracking
We use github issues on auv repo for tracking bugs.
***
# (_Still missing_)  Testing
We use two level of testing:  
Library: At the library level, we use standard unit-test frameworks. In C++, we use [gtest](http://wiki.ros.org/gtest). In Python, we use [unittest](http://wiki.ros.org/unittest).  
Message: At the message level, we use [rostest](http://wiki.ros.org/rostest) to set up a system of ROS nodes, run a test node, then tear down the system.  
ROS has established best [practices and policies](http://wiki.ros.org/UnitTesting) for writing and running tests.
***
# (_still missing_) Standardization
Code should use ROS services, follow guidelines for their use:  
use [rosout](http://wiki.ros.org/rosout) for printing messages  
uses the ROS [Clock](http://wiki.ros.org/Clock) for time-based routines
***
# Large data files
Large files (anything over 1MB, really) often don't belong in the auv repositories, especially if they are just used for tests. These large files affect the time that it takes to checkout the repository.
# (_Still missing_) Naming Convention

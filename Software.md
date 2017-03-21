# ROS

As explained in [Home](https://github.com/MPC-Berkeley/barc/wiki), an open-source library and set of tools for programming robots. The advantage of ROS is its use of nodes and topics, which allows programs as separate modules, allowing ease for running programs in parallel. This wiki will not include a tutorial on ROS, but there are many useful resources available.

* [Tutorials](http://wiki.ros.org/ROS/Tutorials) provided by the official ROS website.

Instead, this wiki will focus on ROS commands/tools that are useful or relevant to BARC, and how to use them with the system.

## ROS commands
Below is a list of some commonly used commands. Check [this link](http://wiki.ros.org/ROS/CommandLineTools) for a comprehensive list
* Change to a ROS package directory
  * `roscd <package_name>`, for example `roscd barc`
* Run a single ROS node
  * `roscore` (in one terminal)
  * `rosrun <package> <file_name>` (in another terminal)
* Run a launch file
  * `roslaunch <package> <file_name>.launch`
* Display the active topics
  * `rostopic list`
* Print the messages coming from a topic
  * `rostopic echo <topic>`
* Print the publishing rate of a topic
  * `rostopic hz <topic>`


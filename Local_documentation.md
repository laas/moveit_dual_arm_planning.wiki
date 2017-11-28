Overview
--------

If you need to have an off-line access to the documentation on your computer then this tutorial will guide you to generate the html pages:

Pre-requisites
--------------
* The code for MoveIt! dual arm planning must be on your computer. If not do the [installation](https://github.com/yoann-solana/moveit_dual_arm_planning/wiki/Installation).  

Generating the documentation
----------------------------
To generate the doc, you only need rosdoc:

    $ sudo apt-get install ros-indigo-rosdoc-lite


and run in the root of the package "moveit_dual_arm_planning_tutorials":

    $ rosdoc_lite -o build .

Then open moveit_dual_arm_planning_tutorials/build/html/index.html in your web browser.

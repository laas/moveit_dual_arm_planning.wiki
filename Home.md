# MOVEIT DUAL ARM PLANNING WIKI


## What is MOVEIT DUAL ARM PLANNING?
This code was developed in order to add the dual arm capability to the moveIt! ROS package. The dual arm capability manages coordinated dual arm manipulation through two action servers (dual arm pick and dual arm place). This code was developed in the frame of the [ECHORD++: Dual Arm Worker project](http://echord.eu/dualarmworker/).

The moveIt! dual arm planning code is a framework composed by several ROS modules.

## What will I find in this wiki?
This wiki contains a user manual for each component and a brief description.

### Installation
[Installation](https://github.com/yoann-solana/moveit_dual_arm_planning/wiki/Installation) 

### Local documentation
After the installation step, you can generate the documentation on your computer if you need to have an offline access to it.
[Local documentation](https://github.com/yoann-solana/moveit_dual_arm_planning/wiki/LocalDoc) 

### Tests 
[scripts for testing](https://github.com/yoann-solana/moveit_dual_arm_planning/wiki/tools)

### Modules descriptions:
[move_groupx](https://github.com/yoann-solana/moveit_dual_arm_planning/wiki/move_groupx)  
[dual_arm_manipulation](https://github.com/yoann-solana/moveit_dual_arm_planning/wiki/dual_arm_manipulation)  
[dual_arm_msgs](https://github.com/yoann-solana/moveit_dual_arm_planning/wiki/dual_arm_msgs)  
[dual_arm_constraint_sampler](https://github.com/yoann-solana/moveit_dual_arm_planning/wiki/dual_arm_constraint_sampler)  
[dual_arm_planning_tutorials](https://github.com/yoann-solana/moveit_dual_arm_planning/wiki/moveit_dual_arm_planning_tutorials)  
[moveit_ompl_dual_arm_planning_context](https://github.com/yoann-solana/moveit_dual_arm_planning/wiki/moveit_ompl_dual_arm_planning_context)  

### Other
[FAQ](https://github.com/yoann-solana/moveit_dual_arm_planning/wiki/FAQ)




If you can't find an answer in this wiki, you can open a new issue [here](https://github.com/yoann-solana/moveit_dual_arm_planning/issues)



## How to install moveit_dual_arm_planning?

**Install moveit_dual_arm_planning**

To do so, go to your [catkin workspace](http://wiki.ros.org/catkin/Tutorials/create_a_workspace).
You may need first to get catkin [cmake_module](http://wiki.ros.org/cmake_modules). Then use the following commands :

```shell
> cd ${CATKIN_PATH}/src
> git clone https://github.com/yoann-solana/moveit_dual_arm_planning.git
> cd ..
> catkin_make
```
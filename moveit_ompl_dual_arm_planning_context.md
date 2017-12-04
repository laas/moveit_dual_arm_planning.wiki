# Overview
This package, inspired from the moveit_planners package, defines the context for the dual arm planning to be used by the OMPL library to compute paths. This is the lowest layer of the dual arm capability. Thanks to the [moveit_ompl_planning_interface](https://github.com/KavrakiLab/moveit_ompl_planning_interface) package from the KavrakiLab, the dual arm planning context can be easily and precisely defined for OMPL and plugged to moveIt!.

# Why use the moveit_ompl_planning_interface package
For development of the dual arm capability, we developed a new state space, new state sampler, modified planners and create optimization objectives for cost based planning. In order to not interfere with the moveIt! source code and to have a better control on the planning problem we chose to used the moveit_ompl_planning_interface package which provide a mechanism to load and easily configure a planning context. It override the default planning context define in the moveit_planners package.

# What is the planning context?
The planning context allows to configure the MoveIt! planning problem for the OMPL library. In short the planning context do:
* select and configure the planner
* select and configure the state space
* select and configure the optimization objectives 
* select and configure the samplers
* configure the validity state checker
* configure and solve the OMPL problem
* from the resulted path of OMPL simplified and densified the path. Then generate the trajectory (time parametrization).

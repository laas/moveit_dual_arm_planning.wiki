# Overview
This package, inspired from the moveit_planners package, defines the context for the dual arm planning to be used by the OMPL library to compute paths. This is the lowest layer of the dual arm capability. Thanks to the [moveit_ompl_planning_interface](https://github.com/KavrakiLab/moveit_ompl_planning_interface) package from the KavrakiLab, the dual arm planning context can be easily and precisely defined for OMPL and plugged to moveIt!.

# Symbols
* IK: Inverse Kinematic
* FK: Forward Kinematic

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
* from the resulted path of OMPL simplify and densify the path. Then generate the trajectory (time parametrization).

# Components
## State space: ObjectJointsModelStateSpace
This state space derived from ModelBasedStateSpace which derived from the OMPL StateSpace.
This class defines:
* the representation of a state of the robot and methods to manage the state (allocate, copy, free). A state hold the values of the joints, the pose of the end effectors ans the object to manipulate. It also contains flags about its validity, state of the computation (IK, FK, object state computed).
* an interpolation method to construct an intermediate state q between two given states q1 and q2. The interpolation is done first in the joints space (allows to have values of the joints close to the final solution, useful for numeric IK solvers as KDL), then the target frame (object or an end effector link) is interpolated in SE3 space. Then, if the torso is used it will be interpolated. Next for each arm the IK solver will be called to reached the end effector position. Finally a distance check is done (d_q1_q2*jump_factor < d_q1_q + d_q_q2) in order to avoid jump in the solution (for instance jump between elbow high and elbow low). If the interpolation failed (collision, no IK solution, ...) the state will be marked as invalid.
* a distance function to evaluate the distance between two states q1 and q2. It does the sum of the distance in the joints space, the distance between the end effectors (SE3 space) and the object (SE3 space)
* an object distance function to evaluate only the distance of the object between two states q1 and q2.


## State space sampler: ObjectJointsModelStateSpaceSampler
TODO
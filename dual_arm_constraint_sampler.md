# Overview
This package contains a ConstraintSampler plugin used by moveIt! to generate a state following a given constraint. 

# In this case this constraint sampler will be used?
This constraint sampler will be used by moveIt! only if the group where the constraint is applied is one of the group defined in the dual_arm_manipulation config file (in your robot_moveit_config package) and the given constraints can be processed in one of the next tree case:

## Joints constraint case 
If the given constraints contains only joint constraints applied on all the links of the group then the sampler will be used to generate the state

## Pose constraint case
If the given constraint has a position and orientation constraints for each end effector link then the sampler will generate the state. An optional constraint can be defined for the torso.

## Closed kinematic chain case
TODO
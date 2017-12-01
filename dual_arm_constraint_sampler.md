# Overview
This package contains a ConstraintSampler plugin used by moveIt! to generate a state following a given dual arm constraint. 

# In which case this constraint sampler will be used?
This constraint sampler will be used by moveIt! only if the group where the constraint is applied is one of the group defined in the dual_arm_manipulation config file (in your robot_moveit_config package) and the given constraints can be processed in one of the next tree cases:

## Joints constraint case 
If the given constraints contains only joint constraints applied on all the links of the group then the sampler will be used to generate the state.
In the dual arm planning this sampler process this constraints during the computation of the goal state.

## Pose constraint case
If the given constraint has a position and orientation constraints for each end effector link then the sampler will generate the state. An optional constraint can be defined for the torso.
In the dual arm planning this sampler process this constraints during the computation of the goal state (second highest layer).

## Closed kinematic chain case
If the given constraint defined only a relative pose between the end effector then the sampler will generate a state. 
In the dual arm planning this sampler process this constraints during the random sampling step of the planner.

# How this constraint sampler works?
This dual arm constraint sampler follows the shape imposed by the parent class ConstraintSampler to generate a state following a given constraint:
* Use the allocator class to check if the sampler can process the constraint (three case above)
* If yes, configures the sampler. Internally variables will be set to process the case which was identified. This allows to speed the next step
* Then samples the state following the case configured 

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
* Use the allocator class to check if the sampler can process the given constraint (three cases above)
* If yes, configures the sampler. Internally variables will be set to process the case which was identified. This allows to speed the next step.
* If the sampler is configured, samples the state following the case configured. This step will try to sample a state while it is invalid and the maximum number of attempts is not reached.

## Joints constraint case 
### Configure 
This step will simply selects and configures the default joint constraint sampler of MoveIt!.

### Sample
Simply call the sample method of the joints constraint sampler of MoveIt!.

## Pose constraint case
### Configure 
The configuration of this case is done in several steps. It configures three samplers, one for each arm and one for the torso (if the group where the given constraint is applied has a torso group):
* Convert the position and orientation constraint of each end effector link in the frame of the torso.
* Then for the left arm extracts the position and orientation constraints related to this arm to build its own constraint. Then builds and configures an IK constraint sampler.
* Do the same for the right arm
* If the torso is used, then a new joints constraint will be built. In order to keep the generality of this dual arm sampler, the constraint applied on each joint of the torso use its full range. The joint sampler is configured following this constraint.
* The next state configure the three validity checker functions that will be used by the samplers.
  * Since the torso state will be sampled first, the allowed collision matrix used by the validity checker function in the torso constraint sampler is configured to not take into account of all the links of both arms.
  * For the left arm, the allowed collision matrix is configured to not take into account of the links of the right arm.
  * For the right arm, the allowed collision matrix is configured is to take into account of the links of the left arm.

### Sample
The sample is done in several steps. If one step failed the sampler will abort and try a new iteration is the maximum number of attempts is not reached.
* Sample the torso by using the torso sampler
* Sample the left arm by using the left arm sampler
* Sample the right arm by using the right arm sampler

## Closed kinematic chain case
### Configure 
The configuration of this case is done in several steps. It uses the kinematic solver of each arm and a sampler for the torso (if the group where the given constraint is applied has a torso group):
* Instantiate and configure the kinematic solver for each arm.
* Extract from the given constraint the transform between the two end effector links.
* As in the previous case, if the torso is used construct its constraint and configure its sampler.
* As in the previous case configure the tree allowed collision matrices.

### Sample
The sample is done in several steps. If one step failed the sampler will abort and try a new iteration is the maximum number of attempts is not reached.
* Sample the torso by using the torso sampler.
* Sample randomly the state of the left arm.
* Compute the goal pose of the right end effector link by using the relative transform between the end effector links.
* Call the right arm IK solver to generate the state of the right arm reaching the goal pose.
* Call the validity checker functions to check if the state are valid (collision free, joints in their physical bounds)

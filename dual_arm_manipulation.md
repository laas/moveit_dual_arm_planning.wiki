# Description of the capability
This package, inspired from the moveit_ros_manipulation package, defines the dual arm manipulation capability as two ROS action servers for dual arm pick/place. This is the second highest layer of the dual arm capability. 

## Description of an action
Each action will generate a trajectory which is the combination of a sub-trajectory (can be empty):
1. The first sub-trajectory is optional and defines a start trajectory (translation) from the initial state toward a direction and following a distance defined by the user. This was implemented, for instance, in order to extract a part from a narrow support (slot) making the following sub-trajectory easier to compute.
2. The second is the most expansive in time computation but the most challenging. The motion starts from the previous state (or initial state if 1 was not specified by the user) and go to the goal state or an approach state define by the user. This motion is generated from a random sampling planner which generate a valid path from the initial to the goal state (if 3 is not defined, otherwise it will be the first state of 3). For this planner, a custom state space is used to deal with the dual arm constraint (closed kinematic chain).
3. The thirst sub-trajectory is optional and defines an approach trajectory (translation) from the previous goal state to the goal state of the planning request. The translation is defined following a direction and a distance defined by the user.
4. The last one is optional and defines a retreat trajectory (translation) from the goal state and following a direction and distance defined by the user.

TODO: add picture representing the four stages.

### Remark about dual arm pick
The dual arm pick is not a function which plan a motion for both arms to pick an object. However, it is a feature that could be implemented. 

For now, the dual arm pick must be used to attach an object (already attached to another arm) to a second arm. It means it should be used on a second arm after a call to pick with a first arm or a manual attach. In short, this function allows to pick an object without create a conflict about the object already attach to an arm. An input parameter allows to switch the attach (end effector link) from the first arm to the second arm (end effector link) if specified by the user.  

# Dual arm actions mechanism
An overview of the internal mechanism to process a dual arm request is given in this section.
When a dual arm request is received the steps for dual arm pick/place to process the request are similar
* Check if the group used by the user is the one declared for the manipulation in the dual_arm_manipulation.yaml config file.
* Check if the object is attached to one end effector link (dual_arm_pick case) or one end effector link among the both arms (dual_arm_palce case).
* Update the Allowed Collision Matrix (ACM) to enable the collision between:
  * the object and all the links of both end effectors (if they exist)
  * the object and the touch links defined in the object
  * if the support_surface is specified by the user
    * the object and the support_surface
    * the support_surface and all the links of the grippers if allow_grippers_collision_support is defined by the user
* For each grasp message (dual_arm_pick) or dual_arm_place location (dual arm place case) message 
  * Convert the goal target to a goal target for each end effector
  * Do stage A
  * Do stage B
  * Do stage C

## Stage A
This stage is called ReachableAndValidPoseFilter and allows to generate a valid goal state in three steps. If one step failed the planning request will be aborted:
* Put only the end effector (dual arm pick) or end effectors (dual arm place) at the goal state and test the validity (collisions checking)
* Build the constraint that will be applied on both arm following the goal
* Sample the state of both arms following the previous constraint

## Stage B
This stage is called ApproachAndTranslateStage and allows to generate all the translations defined by the user. In addition if postures are defined by the user to close or open the grippers, then trajectories to animate the grippers will be also generated in this stage

## Stage C
This stage is called PlanStage and allows to generate the motion between the initial state or the last state of the approach trajectory to the goal state or the first state of the approach trajectory. For this stage a planning request is build in order generate this complex motion by using the custom state space developed in this project. 
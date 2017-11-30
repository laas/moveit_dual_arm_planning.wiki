# Description of the capability
This package, inspired from the moveit_ros_manipulation package, defines the dual arm manipulation capability as two ROS action servers for dual arm pick/place. This is the second highest layer of the dual arm capability. 

## Description of an action
Each action has four stages which are a specific part of the motion that will be generated.
1. The first stage is optional and defines a start trajectory (translation) from the initial state toward a direction and following a distance defined by the user. This stage was implemented, for instance,  in order to extract a part from a narrow support (slot) making the following stage easier to perform.
2. The second stage is the most expansive in time computation but the most challenging. The motion in this stage starts from the previous state (or initial state if 1 was not specified by the user) and go to the goal state or an approach state define by the user. This motion is generated from a random sampling planner which generate a valid path from the initial to the goal state (if 3 is not defined, otherwise it will be the first state of 3). For this planner, a custom state space is used to deal with the dual arm constraint (closed kinematic chain).
3. The thirst stage is optional and defines an approach trajectory (translation) from the previous goal state to the goal state of the planning request. The translation is defined following a direction and a distance defined by the user.
4. The last stage is optional and defines a retreat trajectory (translation) from the goal state and following a direction and distance defined by the user.

TODO: add picture representing the four stages.

### Remark about dual arm pick
The dual arm pick is not a real function which plan a motion for both arms to pick an object. However, it is a feature that could be implemented. 

For now, the dual arm pick must be used to attach an object (already attached to another arm) to a second arm. It means it should be used on a second arm after a call to pick with a first arm. In short, this function allows to pick an object without create a conflict about the object already attach to an arm. An input parameter allows to switch the attach (end effector link) from the first arm to the second arm (end effector link) if specified by the user.  

# Dual arm actions common mechanism
An overview of the internal mechanism to process a dual arm request is given in this section.
When a dual arm request is received the first steps for dual arm pick/place are similar
* Check if the group used by the user is the one declared for the manipulation in the dual_arm_manipulation.yaml config file.
* Check if the object is attached to one end effector link (dual_arm_pick case) or one end effector link among the both arms (dual_arm_palce case).
* Update the Allowed Collision Matrix (ACM) to enable the collision between:
  * the object and all the links of both end effectors (if they exist)
  * the object and the touch links defined in the object
  * if the support_surface is specified by the user
    * the object and the support_surface
    * the support_surface and all the links of the grippers if allow_grippers_collision_support is defined by the user

## Dual arm pick action
TODO

## Dual arm place action
TODO  
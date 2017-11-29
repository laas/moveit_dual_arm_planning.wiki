### Description of the capability
This package, inspired from the moveit_ros_manipulation package, defines the dual arm manipulation capability as two ROS action servers for dual arm pick/place. This is the highest layer of the dual arm capability. 

## Description of an action
Each action has four stages which are a specific part of a motion.
1. The first stage is optional and defines a start trajectory (translation) from the initial state toward a direction and following a distance defined by the user. This stage was implemented, for instance,  in order to extract a part from a narrow support (slot) making the following stage easier to perform.
2. The second stage is the most expansive in time computation but the most challenging. The motion in this stage starts from the previous state (or initial state if 1 was not specified by the user) and go to the goal state or an approach state define by the user. This motion is generated from a random sampling planner which generate a valid path from the initial to the goal state (if 3 is not defined, otherwise it will be the first state of 3). For this planner, a custom state space is used to deal with the dual arm constraint (closed kinematic chain).
3. The thirst stage is optional and defines an approach trajectory (translation) from the previous goal state to the goal state of the planning request. The translation is defined following a direction and a distance defined by the user.
4. The last stage is optional and defines a retreat trajectory (translation) from the goal state and following a direction and distance defined by the user.

TODO: add picture representing the four stages.
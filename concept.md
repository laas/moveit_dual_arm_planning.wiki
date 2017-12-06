# Overview
The concept of the dual arm capability is described from the high level (user point of view) to the low level.

# User point of view level
For a user the dual arm capability is a method of a MoveGroupX (which derives MoveGroup). The user only need to set parameters in the instance of MoveGroupX to configure the request. Internally this instance has an action client for each dual arm actions and manage the ROS action system automatically.
`moveit_dual_arm::MoveGroupX arms("arms");
 
 dual_arm_msgs::DualArmPlaceLocation loc;`

# Action servers level
At a lower level, currently, two actions servers are available: dual arm pick & place.
At the stating of MoveIt! the two action servers are launched and wait for a dual arm planning request to generate a dual arm motion. These servers process a dual arm request in a similar way by processing three stages.
The first stage try to generate the goal state and check its validity. It is is a success the stage 2 is processed. In this stage all the translation trajectories (start, approach, retreat) and the grippers trajectories are generated. Then the last stage try to generate the remaining part of the trajectory by using a random sampling-based planner.

# Planning context level
The third stage build a planning request in order to generate the trajectory. This planning request is processed by a planning context. This planning context select and configures components related to the preference of the user and the planning problem. Once the context is ready, the OMPL library is used to solve the problem.
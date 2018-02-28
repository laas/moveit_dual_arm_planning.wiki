# Overview
The dual arm feature is composed of several packages which where developed to take advantage of the [plugin mechanism offered by MoveIt!](http://moveit.ros.org/documentation/plugins/). 
By taking the MoveIt! architecture (see figure below) the dual arm functionality is plugged to MoveIt! as a new capability with a plugin called move_group::MoveGroupDualArmPickPlaceAction and based on the MoveIt! plugin move_group::MoveGroupCapability. 

![moveit dual arm capability](https://git.code.tecnalia.com/yoann.solana1/moveit_dual_arm_planning/blob/master/moveit_dual_dam_documentation/Pictures/moveit_dual_arm_capability.png)

[[https://git.code.tecnalia.com/yoann.solana1/moveit_dual_arm_planning/blob/master/moveit_dual_dam_documentation/Pictures/moveit_dual_arm_capability.png|alt=octocat]]


The dual arm feature is plug to MoveIt! by mainly two plugins: 
* move_group::MoveGroupCapability plugin for high level functionalities (dual arm pick/place actions)
* planning_interface::PlannerManager for low level functionalities (planning with dual arm constraints)

The concept of the dual arm capability is described from the high level (user point of view) to the low level.

# User point of view level: MoveGroupX
For a user the dual arm capability can be used through two methods (dual_arm_pick, dual_arm_place) of a MoveGroupX (which derives from MoveGroup). The user only needs to set parameters in the instance of MoveGroupX to configure the request. Internally this instance has an action client for each dual arm actions. Below, this is a basic example of c++ code to use the dual arm place action. More complete examples can be seen in the [offline tutorials](https://github.com/laas/moveit_dual_arm_planning/wiki/offline_tutorials).  
> moveit_dual_arm::MoveGroupX arms("arms");   
> arms.setPlannerId("RRTConnectkConfigDualArm");  
>  
> dual_arm_msgs::DualArmPlaceLocation loc;  
> loc.id = "loc_da_1" + obj;  
> loc.first_eef_link = r_arm.getLinkNames().back();  
> loc.second_eef_link = l_arm.getLinkNames().back();  
> loc.place_pose.header.frame_id = world_frame;  
> setPosePosition(loc.place_pose.pose, 0.7, 0., 1.2);  
> setPoseRPY(loc.place_pose.pose, M_PIl/2., 0., 0.);  
> loc.frame_to_place = target_link;  
>   
> arms.dual_arm_place(obj, std::vector<dual_arm_msgs::DualArmPlaceLocation>(1, loc), trajectories);  

More information about [move_group_x](https://github.com/laas/moveit_dual_arm_planning/wiki/move_groupx).

# Action servers level: Dual arm manipulation servers
At a lower level, currently, two actions servers are available: dual arm pick & place.
At the starting of MoveIt! the two action servers are launched and wait for a dual arm planning request. These servers process a dual arm request in a similar way by performing three stages.
The first stage try to generate the goal state and check its validity. If it is a success the stage 2 is performed. In this stage all the translation trajectories (start, approach, retreat) and the grippers trajectories (open, close) are generated. Then the last stage try to generate the remaining part of the trajectory by using a random sampling-based planner.

# Planning context level: Dual arm context
The third stage builds a planning request in order to generate the trajectory. This planning request is processed by a planning context context manager which selects the adpated planning context. This planning context selects and configures components related to the preference of the user and the planning problem. Once the context is ready, the OMPL library is used to solve the problem. 
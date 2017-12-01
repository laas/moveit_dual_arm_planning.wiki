# Overview
This package contains a tools which allows to display the state of "custom" OMPL planners by publishing markers on the "/planner_markers" topic.

# Custom planners
Unfortunately, this feature is invasive for a planner because it required to modify their source code. For now only three planners were modified and are present in the moveit_ompl_dual_arm_planning_context package. Their names were concatenated with the prefix "Custom".
* RRTConnectCustom
* TRRTCustom
* BiTRRTCustom

# How is represented the state of the planner
Which this tool a state is represented by a sphere and a link between two states is represented by a line.
This tool required the user to implement and bind the stateToPointFn(ompl::base::State* state) function in order to represent a state as a sphere. This gives the liberty for an user to decide what the sphere can represent related to a state (the pose of a link or an object for instance).

This tool publishes markers of type visualization_msgs::Marker which represents different entities:
* StartState_mk represents a green sphere. It is used to display the initial state of the planning problem.
* GoalState_mk represents a red sphere. It is used to display the goal state of the planning problem.
* States_mk represents a set of blue spheres. It is used to display the set of valid states the planner is discovering during the exploration.
* Edges_mk represents a set of blue lines. It is used to display the set of connections between valid states the planner is discovering during the exploration.
* RandomState_mk represents a yellow sphere. Is is used to display a state sampled.
* NearestState_mk represents an orange sphere. It is used to display the state which is the closed to the sampled state.
* State_mk represents a coloured sphere. It is used by the functions above. An user can use it for any state with any colour.
* Path_mk represents a sequence of spheres and lines between them. Is is used to display a path.

# Tutorials
A tutorial to modify an existing planner to display its state is available [here](https://github.com/laas/moveit_dual_arm_planning/wiki/customize_planner).
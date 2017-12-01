# Overview
This package allows to display the state of "custom" OMPL planners by publishing markers on the "/planner_markers" topic.

# Custom planners
Unfortunately, this feature is invasive for a planner because it required to modify their source code. For now only three planners were modified and are present in the moveit_ompl_dual_arm_planning_context package. Their names were concatenated with the prefix "Custom".
* RRTConnectCustom
* TRRTCustom
* BiTRRTCustom

# Mechanism

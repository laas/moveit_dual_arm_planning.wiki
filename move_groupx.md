### Why this package?
A moveIt! user can interact easily with a robot through a MoveGroup object. However the dual arm capability uses ROS action servers to perform coordinated dual arm arm pick/place function and this can be a huge task for a user to create, configure and manage an action request. In addition the dual arm pick/place offers many options making the load of code higher for the user to set a dual arm request. 

So, to ease the setting and call of a request, the MoveGroup class was derived to obtained MoveGroupX (X for eXtended) which gives to the user methods to set and make easily dual arm planning requests without taking care to create and manage the action clients. This is the highest layer of the dual arm capability. 

### Mechanism
The MoveGroupX class derived from MoveGroup class. It allows to set easily specific parameters for a dual arm pick/place request and manage this request.

This is the list of parameters than can be set for a dual arm request through MoveGroupX:
- plan_only
- re-plan
- re-plan attempts
- re-plan delay
- surface name
- allow grippers support collision
- attached object can touch links

In addition parameters specific to a request are set in structure given to the dual_arm_pick or dual_place_function.

The dual arm pick function takes as input the name of the object to pick and a vector of [moveit_msgs::Grasp](http://docs.ros.org/indigo/api/moveit_msgs/html/msg/Grasp.html). On success it will return a vector of trajectories following the information provided in the Grasp message (start translation, planned trajectory, approach translation and retreat translation).

The dual arm place function takes as input the name of the object to place and a vector of dual_arm_msgs::DualArmPlaceLocation. On success it will return a vector of trajectories following the information provided in the DualArmPlaceLocation message (start translation, planned trajectory, approach translation and retreat translation).
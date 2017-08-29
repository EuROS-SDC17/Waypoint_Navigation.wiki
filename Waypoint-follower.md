The Pure Pursuit code in the waypoint follower is taken directly from Autoware and is part of the code that we do not need to modify in order to achieve the objectives for the final project.  

https://github.com/CPFL/Autoware/blob/master/ros/src/computing/planning/motion/packages/waypoint_follower/nodes/pure_pursuit

A detailed paper describing the algorithm can be found at http://www.ri.cmu.edu/pub_files/pub3/coulter_r_craig_1992_1/coulter_r_craig_1992_1.pdf

> What is pure pursuit? Pure pursuit is a tracking algorithm that works by calculating the curvature that will move a vehicle from its current position to some goal position. The whole point of the algorithm is to choose a goal position that is some distance ahead of the vehicle on the path. The name pure pursuit comes from the analogy that we use to describe the method. We tend to think of the vehicle as chasing a point on the path some distance ahead of it - it is pursuing that moving point. That analogy is often used to compare this method to the way humans drive. We tend to look some distance in front of the car and head toward that spot. This lookahead distance changes as we drive to reflect the wist of the road and vision occlusions.

**pure_pursuit.cpp**

At a high level pure_pursuit subscribes to /final_waypoints, /current_pose and /current_velocity and publishes target vehicle linear and angular velocities in the form of twist commands to the /twist_cmd topic.  The goal of this module is to calculate a set of twist commands that would result in a smooth trajectory following the given waypoints.

Subscribes to:
  * /final_waypoints
  * /current_pose
  * /current_velocity

Publishes:
  * /twist_cmd

The main logic to calculate the twist_cmd is in PurePursuit::go() in pure_pursuit_core.cpp.

**pure_pursuit_core.cpp**

Aside from the constructor and destructor the public methods are limited to ROS callbacks

  `void callbackFromCurrentPose(const geometry_msgs::PoseStampedConstPtr &msg);`
  `void callbackFromCurrentVelocity(const geometry_msgs::TwistStampedConstPtr &msg);`
  `void callbackFromWayPoints(const styx_msgs::LaneConstPtr &msg);`

some debug helpers

  `geometry_msgs::Point getPoseOfNextWaypoint() const;`
  `geometry_msgs::Point getPoseOfNextTarget() const;`
  `geometry_msgs::Pose getCurrentPose() const;`
  `double getLookaheadDistance() const;`

and the go() function that computes the twist_cmd

  `geometry_msgs::TwistStamped go();`

The go() function follows this basic outline:

* check that pose, waypoints and velocity are set (else output a zero twist cmd)
* calculate the lookahead distance for waypoint number 1
* if linear_interpolate_mode is false or next waypoint is first or last then calculate the twist_cmd based on the curvature and velocity
* otherwise linearly interpolate between this and the next target
* if still possible to follow the waypoint calculate twist_cmd based on curvature and velocity otherwise output a zero twist.



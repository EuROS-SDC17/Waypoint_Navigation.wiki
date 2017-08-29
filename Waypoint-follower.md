The Pure Pursuit code in the waypoint follower is taken directly from Autoware:

https://github.com/CPFL/Autoware/blob/master/ros/src/computing/planning/motion/packages/waypoint_follower/nodes/pure_pursuit



There is no expectation that we need to modify this code to achieve the objectives for the final project.  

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



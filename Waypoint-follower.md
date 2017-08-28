The Pure Pursuit code in the waypoint follower is taken directly from Autoware:

https://github.com/CPFL/Autoware/blob/master/ros/src/computing/planning/motion/packages/waypoint_follower/nodes/pure_pursuit

At a high level pure_pursuit subscribes to /final_waypoints, /current_pose and /current_velocity and publishes target vehicle linear and angular velocities in the form of twist commands to the /twist_cmd topic.  The goal of this module is to calculate a set of twist commands that would result in a smooth trajectory following the given waypoints.

There is no expectation that we need to modify this code to achieve the objectives for the final project.  


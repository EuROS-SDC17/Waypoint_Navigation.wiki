# Waypoint Updater

This module receives information about the position of the car, the predetermined route the car should follow and the various obstacles it detects. 

The purpose of this module is to publish an altered list to /final_waypoints that avoids hitting an obstacle or running a red light.

Currently, almost nothing is implemented and this is a major part of the project

## Subscribes to:
* /current_pose - Current position of the car
* /base_waypoints - The predetermined path before any obstacle avoidance logic
* /traffic_waypoint (not currently implemented) - Information about traffic lights
* /obstacle_waypoint (not currently implemented) - Information about obstacles

## Publishes to:
* /final_waypoints - The waypoints the car should visit next. Their count is determined by LOOKAHEAD_WPS, which is currently set to 200
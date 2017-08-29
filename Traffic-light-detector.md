# Traffic light detector

The purpose of this module is to process the images from the car's camera, detect traffic lights and determine their current status.

## Subscribes to:
* /current_pose - Current position of the car
* /base_waypoints - The predetermined path before any obstacle avoidance logic
* /vehicle/traffic_lights (debugging/training only) - Information from the simulator about the location and status of all traffic lights. It won't be available in the real-world, so it's mainly useful for debugging
* /camera/image_raw - The images from the camera
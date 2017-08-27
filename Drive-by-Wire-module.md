# Drive-by-Wire Twist Controller

The purpose of this module is to provide the actual self-driving car controller that manages steering wheel, throttle and brake pedals to drive according to a planned route.

Published topics:
* steering on /vehicle/steering_cmd
* throttle on /vehicle/throttle_cmd
* brake on /vehicle/brake_cmd

Subscribed topics:
* steering on /actual/steering_cmd
* throttle on /actual/throttle_cmd
* brake on /actual/brake_cmd
* DBW enabled notification on /vehicle/dbw_enabled

Files:

* dbw_node.py - Drive-by-Wire ROS node, responsible for publishing control commands to topics

* dbw_test.py - test for Drive-by-Wire based off reference data

* lowpass.py - simple low-pass filter

* pid.py - PID controller

* twist_controller.py - Drive-by-Wire twist controller responsible for computing control commands

* yaw_controller.py - simple yaw angle vehicle controller

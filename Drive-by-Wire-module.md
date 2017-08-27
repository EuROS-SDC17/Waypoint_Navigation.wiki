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

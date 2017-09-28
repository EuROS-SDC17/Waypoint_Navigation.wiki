# Traffic light detector

The purpose of this module is to process the images from the car's camera, detect traffic lights and determine their current status.

## Subscribes to:
* /current_pose - Current position of the car
* /base_waypoints - The predetermined path before any obstacle avoidance logic
* /vehicle/traffic_lights (debugging/training only) - Information from the simulator about the location and status of all traffic lights. It won't be available in the real-world, so it's mainly useful for debugging
* /camera/image_raw - The images from the camera

## Publishes to:
* /traffic_waypoint - Publishes the index of the waypoint that is closest to the a traffic light to this topic

## Source files
Has three main files:
* light_classification/tl_classifier.py - Classifier for determining the status of the traffic light based on OpenCV
* light_classification/tl_classifier_cnn.py - Classifiers for determining the status of the traffic light based on TensorFlow's deep learning 
* tl_detector.py - All the other logic goes here, including finding the closest traffic light

## Description of solutions
Braodcasted new waypoints or light positions are hashed and the last hashed value is kept. A real update of the internal information happens only when a different hash is produced from the previous one, pointing out the necessity to acknoledge an update.

Using KDTree from scipy.spatial, when broadcasted new waypoints or traffic lights positions, the script stores away the KD-Tree for a fast comparison of positions when required (for instance by get_closest_waypoint and get_closest_traffic_light functions).

Based on the broadcasted trans and rot matrices, the project_to_image_plane function rotates and translates the image arrived from the car's camera and project the traffic light position (given in x,y,z real world coordinates) in the 2D plane representing the image, allowing the cropping of the image area when the traffic light is located.

The tl_detector operates in detecting a traffic light and its state using a couple of deep learning networks to be found in light_classification/tl_classifier_cnn.py:
* CNNTLClassifier is based on TensorFlow Detection API ssd_mobilenet_v1_coco, a light and fast network for object detection (https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/detection_model_zoo.md) and it allows to spot candidate traffic lights in an image, providing the bounding boxes to crop them and analyzed their color.
* CNNTLStateDetector is a Tensorflow 3 layers CNN able to convert any cropped image to 32x64x3 RGB and detect the state of the traffic light based on this code: 0:red 1:yellow 2:green 3:none/cannot be detected
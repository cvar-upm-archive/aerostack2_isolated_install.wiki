Aerostack2 uses common ROS2 interfaces like **topics**, **services** and **actions**.

This page describes common ROS2 interfaces for inter-process communication used by Aerostack2. The goal of this set of interfaces is to facilitate the interoperability of the ROS2 nodes in Aerostack2.

# Table of Contents
- [Using AS2 interfaces](#using-as2-interfaces)
- [Topics](#Topics)
  - [Platform](#topic-platform)
  - [Sensor Measurements](#topic-sensor-measurements)
  - [Self Localization](#topic-self-loc)
  - [Controller](#topic-controller)
  - [Motion Reference](#topic-motion-ref)
  - [Actuator Commands](#topic-act-cmd)
- [Services](#Services)
  - [Platform](#srv-platform)
  - [Controller](#srv-controller)
  - [Motion Reference](#srv-motion-ref)
  - [GPS](#srv-gps)
- [Actions](#Actions)
  - [Behaviours](#act-behaviours)

<!--The content of part of these messages can be visualized with the help of the following tool:

- [[Alphanumeric viewer]]-->

***

# Using AS2 interfaces

AS2 interfaces names **should not** be typed manually. Names are stored in:

```cpp
#include "as2_core/names/topics.hpp"
#include "as2_core/names/services.hpp"
#include "as2_core/names/actions.hpp"
```

You can access to a interface name via `as2_names`, e.g. `as2_names::topics::platform::info`.

***

# Topics
<h2 id="topic-platform">Platform</h2>

Platform represents the robot.

| Topic name   |  ROS message   | Quality of Service | Description   |
| :----------- | :------------- | :----------------- | :------------ |
|platform/info|[as2_msgs/PlatformInfo]()|DefaultQoS|Information about the robot: connection_state, arming_state, offboard_state, fly status and control_mode.|

## Sensor Measurements
<h2 id="topic-sensor-measurements">Sensor Measurements</h2>

Sensor measurements are values corresponding to direct measurements recorded by sensors. 

| Topic name   |  ROS message   | Quality of Service | Description   |
| :----------- | :------------- | :----------------- | :------------ |
|sensor_measurement/camera|[sensor_msgs/Image](http://docs.ros.org/api/sensor_msgs/html/msg/Image.html)|SensorDataQoS|Raw image data received from camera (a general camera).|
|sensor_measurement/camera/front|[sensor_msgs/Image](http://docs.ros.org/api/sensor_msgs/html/msg/Image.html)|SensorDataQoS|Raw image data received from front camera.|
|sensor_measurement/camera/bottom|[sensor_msgs/Image](http://docs.ros.org/api/sensor_msgs/html/msg/Image.html)|SensorDataQoS|Raw image data received from the bottom camera.|
|sensor_measurement/gps|[sensor_msgs/NavSatFix](http://docs.ros.org/en/melodic/api/sensor_msgs/html/msg/NavSatFix.html)|SensorDataQoS|GPS (Global Positioning System) coordinates|
|sensor_measurement/imu|[sensor_msgs/Imu](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/Imu.html)|SensorDataQoS|Inertial Measurement Unit data|

<h2 id="topic-self-loc">Self Localization</h2>

These values correspond to the robot localization in the environment together with kinematic values (e.g., speed) as they are believed by the robot. These values may be obtained, for example, by fusing sensor measurements with the help of extended Kalman filters (EKF).

| Topic name   |  ROS message   | Quality of Service | Description   |
| :----------- | :------------- | :----------------- | :------------ |
|self_localization/odom|[nav_msgs/Odometry](http://docs.ros.org/en/api/nav_msgs/html/msg/Odometry.html)|SensorDataQoS| Estimated odometry (pose and twist). |

<h2 id="topic-controller">Controller</h2>

Represents the Control Manager.

| Topic name   |  ROS message   | Quality of Service | Description   |
| :----------- | :------------- | :----------------- | :------------ |
|controller/info|[as2_msgs/ControllerInfo]()|DefaultQoS|Information about the controller state.|

<h2 id="topic-motion-ref">Motion Reference</h2>

These messages are motion values to be considered as goals by controllers. 

| Topic name   |  ROS message   | Quality of Service | Description   |
| :----------- | :------------- | :----------------- | :------------ |
|motion_reference/pose|[geometry_msgs/PoseStamped](http://docs.ros.org/api/geometry_msgs/html/msg/PoseStamped.html)|SensorDataQoS|Pose reference for the controller. The following values from the message are used <x, y, z, yaw> (the values for <pitch, roll> are discarded)|
|motion_reference/speed|[geometry_msgs/TwistStamped](http://docs.ros.org/api/geometry_msgs/html/msg/TwistStamped.html)|SensorDataQoS|Speed reference for the controller. The following values from the message are used <d_x, d_y, d_z, d_yaw> (the values for <d_pitch, d_roll> are discarded)|
|motion_reference/waypoints|[as2_msgs/TrajectoryWaypoints]()|DefaultQoS|Reference path to be tracked by the robot. The path is defined as a list of points. Each point is defined with a pose <x, y, z> and a yaw mode (Keep Yaw, Path Facing or Generate Yaw Trajectory). |
| motion_reference/trajectory | [trajectory_msgs/JointTrajectoryPoint](https://docs.ros.org/en/api/trajectory_msgs/html/msg/JointTrajectoryPoint.html) |SensorDataQoS| Desired trajectory reference with points, velocities and accelerations. |

<h2 id="topic-act-cmd">Actuator Commands</h2>

Actuator commands are messages that are accepted by the actuators of the robotic platform.

| Topic name   |  ROS message   | Quality of Service | Description   |
| :----------- | :------------- | :----------------- | :------------ |
|actuator_command/thrust|[mavros_msgs/Thrust](http://docs.ros.org/en/api/mavros_msgs/html/msg/Thrust.html)|SensorDataQoS|Actuator command for the multirotor specifying thrust (N: Newtons).|
|actuator_command/pose|[geometry_msgs/PoseStamped](http://docs.ros.org/api/geometry_msgs/html/msg/PoseStamped.html)|SensorDataQoS|Actuator command for the multirotor specifying x, y, z, roll, pitch and yaw.|
|actuator_command/speed|[geometry_msgs/TwistStamped](http://docs.ros.org/api/geometry_msgs/html/msg/TwistStamped.html)|SensorDataQoS|Actuator command for the multirotor specifying dx, dy, dz, roll rate, pitch rate and yaw rate.|

***

# Services
<h2 id="srv-platform">Platform</h2>

| Service name |  ROS service   | Description   |
| :----------- | :------------- | :------------ |
|platform/set_arming_state|[std_srvs/SetBool](http://docs.ros.org/en/api/std_srvs/html/srv/SetBool.html)| Arm / Disarm platform. |
|platform/set_offboard_mode|[std_srvs/SetBool](http://docs.ros.org/en/api/std_srvs/html/srv/SetBool.html)| Enable offboard mode. |
|platform/set_control_mode|[as2_srvs/SetControlMode]()| Set platform control mode. |
|platform/takeoff|[std_srvs/SetBool](http://docs.ros.org/en/api/std_srvs/html/srv/SetBool.html)| Takeoff platform. |
|platform/land|[std_srvs/SetBool](http://docs.ros.org/en/api/std_srvs/html/srv/SetBool.html)| Land platform. |
|platform/state_machine_event|[as2_srvs/SetPlatformStateMachineEvent]()| Send event to Platform State Machine. |
|platform/list_control_mode|[as2_srvs/ListControlModes]()| List available platform control modes. |

<h2 id="srv-controller">Controller</h2>

| Service name |  ROS service   | Description   |
| :----------- | :------------- | :------------ |
|controller/set_control_mode|[as2_srvs/SetControlMode]()| Set controller control mode. |
|controller/list_control_mode|[as2_srvs/ListControlModes]()| List available controller control modes. |

<h2 id="srv-motion-ref">Motion Reference</h2>

**_TBD_**

<h2 id="srv-gps">GPS</h2>

**_TBD_**

***

# Actions
<h2 id="act-behaviours">Behaviours</h2>

| Action name |  ROS action   | Description   |
| :---------- | :------------ | :------------ |
|TakeOffBehaviour|[as2_msgs/TakeOff]()| Do takeoff with a given height and speed. |
|GoToWaypointBahviour|[as2_msgs/GoToWaypoint]()| Go to a specific position with a given cruise speed and yaw mode. |
|FollowPathBahviour|[as2_msgs/FollowPath]()| Follow a given trajectory path. |
|LandBehaviour|[as2_msgs/Land]()| Do land with a given speed. |

***
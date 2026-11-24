**Sprint:** S2 · **Date tested:** 2026-11-24 · **Owner:** _to be assigned_

This page shows how the ROS 2 parts of the Picker simulation talk to each other, and which interface we use to make the robot move. Every output below was copied from a running sim.

## Test setup

| Item | Value |
|---|---|
| ROS distro | ROS 2 Humble (ros2cli 0.18.19) |
| Simulator | Gazebo Fortress |
| Host | Ubuntu 24.04 laptop, sim in Docker container `humble` |
| `ROS_DOMAIN_ID` | 42 |
| Launch | `ros2 launch picker_sim sim.launch.py` + `ros2 run picker_sim teleop` |

Setup and launch steps are in the [picker_sim README](https://github.com/SRH-AI-AUTOMATION-GARBAGE-PICKERS/The-garbage-picker/blob/main/src/picker_sim/README.md).

Every new terminal in the container needs this first:

```bash
docker exec -it humble bash
source /opt/ros/humble/setup.bash
source /root/ros2_ws/install/setup.bash
```

---

## 1. Nodes

```console
$ ros2 node list
/gz_bridge
/picker_teleop
/robot_state_publisher
/rviz
/scan_bridge
/transform_listener_impl_5e0ccb7e8e30
```

| Node | Package | Role |
|---|---|---|
| `/gz_bridge` | `ros_gz_bridge` | Passes `/clock`, `cmd_vel`, odometry and TF between Gazebo and ROS |
| `/scan_bridge` | `ros_gz_bridge` | Passes the LiDAR scan from Gazebo to ROS (a separate bridge so `frame_id` can be `lidar_frame`) |
| `/robot_state_publisher` | `robot_state_publisher` | Publishes the URDF and the fixed TF frames |
| `/picker_teleop` | `picker_sim` | Keyboard teleop that publishes velocity commands |
| `/rviz`, `/transform_listener_impl_*` | `rviz2` | Visualisation and its internal TF listener |

## 2. Topics and message types

```console
$ ros2 topic list -t
/clock [rosgraph_msgs/msg/Clock]
/controller/cmd_vel [geometry_msgs/msg/Twist]
/joint_states [sensor_msgs/msg/JointState]
/odom [nav_msgs/msg/Odometry]
/parameter_events [rcl_interfaces/msg/ParameterEvent]
/robot_description [std_msgs/msg/String]
/rosout [rcl_interfaces/msg/Log]
/scan_raw [sensor_msgs/msg/LaserScan]
/tf [tf2_msgs/msg/TFMessage]
/tf_static [tf2_msgs/msg/TFMessage]
```

The topics that matter for the Picker:

| Topic | Type | Publisher → Subscriber | Measured rate | Purpose |
|---|---|---|---|---|
| `/controller/cmd_vel` | `geometry_msgs/msg/Twist` | `picker_teleop` → `gz_bridge` | ~10–13 Hz (see note) | **Movement command** |
| `/odom` | `nav_msgs/msg/Odometry` | `gz_bridge` → rviz | 50.0 Hz | Robot pose and velocity (sim ground truth) |
| `/scan_raw` | `sensor_msgs/msg/LaserScan` | `scan_bridge` → rviz | 9.96 Hz | LiDAR, `frame_id: lidar_frame` |
| `/tf`, `/tf_static` | `tf2_msgs/msg/TFMessage` | `gz_bridge`, `robot_state_publisher` | | Frames `odom → base_footprint → base_link → lidar_frame / claw_link …` |
| `/clock` | `rosgraph_msgs/msg/Clock` | `gz_bridge` | | Sim time for `use_sim_time` |

Note: the teleop is supposed to publish at 20 Hz. We measured an average of 9.9–12.8 Hz, with gaps of up to 1.02 s between messages. That needs a separate look, because the planned 500 ms command watchdog (SR-03) would stop the robot during gaps like that.

### Rates and sample messages

```console
$ ros2 topic hz /odom
average rate: 50.002
	min: 0.020s max: 0.020s std dev: 0.00007s window: 52

$ ros2 topic hz /scan_raw
average rate: 9.963
	min: 0.097s max: 0.106s std dev: 0.00216s window: 11

$ ros2 topic hz /controller/cmd_vel
average rate: 9.853
	min: 0.050s max: 1.020s std dev: 0.21066s window: 20
average rate: 12.809

$ ros2 topic echo /scan_raw --once --field header
stamp:
  sec: 2444
  nanosec: 900000000
frame_id: lidar_frame

$ ros2 topic echo /odom --once --field pose.pose
position:
  x: 0.254711471199996
  y: -0.03431412984226243
  z: 0.0
orientation:
  x: -7.209166119019645e-16
  y: -2.7088484974610514e-14
  z: -0.02855020843631179
  w: 0.9995923597138201
```

### Movement message type

```console
$ ros2 interface show geometry_msgs/msg/Twist
# This expresses velocity in free space broken into its linear and angular parts.

Vector3  linear
	float64 x
	float64 y
	float64 z
Vector3  angular
	float64 x
	float64 y
	float64 z
```

The base is mecanum (holonomic), so it uses three fields. All are in the body frame:

| Field | Motion | Unit | SR-05 limit |
|---|---|---|---|
| `linear.x` | forward (+) / backward (−) | m/s | 0.3 |
| `linear.y` | strafe left (+) / right (−) | m/s | 0.3 |
| `angular.z` | turn left/CCW (+) / right/CW (−) | rad/s | 1.0 |

The base ignores the other fields.

## 3. Publish / subscribe test

A test message went to a separate topic, `/test_chatter`, so the robot could not move during the test.

**Terminal 1, subscriber:**

```console
$ ros2 topic echo /test_chatter std_msgs/msg/String
data: hello from picker
---
data: hello from picker
---
data: hello from picker
---
```

**Terminal 2, publisher:**

```console
$ ros2 topic pub -t 3 -r 1 /test_chatter std_msgs/msg/String "{data: hello from picker}"
publisher: beginning loop
publishing #1: std_msgs.msg.String(data='hello from picker')

publishing #2: std_msgs.msg.String(data='hello from picker')

publishing #3: std_msgs.msg.String(data='hello from picker')
```

**Result:** 3 messages sent, 3 received.

## 4. Movement-control interfaces

### What exists

The robot moves through one topic: **`/controller/cmd_vel` (`geometry_msgs/msg/Twist`)**.

The path a command takes:

```
picker_teleop (or any node / ros2 topic pub)
      │  /controller/cmd_vel  [geometry_msgs/msg/Twist]
      ▼
gz_bridge (ros_gz_bridge, remapped from /model/picker/cmd_vel)
      │  ignition.msgs.Twist
      ▼
Gazebo VelocityControl plugin on model "picker"  → base moves
      │
Gazebo OdometryPublisher plugin → /model/picker/odometry → gz_bridge → /odom (+ /tf)
```

The command link with its QoS:

```console
$ ros2 topic info -v /controller/cmd_vel
Type: geometry_msgs/msg/Twist

Publisher count: 1
Node name: picker_teleop
Endpoint type: PUBLISHER
QoS profile:
  Reliability: RELIABLE
  Durability: VOLATILE
  ...

Subscription count: 1
Node name: gz_bridge
Endpoint type: SUBSCRIPTION
QoS profile:
  Reliability: RELIABLE
  Durability: VOLATILE
  ...
```

The real robot uses the same topic name and type. Hiwonder's `odom_publisher_node.py` subscribes to `/controller/cmd_vel`, so code tested in the sim runs on the robot without remapping.

Manual drive command, for the sim only (SR-23):

```bash
ros2 topic pub -r 20 /controller/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.15}}"
# The base keeps the last command, so stop it explicitly:
ros2 topic pub --once /controller/cmd_vel geometry_msgs/msg/Twist "{}"
```

### What is missing

| Missing | How we checked | Impact |
|---|---|---|
| `ros2_control` / `controller_manager` | `ros2 service list \| grep controller` returns nothing | No standard controllers (e.g. `mecanum_drive_controller`). Movement uses the Gazebo VelocityControl plugin directly. |
| Action servers (e.g. Nav2 `navigate_to_pose`) | `ros2 action list` is empty | No goal-based navigation yet, only raw velocity |
| Arm / claw control | No joint command topics; `/joint_states` has no arm joints | The claw can't pick anything in the sim yet (SR-04, SR-20 can't be tested) |
| Command watchdog (SR-03) | Known limitation in README | The base keeps running the last Twist if the publisher dies |
| Speed limiter on the topic (SR-05) | Only the teleop clamps its output | Any other publisher can send any speed |

## 5. Acceptance criteria

| Criterion | Status | Evidence |
|---|---|---|
| ROS 2 nodes and topics can be inspected | ✅ | Sections 1–2 |
| A test message is published and received | ✅ | Section 3 |
| Relevant topic names and message types are documented | ✅ | Section 2 |
| Movement interfaces or missing controllers are identified | ✅ | Section 4 |

## Commands used

```bash
ros2 node list
ros2 node info /gz_bridge
ros2 topic list -t
ros2 topic info -v /controller/cmd_vel
ros2 topic hz /odom
ros2 topic echo /odom --once --field pose.pose
ros2 interface show geometry_msgs/msg/Twist
ros2 action list
ros2 service list | grep controller
ros2 topic pub -t 3 -r 1 /test_chatter std_msgs/msg/String "{data: hello from picker}"
ros2 topic echo /test_chatter std_msgs/msg/String
```
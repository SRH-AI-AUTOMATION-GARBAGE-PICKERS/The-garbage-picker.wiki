# ROS 2 (Robot Operating System 2)
 
## Table of contents
1. [What is ROS 2?](#1-what-is-ros-2)
2. [How ROS 2 works](#2-how-ros-2-works)
3. [Core concepts](#3-core-concepts)
4. [Distributions and Ubuntu versions](#4-distributions-and-ubuntu-versions)
5. [Our robot: Hiwonder ClawPi](#5-our-robot-hiwonder-clawpi)
6. [Gazebo and ROS 2](#6-gazebo-and-ros-2)
7. [Why only a few laptops run ROS 2](#7-why-only-a-few-laptops-run-ros-2)
8. [Team laptops](#8-team-laptops)
9. [Setup guide](#9-setup-guide)
10. [Useful commands](#10-useful-commands)
11. [Networking and ROS_DOMAIN_ID](#11-networking-and-ros_domain_id)
12. [Troubleshooting](#12-troubleshooting)
13. [Glossary](#13-glossary)
14. [Links](#14-links)
---
 
## 1. What is ROS 2?
 
ROS 2 is an **open-source robotics framework**: a collection of libraries, tools, and conventions for writing robot software. Despite the name, **it is not an operating system**. It runs on top of a normal OS (mainly Ubuntu Linux; Windows is supported on some releases; macOS is not properly supported).
 
It solves one core problem: a robot has many software parts (camera driver, motor controller, LiDAR, map builder, path planner, arm controller). ROS 2 lets each part be a **separate small program** that exchanges data with the others through a standard messaging system. You can swap, test, or reuse any part without rewriting the rest.
 
ROS 2 is the redesigned successor to ROS 1. It adds better real-time support, security, multi-robot support, and a maintained, cross-platform build system.
 
## 2. How ROS 2 works
 
ROS 2 is built in layers:
 
```
Your code (nodes in Python / C++)
        |
   ROS 2 client libraries   (rclpy for Python, rclcpp for C++)
        |
   rcl  (common C core)
        |
   rmw  (middleware interface)
        |
   DDS implementation       (e.g. Fast DDS, Cyclone DDS)
        |
   Network (UDP) / shared memory
        |
   Operating system (Ubuntu)
```
 
- **DDS** (Data Distribution Service) is the underlying communication standard. It handles **automatic discovery**: nodes on the same network find each other without a central server. (ROS 1 needed a central "master"; ROS 2 does not.)
- **rmw** lets ROS 2 swap DDS implementations without changing your code.
- Because discovery is automatic, **every machine on the same network and domain sees the others' nodes**. This is powerful and also the source of many problems (see [section 11](#11-networking-and-ros_domain_id)).
## 3. Core concepts
 
| Concept | What it is | Example |
|---|---|---|
| **Node** | A small program that does one job. | `camera_driver`, `lidar_node`, `motor_controller` |
| **Topic** | A named channel. Nodes *publish* messages to it and others *subscribe*. One-to-many, continuous data. | `/scan` (LiDAR), `/cmd_vel` (velocity commands), `/camera/image_raw` |
| **Message** | The data type sent over a topic. | `sensor_msgs/LaserScan`, `geometry_msgs/Twist` |
| **Service** | Request/response call. Used for quick, one-off requests. | "Reset odometry", "Set parameter" |
| **Action** | Long-running task with feedback and the ability to cancel. | "Navigate to point X", "Pick up object" |
| **Parameter** | A configuration value belonging to a node, changeable at runtime. | Max speed, camera resolution |
| **Package** | A folder of code, config, and metadata (`package.xml`). The unit of sharing. | `clawpi_description` |
| **Workspace** | A folder where you build your packages (`src/`, `build/`, `install/`, `log/`). | `~/ros2_ws` |
| **Launch file** | A Python/XML/YAML file that starts many nodes with their parameters at once. | `ros2 launch my_pkg sim.launch.py` |
| **colcon** | The build tool for ROS 2 workspaces. | `colcon build` |
| **TF2** | Keeps track of coordinate frames (where is the camera relative to the base? where is the base relative to the map?). | `map -> odom -> base_link -> camera_link` |
| **URDF / Xacro** | XML description of the robot body: links, joints, sensors. | Wheels, arm joints, LiDAR mount |
| **QoS** (Quality of Service) | Rules for delivery: reliable vs best-effort, history depth. **Publisher and subscriber QoS must be compatible** or no data flows. | Sensors usually use best-effort |
| **Lifecycle node** | A node with managed states (unconfigured, inactive, active). Used by Nav2. | |
| **rosbag (bag)** | Records and replays topic data. | `ros2 bag record /scan` |
| **RViz2** | 3D visualizer for robot state, sensors, maps, TF. It does **not** simulate physics. | |
 
**Typical data flow for a mobile robot:**
`LiDAR -> /scan -> SLAM node -> /map`, then `Nav2 planner -> /cmd_vel -> motor controller -> wheels`, while `wheel encoders -> /odom` and `TF2` ties the frames together.
 
## 4. Distributions and Ubuntu versions
 
ROS 2 releases ("distros") are named alphabetically. **Each distro targets specific operating systems**, and mixing them causes problems.
 
| Distro | Ubuntu | Released | End of life | Notes |
|---|---|---|---|---|
| **Humble Hawksbill** | 22.04 (Jammy) | May 2022 | May 2027 | LTS |
| **Jazzy Jalisco** | 24.04 (Noble) | May 2024 | May 2029 | LTS |
 
(Verify current dates and newer releases at https://docs.ros.org/en/rolling/Releases.html.)
 
**Key rules**
- A ROS 2 distro officially supports specific Ubuntu versions. **Humble does not officially support Ubuntu 24.04**, and **Jazzy does not support 22.04**.
- **Every machine in the system (robot and laptops) should run the same distro.** Different distros may not communicate correctly, and message definitions can differ.
- If a laptop's Ubuntu version doesn't match the needed distro, use **Docker** with the matching Ubuntu image.
**Our decision:** We use **ROS 2 Humble** (Ubuntu 22.04). **TODO:** confirm the ClawPi robot also runs Humble (check the manual, or run `printenv ROS_DISTRO` on the robot). All machines must match it.
 
**Catch:** our two laptops currently run **Ubuntu 24.04**, which Humble does not officially support. We therefore run Humble in **Docker** (an Ubuntu 22.04 container) on them, or reinstall/dual-boot Ubuntu 22.04. See [section 9](#9-setup-guide). Note Humble reaches end of life in **May 2027**.
 
## 5. Our robot: Hiwonder ClawPi
 
ClawPi is a **Raspberry Pi 5-based ROS 2 mobile manipulator**. From the vendor listing, it includes:
- Four-wheel **Mecanum chassis** with encoder motors (omnidirectional movement)
- **LiDAR** for mapping, SLAM, and navigation
- **Camera** on a pan-tilt mount
- **Robotic arm with gripper** for picking and transporting objects
- Support for ROS 2 learning, AI vision, and voice interaction (depending on kit)
Manual: https://wiki.hiwonder.com/projects/ClawPi/en/latest/docs/1.%20ClawPi%20User%20Manual.html
 
**Important:** the real robot runs its own ROS 2 on its **onboard Raspberry Pi 5**. The laptops are used for **development and simulation**, and can also connect to the robot over the network to monitor it (RViz2) or send commands.
 
**TODO (from manual):** ROS 2 distro on the robot, OS image, names of its main topics (`/cmd_vel`, `/scan`, camera, arm), and its URDF/description package.
 
## 6. Gazebo and ROS 2
 
### What Gazebo is
**Gazebo** is a **physics-based robot simulator**. It simulates a world (floors, walls, objects), the robot's body (wheels, arm joints), and its sensors (LiDAR, camera, IMU). It lets us test code **without the real robot**: safer, faster, and repeatable.
 
Naming warning:
- **Gazebo Classic** (e.g. Gazebo 11): the old simulator, being retired.
- **Gazebo** (formerly "Ignition", releases like Fortress and Harmonic): the current simulator. Use this one.
Use the Gazebo version recommended for our ROS 2 distro. For **Humble**, the default pairing is **Gazebo Fortress** (Harmonic can also be used but needs extra setup). **TODO:** confirm the pairing and package names at https://gazebosim.org/docs/latest/ros_installation/ and https://github.com/gazebosim/ros_gz.
 
### How they connect
Gazebo and ROS 2 are **separate programs**. They are linked by a **bridge** (`ros_gz_bridge`, part of the `ros_gz` packages) that translates between Gazebo's own messaging and ROS 2 topics.
 
```
+---------------------+      ros_gz_bridge      +------------------------+
|       Gazebo        | <---------------------> |   ROS 2 nodes          |
|  physics + world    |    /scan, /odom,        |  SLAM, Nav2, arm       |
|  simulated robot    |    /camera, /clock  ->  |  control, your code    |
|  and sensors        |    <- /cmd_vel          |                        |
+---------------------+                         +------------------------+
```
 
- Gazebo **publishes simulated sensor data** (LiDAR, camera, odometry) which the bridge exposes as ROS 2 topics.
- Your ROS 2 nodes **publish commands** (e.g. `/cmd_vel`), which the bridge passes to the simulated robot.
- The **same nodes** can run against the simulator or the real robot. Only the data source changes.
### What we need to simulate ClawPi
1. **A robot model:** a URDF/Xacro (and/or SDF) describing the chassis, wheels, LiDAR, camera, and arm. **TODO:** check whether Hiwonder provides a ClawPi description package; if not, we have to build or adapt one.
2. **Gazebo plugins** in that model for: differential/Mecanum drive, joint control for the arm, LiDAR, camera, IMU.
3. **A world file** (SDF): the environment (room, obstacles, objects to pick).
4. **A launch file** that starts Gazebo, spawns the robot, starts the bridge, `robot_state_publisher`, and RViz2.
5. **`use_sim_time:=true`** on all nodes, so they use Gazebo's clock (`/clock`) instead of the wall clock. Forgetting this is a very common cause of broken TF and navigation in simulation.
### Simulation vs real robot
 
| | Gazebo simulation | Real ClawPi |
|---|---|---|
| Runs on | Laptop | Raspberry Pi 5 |
| Sensor data from | Simulated plugins | Real hardware drivers |
| Risk | None | Can hit things, break the arm |
| Realism | Approximate (Mecanum friction, noise are hard to model) | Exact |
| Use for | Developing and testing logic, navigation, arm planning | Final validation |
 
**Rule:** a program that works in simulation is *probably* correct, not *proven*. Always test on the real robot at low speed before trusting it.
 
### Typical simulation workflow
1. Write or edit code in your workspace.
2. `colcon build`, then `source install/setup.bash`.
3. Launch Gazebo + robot + bridge.
4. Run your nodes (teleop, SLAM, Nav2, arm control).
5. Visualize in RViz2.
6. When stable, deploy to the robot and re-test.
## 7. Why only a few laptops run ROS 2
 
We deliberately use **only a few designated laptops** as our ROS 2 + Gazebo machines.
 
1. **ROS 2 is tied to one Ubuntu version.** Each distro supports specific Ubuntu releases (see section 4). Laptops on Windows or macOS are unreliable for ROS 2, and macOS on Apple Silicon is not a supported target.
2. **Version mismatch breaks the system.** The robot and every laptop must run the same distro. Fewer machines means one consistent, controlled setup.
3. **Gazebo is demanding.** Simulating a Mecanum base, LiDAR, camera, and arm needs a capable CPU, **16 GB+ RAM**, and ideally a dedicated GPU. Thin or ARM laptops run it slowly.
4. **Setup and support cost.** Installing and debugging ROS 2 takes real time. A few machines means one setup guide and a few people who can fix problems.
5. **Network crosstalk.** ROS 2 auto-discovers other machines on the network. Many laptops running nodes at once can interfere with each other and with the robot unless each uses a unique `ROS_DOMAIN_ID`.
6. **Reproducibility.** When a bug appears, we need to know the environment. Designated laptops keep that known.
**Everyone else is not blocked.** They can write code, review pull requests, use Docker, or ask a ROS 2 laptop owner to test their changes.
 
## 8. Team laptops
 
We use **two** laptops for ROS 2 Humble + Gazebo:
 
| # | Laptop | RAM | Host OS | How it runs Humble | ROS_DOMAIN_ID |
|---|---|---|---|---|---|
| 1 | Lenovo ThinkBook 15 G4 | 16 GB | Ubuntu 24.04 | Docker (Ubuntu 22.04 + Humble) | TBD |
| 2 | ASUS Zenbook 14 | 16 GB | Ubuntu 24.04 | Docker (Ubuntu 22.04 + Humble) | TBD |
 
No other team laptops are used for simulation. In particular, Macs (Apple Silicon/ARM) are not supported natively by ROS 2.
 
**TODO:** add owner, CPU, and GPU for each laptop. Confirm the Zenbook is x86 (Intel/AMD), not ARM.
 
## 9. Setup guide
 
We use **Humble**, which officially needs **Ubuntu 22.04**. Our laptops run Ubuntu 24.04, so choose one route:
 
- **Route A (recommended): Docker.** Run Humble inside an Ubuntu 22.04 container on the 24.04 host. See "Docker setup" below.
- **Route B: Native.** Install Ubuntu 22.04 (reinstall or dual-boot), then follow the steps below. Do not install Humble natively on 24.04; it is unsupported.
Official install page: https://docs.ros.org/en/humble/Installation.html
 
The steps below are for Ubuntu 22.04 (native, or inside the container).
 
1. **Check Ubuntu version:** `lsb_release -a`. It must say 22.04.
2. **Install ROS 2 Humble** following the official guide (desktop install includes RViz2).
3. **Source it** (add to `~/.bashrc`):
```bash
source /opt/ros/humble/setup.bash
```
4. **Install build tools:**
```bash
sudo apt install python3-colcon-common-extensions python3-rosdep
sudo rosdep init && rosdep update
```
5. **Install Gazebo and the ROS bridge.** Humble's default pairing is Gazebo Fortress. **TODO:** confirm exact package names in the `ros_gz` README (https://github.com/gazebosim/ros_gz), since Humble's binary packages use the older "ign" naming. Example:
```bash
sudo apt install ros-humble-ros-ign
```
6. **Create a workspace and build:**
```bash
mkdir -p ~/ros2_ws/src && cd ~/ros2_ws
# clone team repo into src/
rosdep install --from-paths src --ignore-src -y
colcon build --symlink-install
source install/setup.bash
```
7. **Set your unique domain ID** (add to `~/.bashrc`):
```bash
export ROS_DOMAIN_ID=<your number>
```
8. **Smoke test:** in two terminals run `ros2 run demo_nodes_cpp talker` and `ros2 run demo_nodes_cpp listener`. The listener should print messages.
**Docker setup (Route A).** Install Docker on the laptop, then run the Humble image with your workspace mounted and the display passed through so RViz2 and Gazebo windows open on your screen:
```bash
xhost +local:docker
docker run -it --rm --net=host \
  -e DISPLAY=$DISPLAY -e ROS_DOMAIN_ID=<your number> \
  -v /tmp/.X11-unix:/tmp/.X11-unix \
  -v ~/ros2_ws:/root/ros2_ws \
  osrf/ros:humble-desktop
```
Notes:
- `--net=host` lets the container see the robot and other machines on the network (needed for ROS 2 discovery).
- For GPU acceleration in Gazebo, extra flags are needed (NVIDIA Container Toolkit, or `--device /dev/dri` for Intel/AMD). **TODO:** the team should agree on one standard `docker run` command or a `Dockerfile` and keep it in the repo.
- Files outside the mounted folder are lost when the container stops (`--rm`).
## 10. Useful commands
 
```bash
ros2 node list                 # running nodes
ros2 topic list                # all topics
ros2 topic echo /scan          # print messages on a topic
ros2 topic hz /scan            # message rate
ros2 topic info /cmd_vel -v    # publishers/subscribers + QoS
ros2 service list              # services
ros2 action list               # actions
ros2 param list                # parameters
ros2 run <pkg> <executable>    # run one node
ros2 launch <pkg> <file>       # run a launch file
ros2 bag record -a             # record everything
ros2 doctor                    # check ROS 2 setup
ros2 run tf2_tools view_frames # draw the TF tree
colcon build --packages-select <pkg>
```
 
## 11. Networking and ROS_DOMAIN_ID
 
- Machines on the same network with the **same `ROS_DOMAIN_ID`** (default 0) see each other's nodes and topics.
- **Each person/laptop testing at the same time should use a different domain ID** (0-101 is the safe range) to avoid receiving each other's data or sending commands to the wrong robot.
- To have a laptop talk to the **real robot**, set the **same** domain ID as the robot, be on the same network, and the **same distro**.
- Some Wi-Fi networks block multicast, which breaks discovery. Use a dedicated router or wired connection if nodes can't see each other.
- To keep a node local only: `export ROS_LOCALHOST_ONLY=1`.
Domain ID assignments: see the table in section 8 (TODO).
 
## 12. Troubleshooting
 
| Problem | Likely cause | Fix |
|---|---|---|
| `ros2: command not found` | Environment not sourced | `source /opt/ros/humble/setup.bash` |
| Package not found after build | Workspace not sourced | `source install/setup.bash` |
| Can't see topics from another machine | Different `ROS_DOMAIN_ID`, firewall, or multicast blocked | Match domain IDs; check network |
| Seeing unexpected topics | Someone else on the same domain ID | Change your `ROS_DOMAIN_ID` |
| Subscriber gets no data | QoS mismatch | `ros2 topic info <topic> -v`; match QoS |
| Robot doesn't move in Gazebo | Bridge not running or wrong topic names | Check `ros2 topic list` and bridge config |
| TF or navigation errors in sim | Missing `use_sim_time:=true` | Set it on every node |
| Gazebo very slow | Weak GPU/integrated graphics, heavy world | Simpler world, lower sensor rates, use a stronger laptop |
| Gazebo/RViz window won't open in Docker | Display not passed through | Run `xhost +local:docker` and pass `DISPLAY` and `/tmp/.X11-unix` (see section 9) |
| Gazebo slow inside Docker | No GPU access in the container | Add GPU flags, or switch to native Ubuntu 22.04 |
| Nodes in Docker can't see the robot | Missing `--net=host` or wrong domain ID | Use `--net=host` and match the robot's `ROS_DOMAIN_ID` |
| Build errors about missing dependencies | Dependencies not installed | `rosdep install --from-paths src --ignore-src -y` |
| Messages/nodes behave oddly between machines | Different ROS 2 distros | Make all machines run the same distro |
 
## 13. Glossary
 
- **Distro:** a ROS 2 release (Humble, Jazzy...).
- **DDS:** middleware standard ROS 2 uses to send data and discover nodes.
- **Nav2:** the ROS 2 navigation stack (path planning, obstacle avoidance).
- **SLAM:** building a map while locating the robot in it, using LiDAR/camera.
- **MoveIt 2:** motion planning framework for robot arms.
- **Odometry (`/odom`):** estimate of robot position from wheel encoders/IMU.
- **SDF:** Simulation Description Format, Gazebo's native world/robot format.
- **URDF:** Unified Robot Description Format, ROS's robot model format.
- **Mecanum wheels:** wheels that allow sideways and diagonal driving.
- **LTS:** Long-Term Support release.
## 14. Links
 
- ROS 2 docs: https://docs.ros.org
- ROS 2 releases: https://docs.ros.org/en/rolling/Releases.html
- Gazebo docs: https://gazebosim.org/docs
- ROS-Gazebo integration (`ros_gz`): https://github.com/gazebosim/ros_gz
- Nav2: https://docs.nav2.org
- ClawPi manual: https://wiki.hiwonder.com/projects/ClawPi/en/latest/docs/1.%20ClawPi%20User%20Manual.html
- Team laptop list: [laptop.md](../laptop.md)
 
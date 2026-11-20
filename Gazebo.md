# ClawPi Simulation — Setup and Findings

This page explains how to show the Hiwonder ClawPi robot in a 3D simulator on your laptop, what works, and what doesn't work yet.

> **Before you start:** you need the ROS 2 Docker setup from the [ROS 2 Setup](ROS-2-Setup) page.

---

## Summary

**Short answer:** Hiwonder provides a 3D model of ClawPi, and we got it working in both RViz and Gazebo. However, the model is **"look only"**: the robot appears in the simulator, but it **cannot drive, move its claw, or use its sensors**. Making it move will need extra work (see [Next steps](#next-steps)).

| Question | Answer |
|---|---|
| Does Gazebo run? | ✅ Yes |
| Is there a ClawPi model? | ✅ Yes, in Hiwonder's official GitHub repository |
| Can we see the robot in 3D? | ✅ Yes, in RViz and in Gazebo |
| Can it drive in the simulator? | ❌ No |
| Can the claw move in the simulator? | ❌ No |
| Do the sensors work (LiDAR, camera)? | ❌ No |

---

## The tools, in simple words

| Tool | What it is |
|---|---|
| **RViz** | A **viewer**. It shows what the robot looks like. Nothing moves on its own, and there is no gravity. |
| **Gazebo** | A **simulator**. A virtual world with gravity and collisions. Robots in Gazebo behave like real ones, if they are set up for it. |
| **Robot model** | A set of files that describe the robot: its parts, how they connect, and its 3D shape. |

We use **Gazebo Fortress**, because it is the Gazebo version that officially goes together with our ROS 2 version (Humble).

---

## Setup

All commands below are typed **inside the container** (prompt `root@...`), unless it says **"on your laptop"**.

### Step 1 — Start the container with graphics card access

Gazebo needs your graphics card. If your container was not created with `--device /dev/dri`, recreate it (**on your laptop**):

```bash
docker rm -f ros2_humble
xhost +local:docker
docker run -it --name ros2_humble --network host --ipc host \
  --device /dev/dri \
  -e DISPLAY=$DISPLAY -e XDG_RUNTIME_DIR=/tmp/runtime-root \
  -v /tmp/.X11-unix:/tmp/.X11-unix -v ~/ros2_ws:/root/ros2_ws \
  osrf/ros:humble-desktop bash
```

Then, inside the container:

```bash
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
echo "export need_compile=True" >> ~/.bashrc
source ~/.bashrc
```

> ⚠️ The terminal where you ran `docker run` keeps the container alive. **Don't close it.** If the container stops, restart it **on your laptop** with `docker start -ai ros2_humble` (not `docker run`).

### Step 2 — Install Gazebo and the extra tools

```bash
apt update
apt install -y ros-humble-ros-gz ros-humble-xacro \
  ros-humble-joint-state-publisher-gui ros-humble-urdf-tutorial \
  ros-humble-nav2-common git-lfs
```

Check that Gazebo opens:

```bash
ign gazebo shapes.sdf
```

You should see a window with a box, a ball and a cylinder. Close it when done.

<!-- Screenshot: Gazebo with shapes -->

### Step 3 — Download the ClawPi files

```bash
cd ~/ros2_ws/src
git clone https://github.com/Hiwonder/ClawPi.git
cd ClawPi
git lfs install
git lfs pull
```

> **Why `git lfs pull`?** Hiwonder stores the robot's 3D shape files separately. A normal download only gets small placeholder files. This command downloads the real ones.

Check that it worked — the files should be several KB or MB, not ~130 bytes:

```bash
ls -lh src/simulations/clawpi_description/meshes/
```

### Step 4 — Prepare the robot model

```bash
cd ~/ros2_ws
colcon build --packages-select clawpi_description
source install/setup.bash
```

> Only build the `clawpi_description` part. The rest of Hiwonder's code is for the real robot's hardware and won't work on a laptop.

### Step 5 — Show the robot in RViz

```bash
ros2 launch clawpi_description display.launch.py
```

RViz opens and shows the full ClawPi robot.

<!-- Screenshot: ClawPi in RViz -->

Leave this running.

### Step 6 — Put the robot into Gazebo

Open **two new terminal tabs**. In each one, enter the container first (**on your laptop**):

```bash
docker exec -it ros2_humble bash
```

**Tab 2 — start Gazebo:**

```bash
export IGN_GAZEBO_RESOURCE_PATH=/root/ros2_ws/install/clawpi_description/share
ros2 launch ros_gz_sim gz_sim.launch.py gz_args:="empty.sdf -r"
```

> The first line tells Gazebo where to find the robot's 3D shape files. Without it, the robot is added but **invisible**.

**Tab 3 — add the robot:**

```bash
source ~/ros2_ws/install/setup.bash
ros2 run ros_gz_sim create -topic robot_description -name clawpi -z 0.1
```

The robot appears in the Gazebo world.

> **Can't see it?** The robot is small compared to the world (each grid square is 1 × 1 meter). In the list on the right, **right-click `clawpi` → "Move to"**, and the camera jumps to the robot. Don't make the robot bigger — that would make the simulation unrealistic.

<!-- Screenshot: ClawPi in Gazebo -->

### Stopping

Press `Ctrl+C` in each tab, then type `exit` in the first tab.

---

## Everyday use — getting back to the robot in Gazebo

You only do the setup above **once**. After that, use this section every time you want to open the simulation again.

### One-time shortcut (do this once)

This saves typing later. Inside the container:

```bash
echo "source ~/ros2_ws/install/setup.bash" >> ~/.bashrc
echo "export IGN_GAZEBO_RESOURCE_PATH=/root/ros2_ws/install/clawpi_description/share" >> ~/.bashrc
```

Now every new container terminal is ready to use straight away.

### Every time: 3 terminal tabs

**Tab 1 — start the container** (**on your laptop**):

```bash
xhost +local:docker
docker start -ai ros2_humble
```

Wait for the `root@...` prompt, then:

```bash
ros2 launch clawpi_description display.launch.py
```

➡️ RViz opens with the robot. **Don't close this tab** — it keeps the container running.

**Tab 2 — start Gazebo** (**on your laptop**):

```bash
docker exec -it ros2_humble bash
```

Wait for the `root@...` prompt, then:

```bash
ros2 launch ros_gz_sim gz_sim.launch.py gz_args:="empty.sdf -r"
```

➡️ Gazebo opens with an empty world.

**Tab 3 — add the robot** (**on your laptop**):

```bash
docker exec -it ros2_humble bash
```

Wait for the `root@...` prompt, then:

```bash
ros2 run ros_gz_sim create -topic robot_description -name clawpi -z 0.1
```

➡️ ClawPi appears in Gazebo. Right-click `clawpi` in the list on the right → **"Move to"** to find it.

### When you're done

1. Press `Ctrl+C` in Tab 3, Tab 2 and Tab 1.
2. Type `exit` in Tab 1. This stops the container.

Next time, start again from Tab 1.

### Quick check: where am I?

| Your prompt looks like | You are… | Use it for |
|---|---|---|
| `❯` or `yourname@...` | on your **laptop** | `docker` and `xhost` commands only |
| `root@...` | inside the **container** | `ros2`, `ign`, `colcon`, `apt` |

### If something goes wrong

| Problem | Fix |
|---|---|
| `ros2: command not found` | You're on your laptop, not in the container. Run `docker exec -it ros2_humble bash` first. |
| `container ... is not running` | Tab 1 was closed. Start again with `docker start -ai ros2_humble`. |
| `No such container: ros2_humble` | The container was deleted. Redo the full [Setup](#setup) from Step 1. |
| Gazebo or RViz window doesn't open (`cannot open display`) | Run `xhost +local:docker` **on your laptop**, then try again. Needed after every restart of the laptop. |
| Robot is invisible in Gazebo | Gazebo was started without `IGN_GAZEBO_RESOURCE_PATH`. Do the one-time shortcut above, then restart Gazebo (Tab 2) and add the robot again (Tab 3). |
| `KeyError: 'need_compile'` | Run `export need_compile=True`, or check that it's in `~/.bashrc` (Step 1). |

---

## Problems we found

These are things that are missing or don't work in Hiwonder's files. The fixes are already included in the setup steps above.

| # | Problem | What you see | Fix |
|---|---|---|---|
| 1 | **The 3D shape files are not downloaded by default.** They are stored separately on GitHub. | RViz shows only colored arrows, and an error says the files are "malformed". | Run `git lfs pull` (Step 3) |
| 2 | **The start files expect settings that only exist on the real robot.** | Error: `KeyError: 'need_compile'` | Set `need_compile=True` (Step 1) |
| 3 | **A required part is not listed by Hiwonder**, so it isn't installed automatically. | Error: `No module named 'nav2_common'` | Install `ros-humble-nav2-common` (Step 2) |
| 4 | **Gazebo can't find the robot's shape** unless you tell it where to look. | Robot is in the list but invisible | Set `IGN_GAZEBO_RESOURCE_PATH` in the Gazebo tab (Step 6) |
| 5 | **Most of Hiwonder's code is for the real robot only** (motors, camera, microphone, screen). | It fails to build on a laptop | Only build `clawpi_description` (Step 4) |

---

## Limitations — what doesn't work

### The robot can't move

Every connection between the robot's parts is **locked**. Gazebo treats the whole robot as **one solid block**. You can see this in Gazebo's list on the right: all parts are named `base_footprint_fixed_joint_lump__...` ("lump" = merged together).

- **Wheels:** the wheels are part of the body shape, not separate parts, so they can't turn.
- **Claw / arm:** the claw is one locked piece. The arm's 2 joints are not in the model.

### No sensors

The model has no simulated LiDAR, camera or IMU. The robot can't "see" anything in Gazebo.

### Gazebo version is getting old

Gazebo Fortress stopped receiving updates in **September 2026**. Our ROS 2 version (Humble) stops in **May 2027**. Both still work fine today, but the team should plan an upgrade (see below).

---

## Next steps

Suggested follow-up tasks:

1. **Make ClawPi drive in the simulator** — either split the wheels into separate parts, or add a simple "move the whole body" plugin.
2. **Make the claw move** — add the 2 arm joints to the model.
3. **Add sensors** — simulated LiDAR, camera and IMU.
4. **Decide on the long-term setup** — stay on Humble + Gazebo Fortress, or upgrade to the newer **Jazzy + Gazebo Harmonic** before we build more on top.

---

## Acceptance criteria

- [x] Gazebo launches successfully
- [x] Availability of a working ClawPi model is established — *a model exists, but it is view-only*
- [x] A compatible robot model is demonstrated — *ClawPi shown in RViz and Gazebo*
- [x] Setup instructions and limitations are documented — *this page*

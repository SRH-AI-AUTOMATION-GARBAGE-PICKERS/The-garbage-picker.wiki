<html><head></head><body><h1>ROS 2 and Gazebo Setup — Reproducible Guide</h1>
<p>This page explains how to set up ROS 2 and the Gazebo simulator on your laptop from scratch, how to check that everything works, and what to do when something breaks. It is the main setup page: the other simulation pages build on it.</p>
<h2>Summary</h2>
<p>Short answer: the ideal system is Ubuntu 22.04, where ROS 2 Humble can be installed directly. On any other Linux (we tested Ubuntu 24.04 and Arch), we run ROS 2 inside Docker, which gives you a small Ubuntu 22.04 inside your laptop. Everything after the Docker step is the same for everyone.</p>

Question | Answer
-- | --
Which ROS 2 version? | ROS 2 Humble
Which Gazebo version? | Gazebo Fortress (the official partner of Humble)
Do I need Ubuntu 22.04? | No. Ubuntu 22.04 is ideal, any Linux works with Docker
Does it work on Arch? | Yes (Docker)
Does it work on Windows / macOS? | Not tested
How long does setup take? | About 15–35 minutes, mostly downloading
Can I see the ClawPi robot? | Yes, in RViz and Gazebo (view only, see Limitations)


<h2>Limitations</h2>
<ul>
<li><strong>Tested on Linux only.</strong> Ubuntu 24.04 and Arch (Docker) and Ubuntu 22.04. Windows and macOS are untested.</li>
<li><strong>The ClawPi model is view only.</strong> All parts are merged into one solid block: the wheels don't turn, the claw doesn't move, and there are no simulated sensors (LiDAR, camera). Driving uses a workaround, see [[ClawPi Movement]].</li>
<li><strong>Hiwonder's repository isn't pinned.</strong> If Hiwonder changes it, these steps may break. Tested version: <em>TODO — paste the output of <code>git -C ~/ros2_ws/src/ClawPi rev-parse --short HEAD</code></em>.</li>
<li><strong>Support dates.</strong> ROS 2 Humble is supported until May 2027 (<a href="https://docs.ros.org/en/humble/Releases.html">ROS 2 releases</a>). Gazebo Fortress was originally supported until September 2026 (<a href="https://gazebosim.org/docs/fortress/how_to_guides/">Gazebo Fortress docs</a>), but in June 2026 the Gazebo team announced that Gazebo versions now keep the same end-of-life date as the ROS version they are paired with, also for older versions (<a href="https://discourse.openrobotics.org/t/new-release-cadence-for-gazebo-and-better-alignment-with-ros/55667">announcement</a>). Gazebo's installation page still lists Fortress as a currently supported version (<a href="https://gazebosim.org/docs/all/ros_installation">Gazebo docs</a>). Both work today; the team should still plan the move to ROS 2 Jazzy + Gazebo Harmonic before mid-2027.</li>
</ul>
<h2>Next steps</h2>
<ul>
<li>Make ClawPi drive realistically (turning wheels instead of the workaround).</li>
<li>Add simulated LiDAR and camera.</li>
<li>Test the setup on Windows/macOS if a team member needs it.</li>
<li>Decide when to upgrade to Jazzy + Harmonic.</li>
</ul>
<h2>Acceptance criteria (issue #17)</h2>
<ul>
<li>[x] Documentation is in the team wiki</li>
<li>[x] Required dependencies and versions are listed — Versions we use, Step 4</li>
<li>[ ] Another teammate can successfully follow the instructions — <em>name + date</em></li>
<li>[x] Known setup limitations are documented — Limitations</li>
</ul>
<h2>Sources</h2>
<ul>
<li><a href="https://docs.ros.org/en/humble/Releases/Release-Humble-Hawksbill.html">ROS 2 Humble release notes — supported platforms</a></li>
<li><a href="https://docs.ros.org/en/humble/Releases.html">ROS 2 releases and end-of-life dates</a></li>
<li><a href="https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html">ROS 2 Humble installation — Ubuntu (deb packages)</a></li>
<li><a href="https://gazebosim.org/docs/all/ros_installation">Gazebo: Installing Gazebo with ROS</a></li>
<li><a href="https://gazebosim.org/docs/fortress/how_to_guides/">Gazebo Fortress documentation</a></li>
<li><a href="https://discourse.openrobotics.org/t/new-release-cadence-for-gazebo-and-better-alignment-with-ros/55667">Gazebo: new release cadence and alignment with ROS (June 2026)</a></li>
<li><a href="https://discourse.openrobotics.org/t/gazebo-migration-guide-office-hours/48770">Gazebo migration guide &amp; office hours</a></li>
<li><a href="https://docs.docker.com/engine/install/ubuntu/">Docker: Install Docker Engine on Ubuntu</a></li>
<li><a href="https://docs.docker.com/engine/install/linux-postinstall/">Docker: Linux post-installation steps</a></li>
<li><a href="https://niklashargarter.github.io/gazebo-ros-setup/desktop-full-contents">osrf/ros humble-desktop-full image contents</a></li>
<li><a href="https://github.com/Hiwonder/ClawPi">Hiwonder ClawPi repository</a></li>
</ul></body></html># ROS 2 and Gazebo Setup — Reproducible Guide

This page explains how to set up ROS 2 and the Gazebo simulator on your laptop from scratch, how to check that everything works, and what to do when something breaks. It is the main setup page: the other simulation pages build on it.

## Summary

Short answer: the ideal system is Ubuntu 22.04, where ROS 2 Humble can be installed directly. On any other Linux (we tested Ubuntu 24.04 and Arch), we run ROS 2 inside Docker, which gives you a small Ubuntu 22.04 inside your laptop. Everything after the Docker step is the same for everyone.

| Question | Answer |
|---|---|
| Which ROS 2 version? | ROS 2 Humble |
| Which Gazebo version? | Gazebo Fortress (the official partner of Humble) |
| Do I need Ubuntu 22.04? | No. Ubuntu 22.04 is ideal, any Linux works with Docker |
| Does it work on Arch? | Yes (Docker) |
| Does it work on Windows / macOS? | Not tested |
| How long does setup take? | About 15–35 minutes, mostly downloading |
| Can I see the ClawPi robot? | Yes, in RViz and Gazebo (view only, see Limitations) |

## The tools, in simple words

| Tool | What it is |
|---|---|
| ROS 2 | The software that lets robot programs talk to each other (motors, sensors, our code) |
| Gazebo | A simulator: a virtual world with gravity and collisions, where we can test the robot without the real one |
| RViz | A viewer. Shows what the robot looks like and what its sensors see. No physics |
| Docker | A tool that runs a small separate Linux inside your laptop |
| Image | The "installer" Docker downloads: here, Ubuntu 22.04 with ROS 2 already installed |
| Container | The running copy of the image on your laptop. Our container is called `ros2_humble` |

## Why Ubuntu 22.04 and Humble?

ROS 2 Humble is officially built for Ubuntu 22.04. Its Tier 1 (fully supported) platforms are Ubuntu 22.04 and Windows 10; other systems get less or no support ([[Humble release notes](https://docs.ros.org/en/humble/Releases/Release-Humble-Hawksbill.html)](https://docs.ros.org/en/humble/Releases/Release-Humble-Hawksbill.html)). That is why other Linux systems use Docker: the container is Ubuntu 22.04, so ROS sees exactly the system it expects.

Gazebo Fortress is the version made to go with Humble. The Gazebo team marks Humble + Fortress as the recommended combination ([[Gazebo: Installing Gazebo with ROS](https://gazebosim.org/docs/all/ros_installation)](https://gazebosim.org/docs/all/ros_installation)) and advises sticking to the officially paired version ([[Gazebo migration guide post](https://discourse.openrobotics.org/t/gazebo-migration-guide-office-hours/48770)](https://discourse.openrobotics.org/t/gazebo-migration-guide-office-hours/48770)).

## Which system should I use?

| Your system | What to do | Status |
|---|---|---|
| Ubuntu 22.04 | Install ROS 2 directly (see "Ubuntu 22.04 without Docker" below) | Ideal |
| Ubuntu 24.04 | Docker (this guide) | Works, tested |
| Arch Linux | Docker (this guide) | Works, tested |
| Other Linux | Docker (this guide) | Should work |
| Windows / macOS | Docker Desktop | Not tested. Showing windows and ROS networking need extra setup |

## Hardware

| | Requirement |
|---|---|
| Processor | Intel or AMD (x86_64). ARM laptops not tested |
| Graphics | Intel or AMD: works out of the box. NVIDIA: needs extra setup (not covered) |
| Free disk space | About 10 GB (ROS image, Gazebo, ClawPi files) |
| RAM | 8 GB minimum, 16 GB recommended for Gazebo |

Tested laptops: see the [[Laptops]] page.

## Versions we use

| Component | Version |
|---|---|
| Laptop system | Ubuntu 24.04, Arch Linux (with Docker); Ubuntu 22.04 (without Docker) |
| Docker | 29.x |
| Docker image | `osrf/ros:humble-desktop-full` (Ubuntu 22.04 inside) |
| ROS 2 | Humble |
| Gazebo | Fortress (Ignition Gazebo 6) |
| ROS ↔ Gazebo connection | `ros-humble-ros-gz` |
| ClawPi model | [[Hiwonder/ClawPi](https://github.com/Hiwonder/ClawPi)](https://github.com/Hiwonder/ClawPi), package `clawpi_description` |

## Setup

All commands below are typed inside the container (prompt `root@...`), unless it says "on your laptop".

### Step 1 — Install Docker (on your laptop, once)

Ubuntu:

```bash
curl -fsSL https://get.docker.com | sudo sh
```

> This is Docker's official quick-install script, meant for development machines like ours ([[Docker docs](https://docs.docker.com/engine/install/ubuntu/)](https://docs.docker.com/engine/install/ubuntu/)).

Arch:

```bash
sudo pacman -S docker
sudo systemctl enable --now docker
```

All systems — let your user run Docker without `sudo`:

```bash
sudo usermod -aG docker $USER
```

Log out and back in (this is required for the change to work, see [[Docker post-install steps](https://docs.docker.com/engine/install/linux-postinstall/)](https://docs.docker.com/engine/install/linux-postinstall/)). Then check:

```bash
docker run hello-world
```

You should see `Hello from Docker!`.

### Step 2 — Create the container (on your laptop, once)

```bash
xhost +local:docker
docker pull osrf/ros:humble-desktop-full
mkdir -p ~/ros2_ws/src
docker run -it --name ros2_humble \
  --net=host --ipc=host \
  --device /dev/dri \
  -e DISPLAY=$DISPLAY \
  -e XDG_RUNTIME_DIR=/tmp/runtime-root \
  -v /tmp/.X11-unix:/tmp/.X11-unix \
  -v ~/ros2_ws:/root/ros2_ws \
  osrf/ros:humble-desktop-full bash
```

> Why `desktop-full`? It already contains ROS 2, RViz, the demo programs and Gazebo Fortress ([[image contents](https://niklashargarter.github.io/gazebo-ros-setup/desktop-full-contents)](https://niklashargarter.github.io/gazebo-ros-setup/desktop-full-contents)).

| Part of the command | Why |
|---|---|
| `--net=host` | ROS 2 can find other programs and, later, the real robot on the network |
| `--device /dev/dri` | Gazebo can use your graphics card |
| `-e DISPLAY`, `/tmp/.X11-unix` | Gazebo and RViz windows appear on your screen |
| `-v ~/ros2_ws:/root/ros2_ws` | Your code is saved on your laptop, not only in the container |

> **!!!! Run `docker run` only once.** It creates the container. Every other time use `docker start` (see Everyday use).

> Already have a container with another name (for example `ros_humble`)? Rename it instead of making a new one: `docker rename ros_humble ros2_humble`

### Step 3 — Set up ROS 2

```bash
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
echo "export need_compile=True" >> ~/.bashrc
source ~/.bashrc
```

The first line makes the `ros2` command work in every new terminal. The second is needed by Hiwonder's files (see Problems we found).

Check that it worked:

```bash
ros2 --help
ros2 topic list
```

`ros2 topic list` should show:

```
/parameter_events
/rosout
```

Check that programs can talk to each other. Tab 1:

```bash
ros2 run demo_nodes_cpp talker
```

Tab 2 (on your laptop: `docker exec -it ros2_humble bash`):

```bash
ros2 run demo_nodes_cpp listener
```

Tab 2 should print `I heard: [Hello World: 1]`, `2`, `3`… Stop both with Ctrl+C.

### Step 4 — Install Gazebo tools

```bash
apt update
apt install -y ros-humble-ros-gz ros-humble-xacro \
  ros-humble-joint-state-publisher-gui ros-humble-nav2-common git-lfs
```

| Package | Why |
|---|---|
| `ros-humble-ros-gz` | Connects ROS 2 with Gazebo; installs the Gazebo version recommended for Humble ([[Gazebo docs](https://gazebosim.org/docs/all/ros_installation)](https://gazebosim.org/docs/all/ros_installation)) |
| `ros-humble-xacro` | Builds the robot model from Hiwonder's files |
| `ros-humble-joint-state-publisher-gui` | Used by the ClawPi viewer |
| `ros-humble-nav2-common` | Needed by Hiwonder's files, but not listed by Hiwonder |
| `git-lfs` | Downloads the ClawPi 3D shape files |

Check that Gazebo opens:

```bash
ign gazebo shapes.sdf
```

You should see a window with a box, a ball and a cylinder. Close it.

> A long "Stack trace … Segmentation fault" message when you **close** Gazebo is a known bug. It is harmless if the window worked.

### Step 5 — Download the ClawPi model

```bash
cd ~/ros2_ws/src
git clone https://github.com/Hiwonder/ClawPi.git
cd ClawPi
git lfs install
git lfs pull
```

> Why `git lfs pull`? Hiwonder stores the 3D shape files separately. A normal download only gets small placeholder files.

Check: the files should be several KB or MB, not ~130 bytes:

```bash
ls -lh src/simulations/clawpi_description/meshes/
```

Build only the robot model:

```bash
cd ~/ros2_ws
colcon build --packages-select clawpi_description
```

> Only build `clawpi_description`. The rest of Hiwonder's code is for the real robot's hardware and fails on a laptop.

Make every new terminal ready to use:

```bash
echo "source ~/ros2_ws/install/setup.bash" >> ~/.bashrc
echo "export IGN_GAZEBO_RESOURCE_PATH=/root/ros2_ws/install/clawpi_description/share" >> ~/.bashrc
source ~/.bashrc
```

The second line tells Gazebo where the robot's 3D shapes are. Without it, the robot is added but invisible.

### Step 6 — Show ClawPi in RViz and Gazebo

Three tabs, all inside the container.

**Tab 1 — RViz:**

```bash
ros2 launch clawpi_description display.launch.py
```

RViz shows the ClawPi. Leave it running: this tab also gives the robot model to Gazebo.

**Tab 2 — Gazebo:**

```bash
ros2 launch ros_gz_sim gz_sim.launch.py gz_args:="empty.sdf -r"
```

Start Gazebo only once.

**Tab 3 — add the robot:**

```bash
ros2 run ros_gz_sim create -topic robot_description -name clawpi -z 0.1
```

> Can't see it? The robot is small. In the list on the right, right-click `clawpi` → "Move to".

To make the robot drive, see [[ClawPi Movement]].

## Ubuntu 22.04 without Docker

On Ubuntu 22.04 you can skip Docker:

1. Install ROS 2 Humble with the official guide: [[ROS 2 Humble — Ubuntu (deb packages)](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html). Choose `ros-humble-desktop-full`.
2. Continue from Step 3 of this page, with two differences:
    - put `sudo` before `apt`
    - use `$HOME` instead of `/root` in paths

## Everyday use

You only do the setup once. After that:

**Tab 1 (on your laptop):**

```bash
xhost +local:docker
docker start -ai ros2_humble
```

`xhost` is needed once after every laptop restart. Don't close this tab: it keeps the container running.

**Every extra tab (on your laptop):**

```bash
docker exec -it ros2_humble bash
```

When you're done: press Ctrl+C in every tab, then type `exit` in Tab 1.

## Quick check: where am I?

| Your prompt looks like | You are… | Use it for |
|---|---|---|
| `yourname@...$` | on your laptop | `docker` and `xhost` only |
| `root@...#` | inside the container | `ros2`, `ign`, `colcon`, `apt`, `git` |

## If something goes wrong

| Problem | Fix |
|---|---|
| `permission denied` on `docker` commands | Log out and back in after `usermod -aG docker` |
| `container name "/ros2_humble" is already in use` | The container already exists. Use `docker start -ai ros2_humble` |
| `No such container: ros2_humble` | Check the name with `docker ps -a`. Rename it, or redo Step 2 |
| `ros2: command not found` | You're on your laptop. Run `docker exec -it ros2_humble bash` first |
| `docker: command not found` | You're inside the container. Docker commands go on your laptop |
| `Could not open lock file … Permission denied` (apt) | You ran `apt` on your laptop. Enter the container first |
| `cannot open display`, no window appears | Run `xhost +local:docker` on your laptop |
| `XDG_RUNTIME_DIR not set` | Harmless warning (fixed by Step 2's command) |
| Gazebo window black or very slow | In the container: `export LIBGL_ALWAYS_SOFTWARE=1`, then try again |
| Segmentation fault when closing Gazebo | Known bug, harmless |
| RViz shows only colored arrows; "malformed" error | 3D files missing: `cd ~/ros2_ws/src/ClawPi && git lfs pull` |
| `KeyError: 'need_compile'` | `export need_compile=True` |
| `No module named 'nav2_common'` | `apt install -y ros-humble-nav2-common` |
| Build fails on Hiwonder packages | Build only `clawpi_description` (Step 5) |
| `clawpi` in the list but invisible | Gazebo started before `IGN_GAZEBO_RESOURCE_PATH` was set. Open a new tab, restart Gazebo, add the robot again |
| Robot never appears after `create` | Tab 1 (RViz) isn't running |
| Two Gazebo windows | You started it twice. Ctrl+C in one |
| `Waiting for at least 1 matching subscription(s)` | Nothing is listening to that topic yet. Start the receiving program first |
| `ros2 node list` empty after changing Wi-Fi | `ros2 daemon stop && ros2 daemon start` |

## Problems we found

These are things missing or broken in Hiwonder's files. The fixes are already in the steps above.

| # | Problem | What you see | Fix |
|---|---|---|---|
| 1 | 3D shape files are stored separately on GitHub | RViz shows only arrows, "malformed" error | `git lfs pull` (Step 5) |
| 2 | Start files expect a setting that only exists on the real robot | `KeyError: 'need_compile'` | `need_compile=True` (Step 3) |
| 3 | A required part isn't listed by Hiwonder | `No module named 'nav2_common'` | Install `ros-humble-nav2-common` (Step 4) |
| 4 | Gazebo doesn't know where the 3D shapes are | Robot in the list but invisible | `IGN_GAZEBO_RESOURCE_PATH` (Step 5) |
| 5 | Most of Hiwonder's code is for the real robot only | Build fails on a laptop | Build only `clawpi_description` (Step 5) |

## Limitations

- **Tested on Linux only.** Ubuntu 24.04 and Arch (Docker) and Ubuntu 22.04. Windows and macOS are untested.
- **The ClawPi model is view only.** All parts are merged into one solid block: the wheels don't turn, the claw doesn't move, and there are no simulated sensors (LiDAR, camera). Driving uses a workaround, see [[ClawPi Movement]].
- **Hiwonder's repository isn't pinned.** If Hiwonder changes it, these steps may break. Tested version: _TODO — paste the output of `git -C ~/ros2_ws/src/ClawPi rev-parse --short HEAD`_.
- **Support dates.** ROS 2 Humble is supported until May 2027 ([[ROS 2 releases](https://docs.ros.org/en/humble/Releases.html)](https://docs.ros.org/en/humble/Releases.html)). Gazebo Fortress was originally supported until September 2026 ([[Gazebo Fortress docs](https://gazebosim.org/docs/fortress/how_to_guides/)](https://gazebosim.org/docs/fortress/how_to_guides/)), but in June 2026 the Gazebo team announced that Gazebo versions now keep the same end-of-life date as the ROS version they are paired with, also for older versions ([[announcement](https://discourse.openrobotics.org/t/new-release-cadence-for-gazebo-and-better-alignment-with-ros/55667)](https://discourse.openrobotics.org/t/new-release-cadence-for-gazebo-and-better-alignment-with-ros/55667)). Gazebo's installation page still lists Fortress as a currently supported version ([[Gazebo docs](https://gazebosim.org/docs/all/ros_installation)](https://gazebosim.org/docs/all/ros_installation)). Both work today; the team should still plan the move to ROS 2 Jazzy + Gazebo Harmonic before mid-2027.

## Next steps

- Make ClawPi drive realistically (turning wheels instead of the workaround).
- Add simulated LiDAR and camera.
- Test the setup on Windows/macOS if a team member needs it.
- Decide when to upgrade to Jazzy + Harmonic.

## Acceptance criteria (issue #17)

- [x] Documentation is in the team wiki
- [x] Required dependencies and versions are listed — Versions we use, Step 4
- [ ] Another teammate can successfully follow the instructions — _name + date_
- [x] Known setup limitations are documented — Limitations

## Sources

- [[ROS 2 Humble release notes — supported platforms](https://docs.ros.org/en/humble/Releases/Release-Humble-Hawksbill.html)](https://docs.ros.org/en/humble/Releases/Release-Humble-Hawksbill.html)
- [[ROS 2 releases and end-of-life dates](https://docs.ros.org/en/humble/Releases.html)](https://docs.ros.org/en/humble/Releases.html)
- [[ROS 2 Humble installation — Ubuntu (deb packages)](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)
- [[Gazebo: Installing Gazebo with ROS](https://gazebosim.org/docs/all/ros_installation)](https://gazebosim.org/docs/all/ros_installation)
- [[Gazebo Fortress documentation](https://gazebosim.org/docs/fortress/how_to_guides/)](https://gazebosim.org/docs/fortress/how_to_guides/)
- [[Gazebo: new release cadence and alignment with ROS (June 2026)](https://discourse.openrobotics.org/t/new-release-cadence-for-gazebo-and-better-alignment-with-ros/55667)](https://discourse.openrobotics.org/t/new-release-cadence-for-gazebo-and-better-alignment-with-ros/55667)
- [[Gazebo migration guide & office hours](https://discourse.openrobotics.org/t/gazebo-migration-guide-office-hours/48770)](https://discourse.openrobotics.org/t/gazebo-migration-guide-office-hours/48770)
- [[Docker: Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)](https://docs.docker.com/engine/install/ubuntu/)
- [[Docker: Linux post-installation steps](https://docs.docker.com/engine/install/linux-postinstall/)](https://docs.docker.com/engine/install/linux-postinstall/)
- [[osrf/ros humble-desktop-full image contents](https://niklashargarter.github.io/gazebo-ros-setup/desktop-full-contents)](https://niklashargarter.github.io/gazebo-ros-setup/desktop-full-contents)
- [[Hiwonder ClawPi repository](https://github.com/Hiwonder/ClawPi)](https://github.com/Hiwonder/ClawPi)
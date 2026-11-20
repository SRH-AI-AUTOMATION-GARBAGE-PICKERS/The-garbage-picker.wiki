# ROS 2 Humble Development Environment Setup — Team Picker

This guide sets up **ROS 2 Humble** inside **Docker** so every team member works in the same environment, regardless of their host OS version.

> **Why Docker?** ROS 2 Humble's official packages only support **Ubuntu 22.04 (Jammy)**. On Ubuntu 24.04 (Noble), `apt install ros-humble-desktop` fails with `Unable to locate package`. Running Humble in a container avoids reinstalling the OS and keeps everyone's setup identical.

---

## Table of Contents

1. [Requirements](#1-requirements)
2. [Install Docker](#2-install-docker)
3. [Get the ROS 2 Image and Create the Container](#3-get-the-ros-2-image-and-create-the-container)
4. [Configure the ROS Environment](#4-configure-the-ros-environment)
5. [Verify the Installation](#5-verify-the-installation)
6. [Daily Usage](#6-daily-usage)
7. [Troubleshooting](#7-troubleshooting)
8. [Optional: Dockerfile + Docker Compose](#8-optional-dockerfile--docker-compose)

---

## 1. Requirements

- Ubuntu 24.04 (tested) or another Linux distribution with Docker
- ~5 GB free disk space (the ROS image is ~1–2 GB, plus your workspace)
- `sudo` access
- Internet connection

Check your Ubuntu version:

```bash
lsb_release -a
```

---

## 2. Install Docker

### 2.1 Add Docker's official repository and install Docker Engine

```bash
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

> **Note:** If Ubuntu's own `docker.io` package was installed before, this step removes it and replaces it with `docker-ce`. This can leave the Docker service stopped — see step 2.3.

### 2.2 Allow your user to run Docker without `sudo`

```bash
sudo usermod -aG docker $USER
```

Then **log out and log back in** (or run `newgrp docker` to apply it in the current terminal only).

### 2.3 Make sure the Docker service is running

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now containerd docker.socket docker.service
systemctl status docker --no-pager
```

You should see `Active: active (running)`. `enable --now` starts Docker immediately **and** on every boot.

### 2.4 Verify Docker

```bash
docker --version
docker run hello-world
```

Expected: `Hello from Docker! This message shows that your installation appears to be working correctly.`

---

## 3. Get the ROS 2 Image and Create the Container

### 3.1 Pull the image

```bash
docker pull osrf/ros:humble-desktop
```

> **Use `osrf/ros:humble-desktop`, not `ros:humble`.** The plain `ros:humble` image is a minimal base install and does **not** include the demo nodes (`demo_nodes_cpp`, `demo_nodes_py`) or GUI tools like RViz.

### 3.2 Create the workspace folder and allow GUI access

```bash
mkdir -p ~/ros2_ws/src
xhost +local:docker
```

### 3.3 Create and start the container

```bash
docker run -it \
  --name ros2_humble \
  --network host \
  --ipc host \
  -e DISPLAY=$DISPLAY \
  -v /tmp/.X11-unix:/tmp/.X11-unix \
  -v ~/ros2_ws:/root/ros2_ws \
  osrf/ros:humble-desktop \
  bash
```

Your prompt changes to `root@<hostname>:/#` — you are now inside the container.

| Flag | Purpose |
|---|---|
| `--name ros2_humble` | Gives the container a fixed name so you can reopen it later instead of creating a new one |
| `--network host` | Shares the laptop's network so ROS 2 node discovery (DDS) works normally, including with other machines/robots |
| `--ipc host` | Shares memory with the host; avoids DDS shared-memory communication issues |
| `-e DISPLAY=$DISPLAY` | Tells GUI apps (RViz, rqt) which screen to draw on |
| `-v /tmp/.X11-unix:/tmp/.X11-unix` | Gives the container access to the display server |
| `-v ~/ros2_ws:/root/ros2_ws` | Shares your workspace folder between laptop and container — your code survives even if the container is deleted |
| `osrf/ros:humble-desktop` | The image to use |
| `bash` | Start an interactive shell |

---

## 4. Configure the ROS Environment

Inside the container, run:

```bash
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

**What this does:**

- `/opt/ros/humble/setup.bash` is a script shipped with ROS. It sets environment variables (`PATH`, `AMENT_PREFIX_PATH`, `PYTHONPATH`, `LD_LIBRARY_PATH`, `ROS_DISTRO`, …) so the shell can find the `ros2` command and installed ROS packages.
- `source` runs it in the **current** shell so the variables persist (running it with `bash setup.bash` would set them in a child shell that immediately exits).
- `echo ... >> ~/.bashrc` appends the line to `.bashrc`, so **every new shell** sets up ROS automatically. (Use `>>`, not `>` — a single `>` overwrites the whole file.)
- `source ~/.bashrc` applies it to the current terminal right away.

**Why it's needed in Docker:** the image's entrypoint sources ROS only for the first shell started by `docker run`. Shells opened with `docker exec` skip the entrypoint and would otherwise fail with `ros2: command not found`.

> ⚠️ This `.bashrc` lives **inside the container** (`/root/.bashrc`). If you delete the container (`docker rm ros2_humble`), you must repeat this step — or use the Dockerfile in [section 8](#8-optional-dockerfile--docker-compose).

Check that it worked:

```bash
env | grep -E 'ROS|AMENT'
```

You should see `ROS_DISTRO=humble`, `ROS_VERSION=2`, and others.

---

## 5. Verify the Installation

### 5.1 ROS 2 command-line tools

```bash
ros2 --help
```

Expected: a help text listing commands such as `action`, `bag`, `node`, `run`, `topic`, …

```bash
ros2 topic list
```

Expected:

```
/parameter_events
/rosout
```

### 5.2 Publisher / subscriber demo

The `talker` and `listener` nodes are **pre-installed example packages** that come with the `humble-desktop` image (source: the `ros2/demos` repository). You can confirm this with:

```bash
ros2 pkg list | grep demo_nodes
ros2 pkg executables demo_nodes_cpp
```

**Terminal 1** (inside the container) — start the publisher (C++):

```bash
ros2 run demo_nodes_cpp talker
```

**Terminal 2** — open a second shell in the same container:

```bash
docker exec -it ros2_humble bash
```

Wait for the `root@...:/#` prompt, **then** start the subscriber (Python):

```bash
ros2 run demo_nodes_py listener
```

Expected output:

```
# Terminal 1 (talker)
[INFO] [...] [talker]: Publishing: 'Hello World: 1'
[INFO] [...] [talker]: Publishing: 'Hello World: 2'

# Terminal 2 (listener)
[INFO] [...] [listener]: I heard: [Hello World: 1]
[INFO] [...] [listener]: I heard: [Hello World: 2]
```

Using a C++ publisher with a Python subscriber also confirms both client libraries (`rclcpp` and `rclpy`) work.

**Optional — Terminal 3:** while both are running, `ros2 topic list` should now also show `/chatter`.

Stop the nodes with `Ctrl+C`.

### 5.3 Acceptance criteria checklist

- [ ] `ros2 --help` executes successfully
- [ ] `ros2 topic list` executes without setup errors
- [ ] Publisher and subscriber successfully exchange messages
- [ ] Setup instructions are documented (this file)

<!-- Add screenshot here, e.g.: ![talker and listener](docs/img/talker-listener.png) -->

---

## 6. Daily Usage

| Task | Command (run on the laptop) |
|---|---|
| Start the container again (e.g. after reboot) | `docker start -ai ros2_humble` |
| Open an additional terminal in the container | `docker exec -it ros2_humble bash` |
| Allow GUI windows (needed after every reboot) | `xhost +local:docker` |
| Stop the container | `docker stop ros2_humble` |
| Check if the container exists / is running | `docker ps -a` |

**Where to put code:** put your ROS packages in `~/ros2_ws/src` on the laptop. The folder is shared with the container at `/root/ros2_ws`, so you can edit with your normal editor (e.g. VS Code) and build inside the container:

```bash
cd /root/ros2_ws
colcon build
source install/setup.bash
```

**GUI test:** `ros2 run rviz2 rviz2` inside the container should open an RViz window.

> 💡 **Tip:** Run interactive commands such as `docker exec -it ... bash` on their own and wait for the new prompt before typing the next command. Pasting several lines at once can cause the following lines to be lost.

---

## 7. Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| `Unable to locate package ros-humble-desktop` | Humble debs only exist for Ubuntu 22.04 | Use the Docker setup in this guide |
| `Cannot connect to the Docker daemon at unix:///var/run/docker.sock` | Docker service is not running (common after the `docker.io` → `docker-ce` replacement; install log shows `Could not execute systemctl`) | `sudo systemctl daemon-reload && sudo systemctl enable --now containerd docker.socket docker.service` |
| `permission denied while trying to connect to the Docker daemon socket` | User not in the `docker` group yet | `sudo usermod -aG docker $USER`, then log out and back in |
| `ros2: command not found` | Shell has not sourced the ROS setup script | Check `grep setup.bash ~/.bashrc` inside the container; redo [section 4](#4-configure-the-ros-environment) |
| `Package 'demo_nodes_cpp' not found` | Wrong image (`ros:humble` instead of `osrf/ros:humble-desktop`) | Recreate the container from `osrf/ros:humble-desktop` |
| Listener prints nothing | Command didn't actually run (pasted together with `docker exec`), or different `ROS_DOMAIN_ID` | Type the listener command at the container prompt; check `echo $ROS_DOMAIN_ID` matches in both terminals |
| Seeing other people's topics on university Wi-Fi | Multiple ROS users on the same network with the same domain ID | Each person sets a unique ID, e.g. `echo "export ROS_DOMAIN_ID=42" >> ~/.bashrc` |
| `cannot open display` / RViz won't start | X11 access reset after reboot | Run `xhost +local:docker` on the laptop |
| `Conflict. The container name "/ros2_humble" is already in use` | Container already exists | Use `docker start -ai ros2_humble` instead of `docker run`, or remove it with `docker rm ros2_humble` |
| `nftables ... error` lines in `systemctl status docker` | Informational (`level=info`) — Docker tries to clean up firewall rules that don't exist | Safe to ignore |

---

## 8. Optional: Dockerfile + Docker Compose

Instead of typing the long `docker run` command and configuring `.bashrc` by hand, add these two files to the repository. Everyone then gets an identical, pre-configured environment.

**`Dockerfile`**

```dockerfile
FROM osrf/ros:humble-desktop

# Source ROS automatically in every shell (including docker exec)
RUN echo "source /opt/ros/humble/setup.bash" >> /root/.bashrc

WORKDIR /root/ros2_ws
```

**`compose.yaml`**

```yaml
services:
  ros2:
    build: .
    image: team-picker/ros2-humble
    network_mode: host
    ipc: host
    environment:
      - DISPLAY=${DISPLAY}
    volumes:
      - /tmp/.X11-unix:/tmp/.X11-unix
      - ${HOME}/ros2_ws:/root/ros2_ws
    stdin_open: true
    tty: true
    command: bash
```

**Usage** (from the folder containing both files):

```bash
xhost +local:docker
docker compose up -d --build     # build the image and start the container in the background
docker compose exec ros2 bash    # open a shell (repeat for more terminals)
docker compose down              # stop and remove the container (code in ~/ros2_ws is kept)
```

With this setup, [sections 3.3 and 4](#33-create-and-start-the-container) are no longer needed.

---

## References

- ROS 2 Humble documentation: https://docs.ros.org/en/humble/
- Docker Engine install for Ubuntu: https://docs.docker.com/engine/install/ubuntu/
- OSRF ROS Docker images: https://hub.docker.com/r/osrf/ros
- ROS 2 demo nodes source: https://github.com/ros2/demos

# Stop command test (simulation)

**Issue:** #16 Verify robot stopping behavior in simulation · **Sprint:** S2 · **Date:** 2026-11-24
**Setup:** `picker_sim` 0.3.0, ROS 2 Humble + Gazebo Fortress in Docker (Ubuntu 24.04 laptop)

## The stop command

```bash
ros2 run picker_sim stop
```

The robot has no separate stop function in software. The base (sim and real ClawPi) keeps executing the last `geometry_msgs/Twist` it got on `/controller/cmd_vel`. Stopping means sending a Twist with all zeros.

`stop` waits until the base is subscribed to the topic, sends one zero Twist and exits.
- It waits because a freshly started node needs a moment to discover the robot. A message sent before that is dropped without an error.
- One message is enough, because `/controller/cmd_vel` uses RELIABLE delivery on both ends (checked with `ros2 topic info -v /controller/cmd_vel`).
- If nothing is listening after 2 s, it prints an error and exits with code 1, so a failed stop is never silent.

This is a protective stop in software, not an e-stop (SR-02).

## How we tested

```bash
# terminal 1
ros2 launch picker_sim sim.launch.py
# terminal 2 (teleop closed)
ros2 run picker_sim stop_test
```

`stop_test` drives straight for 2 s, sends the stop, then watches `/odom` for 1.5 s. It does this 5 times at 0.15 m/s (50 % of SR-05) and 5 times at 0.3 m/s (the SR-05 maximum). Runs alternate forward and backward, so the robot stays in the middle of the test area.

Per run it measures:
- **stop time:** wall time from sending the stop until the `/odom` speed drops below 5 mm/s and stays there
- **distance:** how far the robot travels after the stop
- **stays stopped:** whether it moves again in the 1.5 s afterwards

A run passes if the robot stops, stays stopped, and travels no more than 0.15 m (SR-13).

## Results

| Run | Command (m/s) | Speed at stop (m/s) | Stop time (ms) | Distance (cm) | Stays stopped | Result |
|---|---|---|---|---|---|---|
| 1 | +0.15 | 0.150 | 30 | 0.2 | yes | PASS |
| 2 | -0.15 | 0.150 | 15 | 0.1 | yes | PASS |
| 3 | +0.15 | 0.150 | 30 | 0.2 | yes | PASS |
| 4 | -0.15 | 0.150 | 25 | 0.3 | yes | PASS |
| 5 | +0.15 | 0.150 | 15 | 0.1 | yes | PASS |
| 6 | -0.30 | 0.300 | 14 | 0.2 | yes | PASS |
| 7 | +0.30 | 0.300 | 25 | 0.5 | yes | PASS |
| 8 | -0.30 | 0.300 | 15 | 0.2 | yes | PASS |
| 9 | +0.30 | 0.300 | 29 | 0.4 | yes | PASS |
| 10 | -0.30 | 0.300 | 15 | 0.2 | yes | PASS |

**10/10 runs passed.** Stop time 14-30 ms, stop distance 0.1-0.5 cm.

Demonstration recording: TODO (link)

## Unexpected behaviour and delays

- **The sim stops almost instantly.** The base is moved by Gazebo's VelocityControl, with no wheels, friction or inertia. The 14-30 ms is mostly ROS/Gazebo message delay, about one or two `/odom` samples at 50 Hz. The real robot will need longer and more distance, so SR-13 (≤ 0.15 m from 0.3 m/s) still has to be measured on the real robot (V4 in the safety requirements).
- **The teleop overrides the stop.** While a key is held, the teleop sends motion 20 times a second, so a stop from another terminal holds for at most 50 ms. Release the keys or close the window.
- **The teleop also fights other programs when idle.** With no key held it sends zero 20 times a second, so a script driving the robot gets stopped every 50 ms. Close the teleop before running `stop_test` or other drive scripts.
- **`ros2 topic pub --once` can lose the stop.** It can publish before discovery finishes. Use `ros2 run picker_sim stop`, or `ros2 topic pub -w 1 --once ...`, which waits for a subscriber.
- **No watchdog yet (SR-03).** If the node driving the robot crashes without sending zero, the robot keeps moving until someone runs `stop`. The safety node will add the 500 ms timeout.

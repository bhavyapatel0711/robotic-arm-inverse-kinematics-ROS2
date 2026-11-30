# Robotic Arm Inverse Kinematics ROS2

A Gazebo tabletop manipulator controlled by `gz_ros2_control` and a joint trajectory controller. The Python inverse-kinematics node converts a target tool position into shoulder, elbow, wrist and gripper joint commands.

Completed as part of [WinteROS 2025](https://gymkhana.iitb.ac.in/instiapp/event/winteros-bootcamp--electronics-and-robotics-club-c538d1c6), a ROS bootcamp conducted by the Electronics and Robotics Club (ERC), IIT Bombay. Package and model provenance is documented in [Attribution](docs/ATTRIBUTION.md).

![Arm moved to an inverse-kinematics pose above the tabletop](docs/evidence/arm-ik-pose.png)

This screenshot was captured after the standalone `inverse_kinematics` node published its joint target. Gazebo reported `arm_controller` configured and active. The image demonstrates the posed arm, not an autonomous object pickup; the complete pickup is documented in the separate final-project repository.

## Included packages

- `src/erc_ros2_simple_arm`: arm model, tabletop world, controllers and Gazebo launch.
- `src/erc_ros2_simple_arm_py`: IK calculation, joint-command example and pickup-development node.
- `models/`: offline tabletop objects referenced by the world.

This is an independent ROS workspace. [ROS2 Autonomous Pickup and Exploration](https://github.com/bhavyapatel0711/ROS2-autonomous-pickup-and-exploration) reuses the arm Python package with a different integrated robot model and launch.

## Requirements and build

Ubuntu 24.04, [ROS 2 Jazzy](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html), [Gazebo Harmonic](https://gazebosim.org/docs/harmonic/install_ubuntu/), and a desktop/VNC display.

```bash
bash scripts/bootstrap_ubuntu.sh
source scripts/env.sh
```

## Run

Terminal 1:

```bash
source scripts/env.sh
ros2 launch erc_ros2_simple_arm spawn_robot.launch.py rviz:=false
```

Wait for `arm_controller` to become active. Terminal 2:

```bash
source scripts/env.sh
ros2 run erc_ros2_simple_arm_py inverse_kinematics
```

The example IK node repeatedly publishes a trajectory for its sample target. Stop Terminal 2, then Terminal 1, with Ctrl+C. The IK calculation is in `src/erc_ros2_simple_arm_py/erc_ros2_simple_arm_py/inverse_kinematics.py`.

## Evidence and provenance

- [Arm IK screenshot](docs/evidence/arm-ik-pose.png).
- [Upstream credit and model note](docs/ATTRIBUTION.md).


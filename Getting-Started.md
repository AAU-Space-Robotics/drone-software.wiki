# Getting Started

This page gives the shortest path to a working setup for development and basic operation.

## Preconditions

- Ubuntu host with ROS 2 Jazzy installed
- Access to this repository
- Access to AAU Space Robotics forks for PX4 and px4_msgs

## Bring-Up Order (Physical System)

Use this order for first-time physical bring-up (Jetson Orin baseline):

1. [Physical Drone Setup](Physical-Drone-Setup)
2. [FCU Setup](FCU-Setup)
3. [Onboard PC Setup (Jetson)](Physical-Setup-Jetson-Orin-Draft)

## 1. Clone Repository

```bash
git clone https://github.com/AAU-Space-Robotics/drone-software.git
cd drone-software
```

## 2. Run Setup Script

For development machine and simulation support:

```bash
./setup/setup_workspace.sh
```

For primary onboard Jetson Orin setup (recommended):

```bash
./setup/setup_workspace_jetson.sh
```

Raspberry Pi 5 setup is now legacy and kept only for archival/reference purposes:

```bash
./setup/setup_workspace_pi.sh  # legacy
```

If you get a permission error, run the script with:

```bash
bash setup/setup_workspace.sh
```

## Setup Time Expectations

Both setup scripts can take a long time to finish.

- Development machine + simulation script can be slow because it installs and builds simulation dependencies.
- Jetson Orin setup can also be slow because it installs GPU drivers and other hardware-dependent packages.
- The Pi setup is legacy and does not include simulation support.
- Running development in WSL is possible but not recommended for simulation-heavy work. Expect additional lag and overhead compared to a native Linux setup.

## 3. Build Workspace

```bash
colcon build
source install/setup.bash
```

## 4. Launch

Physical drone:

```bash
ros2 launch thyra thyra.launch.py
```

This launch is for real hardware. It starts the physical-flight ROS 2 stack and opens the uXRCE-DDS bridge (Micro XRCE Agent path) to the flight controller so PX4 topics and commands can flow between the onboard computer and the FC.

Simulation:

```bash
ros2 launch thyra thyra_sim.launch.py
```

Prerequisite: QGroundControl must be installed and running before launching simulation.

This launch is for simulation. It starts the ROS 2 stack in simulation mode and connects through the simulation transport (typically UDP via Micro XRCE Agent) instead of the physical serial link to the flight controller.

## 5. Minimal Command Test

Arm command:

```bash
ros2 action send_goal /asr/thyra/in/drone_command interfaces/action/DroneCommand "{command_type: 'arm', target_pose: [], yaw: 0.0}"
```

After arming, send the next command promptly. PX4 safety can disarm the vehicle if it waits too long without follow-up control.

## Next Pages

- [Physical Drone Setup](Physical-Drone-Setup)
- [FCU Setup](FCU-Setup)
- [Onboard PC Setup](Onboard-PC-Setup)
- [Software Architecture](Software-Architecture)
- [asr_autopilot Package](asr_autopilot-Package)
- [asr_gcs Package](asr_gcs-Package)

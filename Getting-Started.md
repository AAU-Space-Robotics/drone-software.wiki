# Getting Started

This page gives the shortest path to a working setup for development and basic operation.

## Preconditions

- Ubuntu host with ROS 2 Jazzy installed
- Access to this repository
- Access to AAU Space Robotics forks for PX4 and px4_msgs

## 1. Clone Repository

```bash
git clone https://github.com/AAU-Space-Robotics/drone-software.git
cd drone-software
```

## 2. Run Setup Script

For development machine and simulation support:

```bash
bash setup/setup_workspace.sh
```

For onboard Raspberry Pi 5 setup:

```bash
bash setup/setup_workspace_pi.sh
```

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

Simulation:

```bash
ros2 launch thyra thyra_sim.launch.py
```

## 5. Minimal Command Test

Arm command:

```bash
ros2 action send_goal /asr/thyra/in/drone_command interfaces/action/DroneCommand "{command_type: 'arm', target_pose: [], yaw: 0.0}"
```

After arming, send the next command promptly. PX4 safety can disarm the vehicle if it waits too long without follow-up control.

## Next Pages

- [Physical Drone Setup](Physical-Drone-Setup)
- [Software Architecture](Software-Architecture)
- [asr_autopilot Package](asr_autopilot-Package)
- [asr_gcs Package](asr_gcs-Package)

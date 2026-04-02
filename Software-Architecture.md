# Software Architecture

This page gives a concise map of the workspace and runtime data flow.

## Workspace Package Roles

- asr_autopilot: Offboard control core, state/safety handling, layered safety rails, DroneCommand action server
- asr_gcs: Ground control applications (GUI, manual input, heartbeat)
- asr_sensors: Sensor and utility nodes (including camera and LED integration)
- asr_perception: Perception components and optional containerized workflows
- interfaces: Shared ROS 2 messages and actions
- thyra: System launch files, mission executor, and parameter bundles
- px4_msgs_thyra: PX4 message definitions matching PX4 stack version

## Core Runtime Flow (Physical)

1. Micro XRCE Agent bridges PX4 <-> ROS 2 on serial
2. asr_autopilot subscribes to PX4 telemetry and exposes command interfaces
3. GCS publishes heartbeat and optional manual input
4. Commands go through /asr/thyra/in/drone_command action
5. asr_autopilot publishes setpoints/vehicle commands back to PX4

## Launch Entry Points

- Physical: ros2 launch thyra thyra.launch.py
- Simulation: ros2 launch thyra thyra_sim.launch.py
- Full system wrapper: ros2 launch thyra thyra_full_system.launch.py

## Namespacing

Primary namespace in current stack is:

```text
/asr/thyra
```

Examples:
- /asr/thyra/in/drone_command
- /asr/thyra/in/manual_input
- /asr/thyra/in/gcs_heartbeat
- /asr/thyra/out/drone_state

## Configuration

Main parameter bundles are in thyra package config files:
- thyra_params.yaml (physical)
- thyra_params_sim.yaml (simulation)

See package pages for parameter details and tuning guidance.

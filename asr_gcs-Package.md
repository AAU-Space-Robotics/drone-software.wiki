# asr_gcs Package

## Purpose

asr_gcs provides operator-side tools for control and monitoring, including GUI, manual input, and heartbeat publication.

## Main Components

- asr_gcs_node (C++): Dear ImGui based GCS application shell
- GUI.py (Python): Integrated GUI with DroneCommand action client and telemetry display
- manual_controller.py: Joystick-based manual input publisher
- gcs_heartbeat.py: GCS heartbeat publisher for autopilot safety logic

## Key Interfaces

Publishes:
- /asr/thyra/in/gcs_heartbeat
- /asr/thyra/in/manual_input

Subscribes:
- /asr/thyra/out/drone_state
- /fmu/out/distance_sensor
- /asr/probe_detector/global_probe_locations

Action client:
- /asr/thyra/in/drone_command

## Typical Usage

Start heartbeat publisher:

```bash
ros2 run asr_gcs gcs_heartbeat.py
```

Start GUI implementation:

```bash
ros2 run asr_gcs GUI.py
```

Optional manual control node:

```bash
ros2 run asr_gcs manual_controller.py
```

## Dependency Notes

The C++ node uses:
- OpenGL
- GLFW
- Dear ImGui
- ImPlot

Python tools rely on packages such as:
- pygame
- imgui
- OpenGL bindings

## Operational Advice

- Treat GCS heartbeat as mandatory for safe offboard operation
- Validate joystick mapping before arming
- Keep GUI and heartbeat running during field tests

## Source

- Manifest: [src/asr_flightstack/src/asr_gcs/package.xml](../asr_flightstack/src/asr_gcs/package.xml#L1)
- C++ GCS node entry: [src/asr_flightstack/src/asr_gcs/CMakeLists.txt](../asr_flightstack/src/asr_gcs/CMakeLists.txt#L75)
- Program install entry: [src/asr_flightstack/src/asr_gcs/CMakeLists.txt](../asr_flightstack/src/asr_gcs/CMakeLists.txt#L89)
- GCS app entry point: [src/asr_flightstack/src/asr_gcs/src/gcs.cpp](../asr_flightstack/src/asr_gcs/src/gcs.cpp#L28)
- Manual controller entry point: [src/asr_flightstack/src/asr_gcs/script/manual_controller.py](../asr_flightstack/src/asr_gcs/script/manual_controller.py#L182)
- UI scripts: [src/asr_flightstack/src/asr_gcs/script](../asr_flightstack/src/asr_gcs/script/)

Quick open (example):
```bash
${EDITOR:-vim} ../asr_flightstack/src/asr_gcs/src/gcs.cpp
```

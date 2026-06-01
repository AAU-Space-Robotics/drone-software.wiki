# asr_autopilot Package

## Purpose

asr_autopilot is the core offboard control node. It receives vehicle state and operator commands, applies control and safety logic, and sends PX4 setpoints/commands.

## Main Responsibilities

- Serve DroneCommand action endpoint
- Track and publish drone state
- Convert command intents to attitude and vehicle command outputs
- Enforce layered safety rails (heartbeat timeout, battery checks, geofence, fallback behavior)
- Support position source selection (PX4 local position or mocap)

## Safety Rails in Code

The autopilot does not rely on a single emergency path. Instead, it applies a set of layered safety rails that continuously monitor operator connectivity, vehicle state, and the available position estimate. When one of those inputs becomes unreliable, the system switches to a more conservative behavior rather than continuing the mission unchecked.

### 1. Emergency Stop

The strongest safety layer is the manual kill switch exposed through the GCS. It allows the operator to immediately stop the drone when unsafe or unpredictable behavior is observed. This safeguard only works while the ground station connection is still available, which makes the heartbeat path an important part of the overall safety design.

### 2. Controlled Landing with a Valid Position Estimate

If communication with the GCS is lost, the autopilot stops the active mission and transitions to a controlled landing. When a valid position estimate is available, the drone can keep the current local XY position while descending in a controlled way. If LiDAR altitude data is available, it is used to refine the vertical descent and improve landing precision.

### 3. Controlled Landing without a Valid Position Estimate

If communication is lost and no reliable position estimate is available, the system falls back to a more conservative landing strategy. In this mode, the controller keeps roll and pitch near zero, reduces thrust gradually, and uses any available LiDAR depth measurement to support the descent. This may still result in a harder landing than the previous mode, but it is preferred over a sudden motor shutdown because it reduces the risk of losing attitude stability entirely.

These safety rails are complemented by configurable battery and geofence checks, so the vehicle can also react to low-energy conditions or mission boundary violations before the situation becomes critical.

## Key Interfaces

Action server:
- /asr/thyra/in/drone_command

Main subscribed inputs:
- /fmu/out/vehicle_local_position (when position_source=px4)
- /asr/thyra/in/motion_capture_pose (when position_source=mocap)
- /asr/thyra/in/gcs_heartbeat
- /asr/thyra/in/manual_input
- /fmu/out/vehicle_attitude
- /fmu/out/vehicle_status

Main published outputs:
- /fmu/in/offboard_control_mode
- /fmu/in/vehicle_attitude_setpoint
- /fmu/in/vehicle_command
- /asr/thyra/out/drone_state

## Run

Typical usage is through thyra launch files:

```bash
ros2 launch thyra thyra.launch.py
```

Simulation:

```bash
ros2 launch thyra thyra_sim.launch.py
```

## Parameters to Know

Configured primarily via thyra params files.

Important groups:
- controller.position_controller.*
- controller.pid_gains.*
- motion_constraints.*
- safety.*
- setup.*
- logging.*

Examples:
- safety.gcs_timeout_threshold
- safety.check_battery
- safety.geofence_radius
- setup.takeoff_height_

## Safety Behavior Notes

- GCS heartbeat timeout can trigger the safety response chain
- Battery and geofence checks are configurable and should be validated per test campaign
- Offboard operation depends on regular command/input continuity

## Operational Advice

- Tune and validate in simulation before physical flight
- Keep parameter changes versioned and documented per test campaign
- Verify action server readiness before sending mission commands

## Source

- Manifest: [src/asr_flightstack/src/asr_autopilot/package.xml](../asr_flightstack/src/asr_autopilot/package.xml#L1)
- CMake executable entry: [src/asr_flightstack/src/asr_autopilot/CMakeLists.txt](../asr_flightstack/src/asr_autopilot/CMakeLists.txt#L27)
- Main entry point: [src/asr_flightstack/src/asr_autopilot/src/main.cpp](../asr_flightstack/src/asr_autopilot/src/main.cpp#L1964)
- Controller logic: [src/asr_flightstack/src/asr_autopilot/src/controller.cpp](../asr_flightstack/src/asr_autopilot/src/controller.cpp#L18)
- State manager: [src/asr_flightstack/src/asr_autopilot/src/state_manager.cpp](../asr_flightstack/src/asr_autopilot/src/state_manager.cpp#L5)
- Launch and config: [src/asr_flightstack/src/asr_autopilot/launch](../asr_flightstack/src/asr_autopilot/launch/)

Quick open (example):
```bash
${EDITOR:-vim} ../asr_flightstack/src/asr_autopilot/src/main.cpp
```

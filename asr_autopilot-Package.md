# asr_autopilot Package

## Purpose

asr_autopilot is the core offboard control node. It receives vehicle state and operator commands, applies control and safety logic, and sends PX4 setpoints/commands.

## Main Responsibilities

- Serve DroneCommand action endpoint
- Track and publish drone state
- Convert command intents to attitude and vehicle command outputs
- Enforce safety checks (heartbeat timeout, battery checks, geofence, fallback behavior)
- Support position source selection (PX4 local position or mocap)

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

- GCS heartbeat timeout can trigger safety response
- Battery and geofence checks are configurable
- Offboard operation depends on regular command/input continuity

## Operational Advice

- Tune and validate in simulation before physical flight
- Keep parameter changes versioned and documented per test campaign
- Verify action server readiness before sending mission commands

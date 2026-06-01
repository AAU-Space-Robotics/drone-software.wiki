# asr_logger Package

Purpose: flight data logger — collects telemetry and writes ULOG files.

Code reference: `/home/daroe/asr_workspace/asr_flightstack/src/asr_logger/package.xml`

Sections to complete:
- What topics are logged and how to retrieve logs
- Storage considerations and log rotation
- Example usage and post-flight processing steps

TODO: Add exact command lines for starting/stopping logging and log upload workflow.

## Summary

Purpose: subscribe to telemetry topics and write flight logs in ULOG/ULG-like format for post-flight analysis.

Code reference: /home/daroe/asr_workspace/asr_flightstack/src/asr_logger

Key executable / node
- `asr_logger` — C++ node (`asr_logger`) installed as a binary and run as `ros2 run asr_logger asr_logger`.
	- Parameters: `log_dir` (default `~/flight_logs`), `log_mode` (e.g., `general` or `control_inspection`).
	- Writes a timestamped `.ulg` file and registers message formats for: `position`, `attitude`, `battery`, `status`, `control_scope`, `trajectory_setpoint`, `control_detail`, `comms_health`.

Logged topics (subscribed)
- `out/telemetry/position` — `asr_comms::msg::TelemetryPosition`
- `out/telemetry/attitude` — `asr_comms::msg::TelemetryAttitude`
- `out/telemetry/battery` — `asr_comms::msg::TelemetryBattery`
- `out/telemetry/status` — `asr_comms::msg::TelemetryStatus`
- `out/drone_scope` — `asr_comms::msg::DroneScope` (only in `control_inspection` mode)
- `out/trajectory_setpoint` — `asr_comms::msg::TrajectorySetpoint`
- `out/control_detail` — `asr_comms::msg::ControlDetail`
- `out/comms_health` — `asr_comms::msg::CommsHealth`

Example run commands
```bash
# Start the logger (default dir):
ros2 run asr_logger asr_logger --ros-args -p log_dir:=~/flight_logs -p log_mode:=general

# Start logger in control inspection mode (captures control detail):
ros2 run asr_logger asr_logger --ros-args -p log_mode:=control_inspection
```

Notes and next tasks
- The logger creates a timestamped file under `log_dir`. Ensure sufficient disk space on Jetson Orin and consider log rotation or network upload for long operations.
- Next: add post-processing steps (how to convert or view `.ulg` files) and examples for extracting telemetry for analysis.

## Source

- Manifest: [src/asr_flightstack/src/asr_logger/package.xml](../asr_flightstack/src/asr_logger/package.xml#L1)
- Logger build entry: [src/asr_flightstack/src/asr_logger/CMakeLists.txt](../asr_flightstack/src/asr_logger/CMakeLists.txt#L19)
- Logger implementation: [src/asr_flightstack/src/asr_logger/src/logger_node.cpp](../asr_flightstack/src/asr_logger/src/logger_node.cpp#L322)
- ULOG writer support: [src/asr_flightstack/src/asr_logger/ulog_cpp](../asr_flightstack/src/asr_logger/ulog_cpp/)

Quick open (example):
```bash
${EDITOR:-vim} ../asr_flightstack/src/asr_logger/src/logger_node.cpp
```

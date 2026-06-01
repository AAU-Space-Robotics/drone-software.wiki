# asr_comms Package

Purpose: communication bridge between UAV and GCS, and the repository of custom messages, actions, and services used by the comms layer.

Code reference: /home/daroe/asr_workspace/asr_flightstack/src/asr_comms/package.xml

Key executables / nodes
- `comms_uav` — UAV-side bridge process (binary). Node name: `comms_uav`.
	- Runs on the companion computer alongside the flight stack.
	- Primary responsibilities: forward MAVLink to/from the radio or UDP socket, publish telemetry topics, relay camera frames to the GCS path.
	- Important parameters (declared in `comms_uav`): `bind_port`, `target_ip`, `target_port`, `serial_port`, `baud_rate`, `system_id`, `component_id`, `wifi_port`, `camera_port`, `camera_topic`.

- `comms_gcs` — GCS-side bridge process (binary). Node name: `comms_gcs`.
	- Runs on the ground station or a network relay host.
	- Responsibilities: receive forwarded telemetry, publish GCS-side topics, accept operator inputs and forward them to the UAV.
	- Important parameters: `bind_port`, `target_ip`, `target_port`, `serial_port`, `baud_rate`, `wifi_enabled`, `wifi_port`, `camera_port`.

Runtime topics and interfaces (selected)
- Telemetry published by `comms_gcs`/`comms_uav`:
	- `telemetry/position` — `asr_comms::msg::TelemetryPosition`
	- `telemetry/attitude` — `asr_comms::msg::TelemetryAttitude`
	- `telemetry/battery` — `asr_comms::msg::TelemetryBattery`
	- `telemetry/gps` — `asr_comms::msg::TelemetryGPS`
	- `telemetry/status` — `asr_comms::msg::TelemetryStatus`
	- `link_stats` — `asr_comms::msg::LinkStats`
	- `camera/image/compressed` — `sensor_msgs::msg::CompressedImage` (GCS-side)

- Incoming control/action topics (examples):
	- `in/gcs_heartbeat` — `asr_comms::msg::GcsHeartbeat` (UAV-side)
	- `in/manual_input` — `asr_comms::msg::ManualControlInput`
	- `in/servo_command` — `asr_comms::msg::ServoCommand`
	- `in/drone_command` — action `asr_comms::action::DroneCommand` (forwarded to autopilot action server)

Example run commands
- Run UAV bridge (auto-detect serial or use UDP):
```bash
ros2 run asr_comms comms_uav --ros-args -p serial_port:=auto
# or for UDP (default):
ros2 run asr_comms comms_uav --ros-args -p bind_port:=14551 -p target_ip:=192.168.1.10 -p target_port:=14550
```

- Run GCS bridge (on ground station):
```bash
ros2 run asr_comms comms_gcs --ros-args -p serial_port:=/dev/ttyUSB0 -p baud_rate:=57600
# or for UDP:
ros2 run asr_comms comms_gcs --ros-args -p bind_port:=14550 -p target_ip:=192.168.1.20 -p target_port:=14551
```

Notes and platform differences
- `comms_uav` will auto-detect a serial radio if `serial_port` is set to `auto` and fallback to UDP sockets when `serial_port` is empty.
- The package includes Python helper scripts for testing and simulated inputs: `script/uav_imitator.py` and `script/gcs_imitator.py` useful for offline testing.

Next tasks: add a full parameter reference (map to `thyra/config/comms/thyra_comms.yaml`), and example launch snippets integrating `comms_uav` with `thyra` launch files.

## Source

- Manifest: [src/asr_flightstack/src/asr_comms/package.xml](../asr_flightstack/src/asr_comms/package.xml#L1)
- Executables in CMake: [src/asr_flightstack/src/asr_comms/CMakeLists.txt](../asr_flightstack/src/asr_comms/CMakeLists.txt#L58) and [src/asr_flightstack/src/asr_comms/CMakeLists.txt](../asr_flightstack/src/asr_comms/CMakeLists.txt#L66)
- UAV bridge entry point: [src/asr_flightstack/src/asr_comms/src/comms_uav.cpp](../asr_flightstack/src/asr_comms/src/comms_uav.cpp#L704)
- GCS bridge entry point: [src/asr_flightstack/src/asr_comms/src/comms_gcs.cpp](../asr_flightstack/src/asr_comms/src/comms_gcs.cpp#L717)
- Generated interfaces: [src/asr_flightstack/src/asr_comms/ros](../asr_flightstack/src/asr_comms/ros/)
- Helper scripts: [src/asr_flightstack/src/asr_comms/script](../asr_flightstack/src/asr_comms/script/)

Quick open (example):
```bash
${EDITOR:-vim} ../asr_flightstack/src/asr_comms/src/comms_uav.cpp
```

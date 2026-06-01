# Thyra Vehicle Profile

Purpose: consolidate Thyra-specific hardware, parameters, and operational notes.

Sections to complete:
- Platform: airframe, primary autopilot (PX4), companion computer assumptions
- Sensors and payloads: cameras, GPS, RTK, IMU notes
- Tuned parameters (link to FCU parameter file)
- Operational caveats and checklists (weight, center of gravity, battery limits)

TODO: Link to PX4 parameter config and record known-good parameter sets.

## Overview

Thyra is the primary vehicle profile for the ASR flight stack. The companion computer baseline is Jetson Orin (GPU-enabled) and the autopilot is PX4. This page collects the runtime parameters and recommended defaults currently used by the codebase.

## Key runtime defaults (from `src/thyra/config`)

- Flight stack launch: `thyra_jetson` (see `system.flight_stack_launch` in `thyra_params.yaml`)
- Logging: `log_mode: general`, `log_dir: ~/flight_logs`

### Camera / Perception
- Camera intrinsics (from `thyra_params.yaml`):
	- Focal length: x=910.7153, y=910.8062
	- Principal point: x=641.7375, y=370.1866
	- Image size: 1280x720
	- Camera-to-drone transform (4x4 row-major):
		[0.0, -0.70710678, 0.70710678, 0.137751,
		 1.0, 0.0, 0.0, -0.018467,
		 0.0, 0.70710678, 0.70710678, 0.12126,
		 0.0, 0.0, 0.0, 1.0]

### Controller and safety defaults (excerpt)
- Position PID (x/y/z): Kp=1.0, Ki=0.0, Kd=0.01
- Attitude PID gains (roll/pitch): Kp=0.15, Ki=0.01, Kd=0.001
- Yaw: Kp=0.15, Ki=0.0, Kd=0.05
- Hover thrust setpoint base: -0.7
- Motion constraints: default linear_velocity 0.4 m/s, max_linear_velocity 1.5 m/s
- Safety: battery check enabled, GCS timeout 15s, geofence radius 20m

### Comms defaults (UAV-side)
- See `src/thyra/config/comms/thyra_comms.yaml` — UAV `comms_uav` defaults:
	- `serial_port`: `/dev/sik` (use `auto` to auto-detect in `comms_uav`)
	- `baud_rate`: 115200
	- `wifi_port`: 14553

GCS-side defaults (see `gcs_comms.yaml`): UDP bind_port 14550 / target_port 14551, `wifi_enabled: true` and `wifi_port: 14552`.

## Running / Quick reference
- Start the primary flight stack (Jetson baseline) via the launch configured by `thyra_jetson` in the `system.flight_stack_launch` parameter. Example (after building and sourcing):
```bash
ros2 launch thyra thyra.launch.py
```

- Run the UAV comms bridge (auto serial detection):
```bash
ros2 run asr_comms comms_uav --ros-args -p serial_port:=auto
```

## Notes / Next steps
- This page contains extracted defaults from `src/thyra/config/uav/thyra_params.yaml` and `src/thyra/config/comms/thyra_comms.yaml` — keep it in sync when those files change.
- Add vehicle-specific FCU parameter exports and known-good `.param` files here (TODO).


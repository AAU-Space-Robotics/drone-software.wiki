# asr_drivers Package

Purpose: sensor drivers and hardware interface glue (cameras, GPS/RTCM injection, serial drivers, diagnostics).

Code reference: /home/daroe/asr_workspace/asr_flightstack/src/asr_drivers/package.xml

Key launch files and nodes
- `launch/intel_cam.launch.py` — convenience launcher for Intel RealSense + camera relay.
	- Launches `realsense2_camera` (`rs_launch.py`) and the `camera_relay` node from this package.
	- Arguments: `with_camera` (default `true`), `with_relay` (default `true`), `params_path` (optional YAML for relay parameters).

- `camera_relay` — node implemented in `script/camera/camera_relay.py`.
	- Responsibilities: compress and republish color frames, publish depth+pose only when synchronized with FMU topics, configurable `fps` and `jpeg_quality` parameters.
	- Declared parameters: `fps` (float, default 5.0), `jpeg_quality` (int, default 50).

Example run commands
- Launch the Intel RealSense flow (camera + relay) with defaults:
```bash
ros2 launch asr_drivers intel_cam.launch.py
```

- Launch with a params YAML for the relay (e.g. `thyra_params.yaml`):
```bash
ros2 launch asr_drivers intel_cam.launch.py params_path:=/path/to/thyra_params.yaml
```

- Run the relay node standalone (installed as an executable script):
```bash
ros2 run asr_drivers camera_relay.py --ros-args -p fps:=5.0 -p jpeg_quality:=50
```

Platform notes (Jetson Orin)
- Jetson is the primary baseline: ensure camera kernel modules and the RealSense SDK are installed (see Jetson setup page).
- For heavy perception workloads, keep `fps` and `jpeg_quality` tuned to balance bandwidth vs CPU/GPU load.

Next tasks: list all supported cameras, serial devices, and device tree or udev rules required on Jetson; link to concrete calibration and RTCM injection examples.

## Source

- Manifest: [src/asr_flightstack/src/asr_drivers/package.xml](../asr_flightstack/src/asr_drivers/package.xml#L1)
- Build entry: [src/asr_flightstack/src/asr_drivers/CMakeLists.txt](../asr_flightstack/src/asr_drivers/CMakeLists.txt#L29)
- Camera relay install entry: [src/asr_flightstack/src/asr_drivers/CMakeLists.txt](../asr_flightstack/src/asr_drivers/CMakeLists.txt#L45)
- Launch files: [src/asr_flightstack/src/asr_drivers/launch](../asr_flightstack/src/asr_drivers/launch/)
- Camera relay implementation: [src/asr_flightstack/src/asr_drivers/script/camera/camera_relay.py](../asr_flightstack/src/asr_drivers/script/camera/camera_relay.py#L173)

Quick open (example):
```bash
${EDITOR:-vim} ../asr_flightstack/src/asr_drivers/script/camera/camera_relay.py
```

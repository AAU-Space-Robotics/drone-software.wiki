# asr_perception Package

Purpose: perception pipeline for object detection and tracking.

Code reference: `/home/daroe/asr_workspace/asr_flightstack/src/asr_perception/package.xml`

Sections to complete:
- Overview of detection/tracking pipeline
- Key nodes, models, and dependencies (CV, tf, etc.)
- GPU acceleration notes for Jetson (TensorRT, CUDA)
- Example launch and runtime checks

TODO: Document model locations, how to replace models, and performance tips for Jetson.

## Summary

Purpose: detection and tracking pipeline used to find probes and publish consistent 3-D probe locations to the flight stack.

Code reference: /home/daroe/asr_workspace/asr_flightstack/src/asr_perception

Key nodes / executables
- `probe_filter` — C++ node built from `src/probe_filter.cpp`. Node name: `probe_filter`.
	- Purpose: synchronizes 2D detector outputs, depth frames, and pose to produce stable 3-D `probe_detector/locations` (`asr_comms::msg::ProbeLocations`).
	- Important parameters: `fx`, `fy`, `cx`, `cy`, `camera_to_drone_transform` (4x4), `min_observations`, `merge_distance_m`, `max_distance_m`, `track_timeout_s`.

- `detect_probe` (installed as `scripts/detect_probe.py`) — Python node using YOLO/Ultralytics for mask detection.
	- Purpose: runs the model on `out/cam/synced/color`, publishes `probe_detector/detections` (`asr_comms::msg::ProbeDetections`).
	- GPU notes: expects CUDA/TensorRT available. On first run it may export a TensorRT engine from the `.pt` model (slow); subsequent runs use the `.engine` for GPU-accelerated inference.
	- Parameters: `confidence_threshold`, `model`, `publish_debug_image`.

Models and assets
- Models are stored under `share/asr_perception/models` and are installed from the repository `models/` directory.

Example run commands
```bash
# Run the C++ probe filter (installed binary):
ros2 run asr_perception probe_filter

# Run the Python detector (probe detector):
ros2 run asr_perception detect_probe --ros-args -p model:=YOLO11m.pt -p confidence_threshold:=0.75
```

Notes and next tasks
- Jetson Orin is the recommended runtime target: ensure CUDA/Torch/TensorRT are installed for `detect_probe`.
- Next: document model names, expected GPU driver versions, and typical performance numbers for the Jetson baseline.

## Source

- Manifest: [src/asr_flightstack/src/asr_perception/package.xml](../asr_flightstack/src/asr_perception/package.xml#L1)
- C++ filter entry: [src/asr_flightstack/src/asr_perception/CMakeLists.txt](../asr_flightstack/src/asr_perception/CMakeLists.txt#L24)
- Python detector install entry: [src/asr_flightstack/src/asr_perception/CMakeLists.txt](../asr_flightstack/src/asr_perception/CMakeLists.txt#L43)
- Model install entry: [src/asr_flightstack/src/asr_perception/CMakeLists.txt](../asr_flightstack/src/asr_perception/CMakeLists.txt#L47)
- Detector implementation: [src/asr_flightstack/src/asr_perception/scripts/detect_probe.py](../asr_flightstack/src/asr_perception/scripts/detect_probe.py#L165)
- Filter implementation: [src/asr_flightstack/src/asr_perception/src/probe_filter.cpp](../asr_flightstack/src/asr_perception/src/probe_filter.cpp#L83)

Quick open (example):
```bash
${EDITOR:-vim} ../asr_flightstack/src/asr_perception/scripts/detect_probe.py
```

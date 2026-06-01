# Gunhild Vehicle Profile

Purpose: consolidate Gunhild-specific hardware, parameters, and operational notes.

Sections to complete:
- Platform: airframe, primary autopilot (PX4), companion computer assumptions
- Sensors and payloads: cameras, GPS, RTK, IMU notes
- Tuned parameters and differences vs Thyra
- Operational caveats and checklists

TODO: Populate with physical specs and parameter deltas from Thyra.

## Overview

Gunhild is planned as a second vehicle profile. At present the codebase central defaults (camera, comms, controller) live under the Thyra config. Populate this page with differences from Thyra when Gunhild-specific hardware, camera transforms, or tuned FCU parameters are finalized.

## Current actionable defaults (inherited from Thyra)
- Companion computer baseline: Jetson Orin (recommended)
- Comms defaults: UAV `serial_port` `/dev/sik`, `baud_rate` 115200, `wifi_port` 14553 (see `src/thyra/config/comms/thyra_comms.yaml`)

## To do for Gunhild
- Record airframe mass, CG, and battery limits
- Add sensor mounting transforms (camera_to_drone_transform) if different from Thyra
- Add tuned FCU parameter deltas and known-good `.param` export
- Add operational checklists specific to Gunhild (arming, takeoff limits, payload constraints)


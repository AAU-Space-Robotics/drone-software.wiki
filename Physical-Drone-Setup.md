# Physical Drone Setup

This section documents hardware and onboard software bring-up for real-flight operation.

## Drone Information Matrix

The table below gives a compact view of the drone's physical design and the role of each major subsystem.

| Subsystem | Main Role | Interface / Notes |
| --- | --- | --- |
| Airframe | Structural platform for all components | Holybro X500 V2 frame |
| Flight controller | Stabilization and low-level actuation | Cube Orange ADS Kit, PX4 stack |
| Onboard computer | Mission logic and ROS 2 integration | Raspberry Pi 5, upgrade path to Jetson Orin Nano |
| Position estimation | Global localization for autonomous flight | H-RTK F9P GNSS with base station support |
| Telemetry link | Ground-station communication | SiK Radio at 915 MHz |
| Power system | Electrical distribution and flight power | 4-cell LiPo battery, BEC for peripherals |
| Perception payload | Depth and RGB sensing for probe detection | Intel RealSense D435 integrated on the platform |

## Drone Overview

Thyra is built from a set of commercial components, including the platform, flight controller, onboard computer, motors, GPS, telemetry radio, and battery. These components were selected so the drone can carry a camera, such as the Intel RealSense D435, which supports computer vision for detecting probes in the drone's sub-task. The current hardware stage supports autonomous flight through RTK-based position estimation and telemetry to a control station via Holybro SiK radios.

The camera pipeline is still being integrated. When enabled, the camera feed, including RGB and depth images, will be sent via ROS 2 DDS to a MATLAB-based ground control station, where a neural network will infer probe locations. Because the computer vision workload is handled offboard, the Raspberry Pi 5 is sufficient for the onboard role.

## Current System View

At the current hardware development stage, the drone can be viewed as a layered system:

1. The airframe provides the physical structure.
2. The flight controller handles stabilization and low-level actuation.
3. The onboard computer runs the mission logic and communicates over ROS 2.
4. The GNSS/RTK system provides position estimation for autonomous flight.
5. The telemetry radio maintains communication with the ground station.
6. The power system supplies the flight stack and peripherals.
7. The integrated perception payload supports probe localization workflows.

This structure is intended to support both the current development state and future competition requirements.

## Component List

The table below expands the information matrix into a component-level summary.

| Component | Qty | Specification | Purpose |
| --- | --- | --- | --- |
| Flight Controller | 1 | Cube Orange ADS Kit | Main PX4 flight control unit |
| Platform | 1 | Holybro X500 V2 Kit | Base frame and propulsion platform |
| Motors | 4 | Holybro 2216 KV880 | Lift and attitude control |
| ESCs | 4 | BLHeli S ESC 20A | Motor speed control |
| Propellers | 4 | 1045 | Thrust generation |
| Power Distribution Board | 1 | XT60 plug for battery, XT30 plugs for ESCs and peripherals | Power routing |
| Battery | 1 | 4-cell LiPo battery | Main flight power source |
| Onboard Computer | 1 | Raspberry Pi 5, with Jetson Orin Nano as a future upgrade path | Mission execution and ROS 2 integration |
| BEC | 1 | 5V, 5A | Regulated peripheral power |
| Telemetry | 1 | SiK Radio, 500mW, 915 MHz | Ground-station data link |
| Position Estimation System | 1 | H-RTK F9P GNSS Series | Autonomous localization |
| Antenna | 1 | Helical | GNSS reception |
| Base Station | 1 | Included | RTK reference support |
| Camera Payload | 1 | Intel RealSense D435 | RGB and depth sensing for perception |

## Technical Budgets

The power consumption and weight distribution are important for ensuring the drone's performance and compliance with competition requirements.

### Power Budget

| Component | Voltage [V] | Avg. Current [A] | Peak Current [A] |
| --- | --- | --- | --- |
| Motors (Total: 4) | 16.1 | 16.1 | 17.42 |
| Flight Controller | 5 | 0.12 | 0.12 |
| GPS Module | 5 | 0.25 | 0.25 |
| LiDAR Sensor | 5 | 0.085 | 0.085 |
| Telemetry Module | 5 | 0.01 | 0.01 |
| Raspberry Pi 5 | 5 | 1.2 | 6 |
| Intel RealSense D435 | 5 | 0.4 | 0.7 |
| Battery | 14.8 | Capacity: 3.7Ah (54.76 Wh) | -- |
| Average Runtime (95-10% battery) | -- | 0.25 hours | -- |
| Total Consumption | -- | 17.765 | 24.595 |

### Weight Budget

| Component | Weight [kg] | Notes |
| --- | --- | --- |
| Airframe | 1.041 | Carbon fiber frame |
| Motors (Total: 4) | 0.256 | 4 brushless motors, 0.2 kg each |
| Flight Controller | 0.073 | Cube Orange kit |
| GPS Module | 0.049 | GNSS module |
| LiDAR Sensor | 0.034 | Lightweight laser-based sensor |
| Telemetry Module | 0.023 | Long-range communication |
| Raspberry Pi 5 + heatsink | 0.074 | Onboard compute |
| Intel RealSense D435 | 0.047 | Depth camera |
| Battery | 0.355 | LiPo battery |
| Propellers | 0.048 | 4 propellers, 0.012 kg each |
| Total Weight | 2.0 | Including all components |

## Design Description

The drone was not purchased as a pre-assembled unit; rather, the team selected each component to meet the competition requirements. All code has been developed by the team, and the current control structure is organized around the onboard computer, the flight controller, and the external ground control station.

The onboard computer, currently a Raspberry Pi 5, runs Ubuntu 24.04 to ensure compatibility with ROS 2. This setup was chosen for its structured framework, scalability, and support for distributed systems, making it suitable for managing complex drone operations. The code required to fly the drone runs onboard. In principle, the drone could fly without a ground-station connection, but safety systems are implemented to prevent that behavior during normal operation. The onboard computer uses uXRCE-DDS middleware to expose uORB messages from the flight controller as ROS 2 topics, with communication occurring over a serial port on the Raspberry Pi.

The flight controller maintains the drone's specified orientation and thrust level while publishing state data such as attitude, acceleration, and global position estimates to the onboard computer. This data allows the onboard computer to run the control program in MATLAB Simulink. The flight code is written in C++ to ensure real-time responsiveness, which is important for preventing crashes. The onboard computer requires attitude, acceleration, and global position data to control the drone's position and move it autonomously between designated locations. The current control system uses a cascaded position/velocity control loop.

The main program on the onboard PC acts as the mission executor. It follows commands and decides how to fly to the target locations at specified times. An external GCS is always present to monitor drone behavior. In addition to the custom GUI in the GCS, MATLAB serves as the mission planner and handles the computer vision tasks. Because MATLAB runs on an external PC, the need for heavy neural-network computation on the onboard Raspberry Pi is reduced. With this setup, the drone is estimated to be able to fly for roughly 15 minutes under the stated configuration.

## Development Outlook

The current hardware supports physical flight testing, and the design is evolving toward a higher-end airframe. The next hardware iteration is a custom drone frame with larger motors and dual batteries to improve thrust margin and extend flight time.

## Wiring Baseline (Cube Orange <-> Onboard Computer)

Use TELEM2 on Cube Orange for onboard companion communication.

Typical UART mapping:
- Companion TX -> Cube RX (TELEM2)
- Companion RX -> Cube TX (TELEM2)
- Companion GND -> Cube GND

Always verify exact pinout for your cable harness before power-on.

## Related Setup Pages

- [FCU Setup](FCU-Setup)
- [Onboard PC Setup](Onboard-PC-Setup)

## Validation Checklist

- QGroundControl connects and shows healthy vehicle status
- Micro XRCE Agent can connect on expected transport
- ROS 2 nodes receive PX4 state topics
- Action server /asr/thyra/in/drone_command is available

## Completion Criteria

Move to [FCU Setup](FCU-Setup) when all of the following are true:

- Airframe assembly is complete and mechanically secure
- Power wiring is complete and verified
- FCU <-> onboard companion wiring is complete (TELEM2 link)
- No loose connections remain after a power-cycle check

Pinout:
Blue = TX
Red = RX
On jetson / Pi site

# Physical Setup: Jetson Orin Nano
Status: Soon-to-be platform

## 1. OS and Base Access

Install Ubuntu 22.04 (64-bit) via NVIDIA JetPack 6.2.2 using the [SDK Manager](https://developer.nvidia.com/sdk-manager) or by flashing the official JetPack image.

> **Note:** As of May 2026, JetPack 6.2.2 does not officially support Ubuntu versions newer than 22.04. Do not attempt to upgrade to 24.04.

After first boot:
```bash
sudo apt update && sudo apt upgrade -y
```

## 2. Enable UART for PX4 Link

On the Jetson Orin Nano, serial ports are exposed as `/dev/ttyTHS*` devices. The default UART available on the 40-pin header is typically `/dev/ttyTHS1`.

Grant serial access:
```bash
sudo usermod -a -G dialout $USER
```

Verify the device node is present:
```bash
ls /dev/ttyTHS*
```

If the port is claimed by a serial console, disable it:
```bash
sudo systemctl stop nvgetty
sudo systemctl disable nvgetty
```

Reboot:
```bash
sudo reboot
```

## 3. Install ROS 2 Humble

JetPack 6.2.2 ships Ubuntu 22.04, which is compatible with ROS 2 Humble. Follow the official Debian installation guide:

https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html

The base installation (`ros-humble-ros-base`) is sufficient for onboard use. The current setup uses `ros-humble-ros-desktop`.

After install, verify:
```bash
source /opt/ros/humble/setup.bash
ros2 --help
```
Make the ROS 2 source persistent:
```bash
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
```

> **Note:** The equivalent of ROS 2 Jazzy used on the Pi 5 is **ROS 2 Humble** on the Jetson, due to the Ubuntu 22.04 constraint. Packages are currently supported for both Humble and Jazzy. Communication between Jazzy and Humble ROS 2 nodes has proven troublesome, often resulting in memory leaks. If possible, run the GCS and UAV on the same Ubuntu version — 22.04 when using the Jetson device.

## 4. Clone and Setup Workspace

```bash
git clone https://github.com/AAU-Space-Robotics/drone-software.git
cd drone-software
bash setup/setup_workspace_jetson.sh
```

This script installs required dependencies and external components used by this workspace (including Micro XRCE Agent and camera dependencies).

## 5. Build and Source

```bash
cd ~/drone-software
colcon build
source install/setup.bash
```

> The Jetson Orin Nano has more CPU cores and significantly more compute than the Pi 5. You can speed up builds with parallel jobs:
> ```bash
> colcon build --parallel-workers 4
> ```

## 6. Flight Controller Link Check

With Cube Orange configured and connected on TELEM2, and using the Jetson's UART header pin:
```bash
MicroXRCEAgent serial --dev /dev/ttyTHS1 -b 921600
```

If connection fails:
- Confirm cable TX/RX are crossed correctly
- Confirm TELEM2 baud and UXRCE settings in PX4
- Confirm user is in `dialout` group
- Confirm `nvgetty` serial console is disabled (see Section 2)
- Confirm expected device node exists in `/dev`

## 7. Launch Stack

```bash
cd ~/drone-software
source install/setup.bash
ros2 launch thyra thyra.launch.py
```

## Hardware Notes

### Power
The Jetson Orin Nano Developer Kit requires a **5V DC barrel jack (5.5mm/2.5mm)** supply rated for at least 4A. Power directly from the drone's power distribution if onboard — use a suitable UBEC or regulator.

### UART Wiring to Cube Orange TELEM2

| Jetson 40-pin Header | Signal | Cube Orange TELEM2 |
|---|---|---|
| Pin 8 (TXD) | TX → RX | Pin 3 (RX) |
| Pin 10 (RXD) | RX → TX | Pin 2 (TX) |
| Pin 6 or 9 (GND) | GND | Pin 6 (GND) |

> TX/RX must be **crossed** between devices. Do not connect 5V from TELEM2 to the Jetson — the Jetson must be powered independently.

### GPIO Voltage Levels
The Jetson Orin Nano 40-pin header operates at **3.3V logic**. The Cube Orange TELEM2 also uses 3.3V logic — no level shifting is required.

## References

- [Physical Drone Setup](Physical-Drone-Setup)
- [asr_autopilot Package](asr_autopilot-Package)
- [Troubleshooting](Troubleshooting)
- [JetPack SDK Manager](https://developer.nvidia.com/sdk-manager)
- [ROS 2 Humble Installation](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)

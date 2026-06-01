# Physical Setup: Raspberry Pi 5

Status: Deprecated / legacy (archived)

Note: Jetson Orin is now the primary supported companion computer and should be used for all new bring-ups. This Raspberry Pi 5 page is retained for historical reference only and may contain outdated steps; follow the Jetson Orin setup for current instructions.

This page documents the older Raspberry Pi 5 setup flow (legacy):
- ROS 2 Jazzy
- Raspberry Pi 5 (legacy)
- Serial link to Cube Orange over TELEM2

## 1. OS and Base Access

Install Ubuntu Server 24.04 (64-bit) for Raspberry Pi 5.

Recommended during imaging:
- Enable SSH
- Set hostname and user
- Configure Wi-Fi if used

After first boot:

```bash
sudo apt update && sudo apt upgrade -y
```

## 2. Enable UART for PX4 Link

On Pi 5, UART configuration differs from Pi 4. Ensure the serial port used by Micro XRCE Agent is available.

Edit config:

```bash
sudo nano /boot/firmware/config.txt
```

Ensure these entries exist:

```text
enable_uart=1
dtoverlay=uart0-pi5
dtoverlay=disable-bt
```

Grant serial access:

```bash
sudo usermod -a -G dialout $USER
```

Reboot:

```bash
sudo reboot
```

## 3. Install ROS 2 Jazzy

Install ROS 2 Jazzy (base installation is sufficient for onboard use).

After install, verify:

```bash
source /opt/ros/jazzy/setup.bash
ros2 --help
```

## 4. Clone and Setup Workspace (legacy)

This section documents the legacy Pi setup script; use the Jetson setup for current work.

```bash
git clone https://github.com/AAU-Space-Robotics/drone-software.git
cd drone-software
# Legacy (archived) Pi setup script — Jetson is the recommended platform
bash setup/setup_workspace_pi.sh
```

This script installs required dependencies and external components used by the legacy Pi workflow (including Micro XRCE Agent and camera dependencies). It is provided for historical reference and is not actively maintained.

## 5. Build and Source

```bash
cd ~/drone-software
colcon build
source install/setup.bash
```

## 6. Flight Controller Link Check

With Cube Orange configured and connected on TELEM2:

```bash
MicroXRCEAgent serial --dev /dev/ttyAMA0 -b 921600
```

If connection fails:
- Confirm cable TX/RX are crossed correctly
- Confirm TELEM2 baud and UXRCE settings in PX4
- Confirm user is in dialout group
- Confirm expected device node exists in /dev

## 7. Launch Stack

```bash
cd ~/drone-software
source install/setup.bash
ros2 launch thyra thyra.launch.py
```

## 8. Operational Notes

- Keep QGroundControl running during bring-up
- Keep GCS heartbeat active when flying offboard
- Validate camera and sensor nodes before arming

## References

- [Physical Drone Setup](Physical-Drone-Setup)
- [asr_autopilot Package](asr_autopilot-Package)
- [Troubleshooting](Troubleshooting)

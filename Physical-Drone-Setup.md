# Physical Drone Setup

This section documents hardware and onboard software bring-up for real-flight operation.

## Platform Pages

- [Raspberry Pi 5 Setup](Physical-Setup-Raspberry-Pi-5)
- [Jetson Orin Setup (Draft)](Physical-Setup-Jetson-Orin-Draft)

## Wiring Baseline (Cube Orange <-> Onboard Computer)

Use TELEM2 on Cube Orange for onboard companion communication.

Typical UART mapping:
- Companion TX -> Cube RX (TELEM2)
- Companion RX -> Cube TX (TELEM2)
- Companion GND -> Cube GND

Always verify exact pinout for your cable harness before power-on.

## PX4 Parameter Baseline

Set in QGroundControl:

```text
MAV_1_CONFIG = TELEM 2
SER_TEL2_BAUD = 921600
UXRCE_DDS_CFG = TELEM2
```

Reboot flight controller after updates.

## Validation Checklist

- QGroundControl connects and shows healthy vehicle status
- Micro XRCE Agent can connect on expected transport
- ROS 2 nodes receive PX4 state topics
- Action server /asr/thyra/in/drone_command is available

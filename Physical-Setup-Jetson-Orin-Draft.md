# Physical Setup: Jetson Orin (Draft)

Status: Draft / not validated end-to-end yet.

This page exists to reserve the platform workflow and avoid hidden setup knowledge while implementation is in progress.

## Current Intent

Jetson Orin is intended as an alternative onboard compute platform with similar logical stack:
- ROS 2 Jazzy workspace
- Micro XRCE Agent bridge to Cube Orange
- Same high-level launch and command interfaces

## Known Open Work

- Validate Ubuntu + ROS 2 Jazzy combination for the chosen Jetson image
- Confirm UART device naming and permissions for Micro XRCE Agent
- Confirm camera/perception dependency compatibility on Jetson
- Validate thermal and power behavior under sustained mission load
- Add tested setup script path and exact commands

## Planned Bring-Up Template

1. Install OS and baseline packages
2. Install ROS 2 Jazzy
3. Clone workspace and run setup script
4. Build with colcon
5. Validate TELEM2 link to Cube Orange
6. Run physical launch and command sanity checks

## Temporary Guidance

Jetson Orin is the intended primary platform. While this page is a draft, prefer Jetson-first bring-up where possible. Raspberry Pi 5 is kept only as a legacy reference:
- Primary (recommended): [Jetson Orin (primary)](Physical-Setup-Jetson-Orin-Draft)
- Legacy reference: [Physical Setup: Raspberry Pi 5](Physical-Setup-Raspberry-Pi-5)

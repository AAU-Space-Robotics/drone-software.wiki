# Onboard PC Setup

This page documents onboard computer setup for the physical drone companion computer.

## Goal

Prepare the onboard PC so it can run the ROS 2 stack and communicate with the FCU over the configured companion link.

## Choose Platform Setup

- [Physical Setup: Jetson Orin (primary)](Physical-Setup-Jetson-Orin-Draft)
- [Physical Setup: Raspberry Pi 5 (legacy)](Physical-Setup-Raspberry-Pi-5)

## Minimum Validation

After completing platform setup:

1. Confirm ROS 2 environment is installed and sourced.
2. Confirm serial device for FCU link is present.
3. Confirm Micro XRCE Agent can start on the expected transport.
4. Confirm ROS 2 receives FCU state topics.
5. Confirm the action server is available after launch.

## Completion Criteria

System bring-up is complete when all of the following are true:

- Onboard PC boots reliably and can run the ROS 2 stack
- FCU link is stable and topics are visible in ROS 2
- Launch sequence starts without transport errors
- Drone command action interface is reachable
- Ready for mission-level testing from [Getting Started](Getting-Started)
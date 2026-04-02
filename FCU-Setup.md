# FCU Setup

This page documents flight controller unit (FCU) setup for the physical drone.

## Goal

Configure the FCU in QGroundControl using the team's current parameter baseline, then verify motor setup and the companion-link transport settings.

## Prerequisites

- Physical wiring between onboard computer and FCU is complete
- QGroundControl is installed and can connect to the FCU
- The team's current FCU parameter file from the drone-software project is available

## Recommended Workflow

1. Connect the FCU to QGroundControl.
2. Import the team's current FCU parameter file.
3. Reboot the FCU and reconnect.
4. Verify motor mapping and spin direction with QGroundControl motor test before arming.
5. Verify transport parameters for the onboard serial link.

## Required Transport Parameters

Set and verify these values in QGroundControl:

```text
MAV_1_CONFIG = TELEM 2
SER_TEL2_BAUD = 921600
UXRCE_DDS_CFG = TELEM2
```

## Validation

- FCU reconnects cleanly after reboot
- Motor test directions match expected frame layout
- Serial transport parameters match onboard companion configuration
- FCU telemetry is visible in QGroundControl

## Completion Criteria

Move to [Onboard PC Setup](Onboard-PC-Setup) when all of the following are true:

- Team FCU parameter file is imported and persisted after reboot
- Motor mapping and spin direction are verified
- TELEM2 transport parameters are correct
- FCU reports healthy status in QGroundControl
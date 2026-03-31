# Troubleshooting

## Micro XRCE Agent Cannot Connect (Serial)

Checks:
- UART enabled in Pi config
- Correct serial device path (Pi 5 commonly /dev/ttyAMA0)
- User in dialout group
- Cube Orange TELEM2 parameters set and FC rebooted

Command:

```bash
MicroXRCEAgent serial --dev /dev/ttyAMA0 -b 921600
```

## Action Server Not Found

If /asr/thyra/in/drone_command is missing:
- Ensure workspace is sourced
- Ensure thyra launch is running
- Verify asr_autopilot node started successfully

Quick checks:

```bash
source install/setup.bash
ros2 action list | grep drone_command
ros2 node list | grep autopilot
```

## Drone Disarms Shortly After Arm

Likely causes:
- No follow-up control command after arming
- Missing GCS heartbeat
- Safety thresholds too strict for current test setup

Checks:
- Keep heartbeat publisher active
- Send next command shortly after arm
- Review safety parameters in thyra config

## Camera Node Errors

If RealSense fails to start:
- Confirm SDK and ROS wrapper installation
- Confirm device presence and USB link quality
- Replug camera and retest with minimal launch

## Topic Data Missing or Stale

Checks:
- Confirm namespace assumptions (/asr/thyra)
- Confirm QoS expectations for best-effort topics
- Verify simulation vs physical position source configuration

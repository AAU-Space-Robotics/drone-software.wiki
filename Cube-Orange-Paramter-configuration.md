## Cube Orange Parameter Configuration

A number of parameters must be configured in the Cube Orange parameter file. A pre-configured parameter file is available in this repository and can be used as a starting point.

### Servo Configuration

In QGroundControl, the AUX output must be configured to allow the onboard PC to communicate with the servo. Currently, the servo is connected to **AUX1**.

To configure the servo, the following parameter must be set in the params file:

| Sys ID | Comp ID | Parameter | Value | Type |
|--------|---------|-----------|-------|------|
| 1 | 1 | `PWM_AUX_FUNC1` | 201 | 6 |

The value `201` follows the format `20x`, where `x` corresponds to the AUX port ID being accessed (e.g., `206` would target AUX6, the last available AUX port).

### PWM Limits

For the Savox SH servo — and servos in general — the PWM minimum and maximum values must also be configured:

**Maximum:**

| Sys ID | Comp ID | Parameter | Value | Type |
|--------|---------|-----------|-------|------|
| 1 | 1 | `PWM_AUX_MAX1` | 2200 | 6 |

**Minimum:**

| Sys ID | Comp ID | Parameter | Value | Type |
|--------|---------|-----------|-------|------|
| 1 | 1 | `PWM_AUX_MIN1` | 1200 | 6 |
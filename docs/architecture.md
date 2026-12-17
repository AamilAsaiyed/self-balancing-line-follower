# Architecture and validation

## Signal flow

```text
IMU samples → complementary tilt estimate → pitch PID → signed wheel demand
IR line sensors → steering correction → left/right wheel demand
```

## Implementation notes

- Fuse gyroscope integration for fast motion with the accelerometer’s lower-frequency gravity estimate.
- Tune the pitch PID on the physical chassis, then introduce line steering as differential demand without starving the balance loop.
- Compare recovery on straight and curved track sections and monitor battery-dependent tuning shifts.

## Evidence and constraints

1st place at LAKSHYA 2.0, L.D. College of Engineering. Battery sag, center of mass and track friction affect recovery. No numeric disturbance-response claim without recorded traces.

Exact wiring, firmware revisions and run commands should be documented against the original implementation before labeling the project reproducible. Do not assume values from similar builds.
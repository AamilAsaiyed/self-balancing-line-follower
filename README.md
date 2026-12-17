# Self-Balancing Line-Following Robot

Two-wheel pitch control and IR steering; 1st place at LAKSHYA 2.0.

**Technical study** · C++, IMU fusion, PID

## Scope and contribution

Team lead; balancing firmware, embedded integration and tuning on the competition chassis.

## System architecture

```text
IMU samples → complementary tilt estimate → pitch PID → signed wheel demand
IR line sensors → steering correction → left/right wheel demand
```

## How it was built and checked

1. Fuse gyroscope integration for fast motion with the accelerometer’s lower-frequency gravity estimate.
2. Tune the pitch PID on the physical chassis, then introduce line steering as differential demand without starving the balance loop.
3. Compare recovery on straight and curved track sections and monitor battery-dependent tuning shifts.

## Results and limitations

1st place at LAKSHYA 2.0, L.D. College of Engineering. Battery sag, center of mass and track friction affect recovery. No numeric disturbance-response claim without recorded traces.

## Contents

| Path | Purpose |
| --- | --- |
| [`docs/architecture.md`](docs/architecture.md) | Engineering details and validation boundary |
| [`media/README.md`](media/README.md) | Project-specific evidence index |

**Source status:** This is a project write-up. The original implementation has not been verified for public release, so this repository does not provide flashable firmware or runnable source.

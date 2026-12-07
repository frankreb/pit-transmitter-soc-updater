# PIT SimBridge Firmware — RAUC A/B (V2)

latest: 1.2.31
bundle: https://raw.githubusercontent.com/frankreb/pit-transmitter-soc-updater/master/pit-simbridge-1.2.31.raucb
min_version: 1.2.6
size: 53905556

## Release Notes
- Faster car motion for force feedback and motion rigs (needs PIT
  Receiver V4 4.10.0).
- Road feel: new Slides effect. The wheel turns into a slide to help
  you catch it.
- Bumps and kerbs come from the receiver's bump measurement.
- A short gap in the car's signal no longer drops the force.
- Reverse force switch per wheel (the Logitech G923 needs it on).
- Receiver: FFB & motion calibration replaces gyro calibration and
  IMU mounting.
- Your Wi-Fi and settings are kept across the update.
- Installs into the inactive A/B slot and reboots into it (automatic rollback if
  it fails to boot).

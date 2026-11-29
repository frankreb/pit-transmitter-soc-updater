# PIT SimBridge Firmware — RAUC A/B (V2)

latest: 1.2.30
bundle: https://raw.githubusercontent.com/frankreb/pit-transmitter-soc-updater/master/pit-simbridge-1.2.30.raucb
min_version: 1.2.6
size: 53893268

## Release Notes
- Race control: a station is either plain driving or managed by race control
  (PitLabs HUB 1.3.7 or the phone app).
- Pre-race driver check: with the car held, each driver steers both ways and
  presses gas and brake; race control sees who is ready.
- Race data on the car's screen: start lights, laps, place and the result
  (needs PIT Receiver V4 4.8.23 and transmitter MCU 1.3.9).
- The phone app shows the station's error messages.
- Fixed: the status LED showed wrong colours on some transmitters.
- Fixed: transmission stops when the pedals are unplugged or the profile
  changes while driving.
- Your Wi-Fi and settings are kept across the update.
- Installs into the inactive A/B slot and reboots into it (automatic rollback if
  it fails to boot).

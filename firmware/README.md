# Firmware and embedded systems

This document describes the state of the firmware and embedded software of the seismological station.

Translated from [`../docs/original-es/firmware-README.md`](../docs/original-es/firmware-README.md).

## 1. Main embedded system

The station does not need external microcontrollers (such as Arduino, ESP32 or FPGA) for the primary seismic acquisition. All digitization, synchronization and transmission is handled by the dedicated electronics of the Raspberry Shake 4D board:

- Embedded operating system: Raspberry Shake OS (Debian-based Linux distribution).
- Acquisition server: native SeedLink daemon running on local TCP port 18000.
- Conversion and calibration: the board has dedicated ADC converters (24 bits for the geophone and 19 bits for the accelerometers), factory calibrated.
- Time synchronization: integrated NTP daemon that synchronizes the system clock over the Ethernet/Wi-Fi connection.

## 2. SeedLink service configuration

For the pipeline software to connect from the processing computer, the SeedLink service must be active on the station:

1. Open the Raspberry Shake web interface (`http://rs.local` or the station IP).
2. Go to `Settings` -> `Data`.
3. Check that the `SeedLink Server` option is enabled (`ON`).
4. The standard listening port on the local network is `18000`.

Transmission uses the MiniSEED format in low-latency blocks, without any externally compiled firmware.

# Hardware and physical mounting

This folder documents the physical specifications of the seismological station, the integrated sensors and the mechanical mounting.

Translated from [`../docs/original-es/hardware-README.md`](../docs/original-es/hardware-README.md).

## 1. Acquisition platform: Raspberry Shake 4D (RE626)

The station runs on the integrated Raspberry Shake 4D hardware mounted on a Raspberry Pi 3B+ single-board computer.

### Integrated sensors

- Vertical geophone (channel `EHZ`):
  - Natural frequency: 4.5 Hz (nominal damping ~0.6).
  - Analog-to-digital converter: 24 bits.
  - Sensitivity: aimed at weak ground velocities (microtremors and local/regional earthquakes).
- Triaxial MEMS accelerometers (channels `ENZ`, `ENN`, `ENE`):
  - Dynamic range: ±2g.
  - Analog-to-digital converter: 19 bits.
  - Sensitivity: aimed at strong-motion accelerations (avoids geophone saturation during nearby events).

### Sampling and digitization

- Continuous sampling rate: 100 Hz (100 samples per second) on the 4 channels simultaneously.
- Time synchronization: high-precision NTP client against network time servers (deviation < 0.2 s from UTC).

## 2. Enclosure and mounting base

This deployment uses the standard enclosure and rigid base supplied by Raspberry Shake, with no additional 3D-printed parts:

- Enclosure: transparent acrylic case with mechanical fixing screws.
- Levelling base: three adjustable feet for fine horizontal adjustment.
- Bubble level: integrated on the printed circuit board for visual calibration on site.
- Anchoring and isolation:
  1. Placed on solid concrete floor in the laboratory (avoiding resonant surfaces such as desks or floating floors).
  2. Axis marked "North" aligned with geographic north.
  3. Covered with an insulating dome to reduce the effect of air currents and sudden temperature changes.

## 3. CAD design folder (cad_3d/)

The `cad_3d/` subfolder is reserved, as part of the standard FabLabs structure, for future projects or adaptations that need custom 3D-printed enclosures, magnetic coupling bases or laser-cut boxes. For the current station, the factory base meets the requirements of rigidity and seismic decoupling.

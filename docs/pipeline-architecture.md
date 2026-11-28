# Seismic pipeline architecture

This document describes the technical design and the signal processing flow of the seismic monitoring system for station RE626 (Raspberry Shake 4D), developed at Universidad San Francisco de Quito (USFQ).

Translated from [`original-es/ARQUITECTURA_PIPELINE.md`](original-es/ARQUITECTURA_PIPELINE.md).

## 1. System overview

The main goal of the pipeline is to detect real seismic events and effectively filter local anthropogenic noise (vehicle traffic, laboratory machinery, pedestrian activity), operating continuously 24 hours a day, 7 days a week.

The system has five main stages:

1. Continuous acquisition on the local network (LAN) using the SeedLink protocol.
2. Causal digital filtering in real time.
3. Trigger detection with the STA/LTA algorithm (primary P wave).
4. Multi-station confirmation and veto through FDSN queries.
5. Classification and phase picking with neural networks (PhaseNet).

```
   [Station RE626 (LAN)]
             │
             ▼
   [SeedLink acquisition (port 18000)]
             │
             ▼ (30 s blocks)
   [Causal digital filtering]
   - High-pass (0.7 Hz, order 2)
   - IIR notch cascade ([29.79, 18.07, 42.24] Hz, Q=30)
   - Band-pass (2.0 - 20.0 Hz, order 4)
             │
             ▼
   [STA/LTA detector (EHZ channel)]
             │
      ┌──────┴────────────────────────┐
      ▼                               ▼
[No trigger]                  [Trigger detected]
 (Discarded)                   (Provisional record)
                                      │
                                      ▼
                        [Wait for FDSN latency (70 min)]
                                      │
                                      ▼
                        [Multi-station FDSN query]
                        - Station R2A1F (1.0 km)
                        - Station R53D1 (6.3 km)
                                      │
                         ┌────────────┴────────────┐
                         ▼                         ▼
                 [Coincidence >= 1]        [No coincidence]
                         │                         │
                         ▼                         ▼
                  [Confirmed event]          [Local noise veto]
                  (Status: KEPT)            (Status: VETO)
                         │
                         ▼
                  [PhaseNet analysis]
                  - 3C channels / EHZ
                  - P and S wave picking
                         │
                         ▼
                  [CSV persistence and web viewer]
```

## 2. Signal acquisition

- Protocol: SeedLink (TCP port 18000 on the local area network).
- Monitored channels:
  - EHZ: high-sensitivity vertical geophone (velocity, m/s).
  - ENZ, ENN, ENE: triaxial MEMS accelerometers (acceleration, m/s²).
- Sampling rate: 100 samples per second (100 Hz).
- Block processing: 30 second segments, to balance detection latency against computational load.

## 3. Digital filtering chain

To preserve temporal causality and avoid artificial precursors before the arrival of seismic waves, all filtering in the detection stage is causal (IIR / SOS):

1. High-pass filter:
   - Cutoff frequency: 0.7 Hz.
   - Type: Butterworth, order 2.
   - Purpose: remove DC offset drift and low-frequency trends.

2. Band-stop filters (cascaded IIR notch):
   - Configured frequencies (`deteccion.notch`): [29.79, 18.07, 42.24] Hz.
   - Quality factor (`deteccion.notch_q`): Q = 30 for each second-order section (SOS).
   - Implementation: one SOS section is computed per frequency with `scipy.signal.iirnotch` and `tf2sos`, and they are applied in series in `Filters._apply`.
   - Purpose:
     - 18.07 Hz: suppresses the main structural mechanical resonance identified inside the seismic passband.
     - 29.79 Hz and 42.24 Hz: suppress high-frequency spectral lines identified in the ambient noise map of the site.

3. Band-pass filter:
   - Frequency range: 2.0 Hz to 20.0 Hz.
   - Type: Butterworth, order 4.
   - Purpose: isolate the typical spectrum of local and regional earthquakes, removing high-frequency noise.

## 4. Detection algorithm (STA/LTA)

The ratio between the short-term average and the long-term average is used (classic STA/LTA):

- Short window length (STA): 1.0 second.
- Long window length (LTA): 20.0 seconds.
- Trigger threshold (trigger on): 3.2.
- Release threshold (trigger off): 1.4.

When the STA/LTA ratio exceeds the trigger threshold, an event is created with an exact UTC timestamp and stored with provisional status.

## 5. Multi-station veto through FDSN

Because the laboratory has frequent local disturbances, an isolated station would produce many false alarms. The system implements a cross-veto scheme with nearby reference seismic stations:

- Station R2A1F: about 1.0 km away.
- Station R53D1: about 6.3 km away.

### Veto mechanism

1. The reference stations publish their data through FDSN servers with a usual delay of about 60 to 70 minutes.
2. The system schedules an automatic check 70 minutes after each provisional detection at RE626.
3. The traces of the reference stations are downloaded for the same time window (with an arrival time tolerance of ±5 seconds and an overlap of ±2 seconds).
4. Classification criterion:
   - KEPT (confirmed): the trigger was recorded simultaneously in at least one of the reference stations within the expected wave travel window.
   - VETO (discarded): the signal was observed only at RE626, indicating local anthropogenic noise or a direct impact on the laboratory structure.

## 6. Phase classification with PhaseNet

For events classified as confirmed (KEPT), the PhaseNet deep learning model (Zhu & Beroza, 2019), optimized for CPU, is run:

- Input: triaxial signals (ENZ, ENN, ENE), or the vertical channel triplicated if the horizontal channels have a low signal-to-noise ratio.
- PhaseNet preprocessing: band-pass filter from 1.0 to 45.0 Hz with zero-phase correction.
- Output: arrival probabilities for compressional (P) and shear (S) waves.
- Acceptance threshold: minimum probability of 0.15.

## 7. Persistence and visualization

- Storage: flat CSV files, rotated periodically. This approach removes the dependency on external database engines or cloud services, ensuring autonomous operation.
- User interface: lightweight Python web server serving an interactive HTML5/Canvas interface, available locally on port 8080.

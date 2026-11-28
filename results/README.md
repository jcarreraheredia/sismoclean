# Experimental results and performance metrics

This folder gathers the scientific figures, operating statistics and validation results of the seismological system of station RE626.

Translated from [`../docs/original-es/results-README.md`](../docs/original-es/results-README.md) and, for the first three figures, from [`../docs/original-es/media-README.md`](../docs/original-es/media-README.md).

## 1. Summary figures (moved from `media/`)

### 01_before_after_filtering.png

Direct comparison of the signal recorded by station RE626:

- Top panel: raw input signal with mechanical disturbances, DC drift and ambient noise.
- Middle panel: signal after the causal filtering chain (high-pass 0.7 Hz, notch tuned to 18.07 Hz and band-pass 2.0 to 20.0 Hz). The signal-to-noise ratio increases markedly, highlighting the seismic phases.
- Bottom panel: power spectral density (PSD by Welch's method), showing the removal of spurious low frequencies and the strong attenuation of the 18.07 Hz resonance.

### 02_seismic_event_detection.png

Automatic detection of a regional earthquake at station RE626:

- Top panel: filtered waveform on the vertical channel (EHZ) with the P wave arrival marked at t = 0 s.
- Bottom panel: continuous time evolution of the STA/LTA ratio (1 s / 20 s), showing the crossing of the trigger threshold (3.2) and the event activation window.

### 03_noise_vs_earthquake_discrimination.png

Key comparison of the multi-station veto mechanism:

- Left column (confirmed real earthquake): the event triggers at RE626 and is recorded coherently at the reference stations R53D1 (6.3 km) and R2A1F (1.0 km), and is classified as KEPT.
- Right column (vetoed local noise): a high-energy transient (footstep or laboratory vibration) activates the detector at RE626, but the reference stations stay quiet. The system classifies the event as VETO and discards the false alarm.

## 2. Validation figures

### fig_kept_waveform.png

Waveform of a confirmed regional earthquake (event classified as KEPT).

- The P wave arrival and the later phases are clearly identified both at station RE626 and at the reference stations R2A1F (1.0 km) and R53D1 (6.3 km).
- The time correlation between the three stations confirms the tectonic origin of the event.

### fig_veto_waveforms.png

Representative example of a false trigger caused by local anthropogenic noise (event classified as VETO).

- A high-energy transient is seen at station RE626 (mechanical origin or building vibration).
- The reference stations R2A1F and R53D1 stay at background noise levels, showing that the disturbance was purely local and justifying its automatic rejection.

### fig_confirmation.png

Decision scheme and statistical flow of the deferred (70 minute) confirmation and veto system.

### fig_timeline.png

Time coverage diagram showing the continuity of acquisition in 30 second blocks, the tracking of packet arrival latency and the resolution of time gaps.

### fig_status.png

Distribution of states in the set of audited alerts:

- Total provisional triggers.
- Share of events vetoed by single-station detection (local noise).
- Share of events confirmed by multi-station coincidence.

## 3. Key performance metrics

During the audit sessions and continuous testing of the pipeline:

- Local noise rejection rate (veto rate): 80.2 % of the provisional triggers were correctly discarded because they had no correlation at the neighbouring stations.
- Acquisition coverage: 88.0 % to 99.5 % data packet availability in stable periods.
- Confirmed false alarms: zero multi-station false positives recorded during night-time control windows.

The poster ([`../docs/original-es/poster_cientifico_sismografo.pdf`](../docs/original-es/poster_cientifico_sismografo.pdf)) gives the breakdown: 184 events analysed in production; 89 VETO (48.4 %), 22 KEPT (12.0 %), 73 PENDING (39.7 %); veto rate 80.2 % (89 of 111 evaluated events), 95 % Wilson confidence interval 71.8 % to 86.5 %.

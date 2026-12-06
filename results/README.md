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

Waveform of a confirmed event (`RE626_20261020T212551_748Z`, 2026-10-20 21:25:51.748 UTC, classified as KEPT).

- Top three panels: filtered vertical velocity (`EHZ`, µm/s) at `RE626` (`trigger=1`), `R2A1F` (`trigger=0`), and `R53D1` (`trigger=1`), showing multi-station confirmation by `R53D1` (6.3 km away).
- Bottom panel: 3-component accelerometer channels (`ENZ`, `ENN`, `ENE`, filtered 1–45 Hz) at `RE626` used as the 3C input for PhaseNet phase picking.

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

Audited from the production window on **2026-10-20, 19:18:58 to 22:38:24 UTC** (3 h 19 min 26 s; reproducible from [`../data/processed/eventos_auditoria.csv`](../data/processed/eventos_auditoria.csv), [`../data/processed/canales.csv`](../data/processed/canales.csv), and [`../data/processed/bloques.csv`](../data/processed/bloques.csv)):

- **Algorithmic veto rate:** **80.2 %** (89 VETO out of 111 resolved events; 95 % Wilson confidence interval: 71.8 % to 86.5 %). Breakdown across the 184 triggers in the window: 89 VETO (48.4 %), 22 KEPT (12.0 %: 15 confirmed by `R53D1` only, 7 by `R2A1F` only, 0 by both), and 73 PENDING (39.7 %: 69 after the 70-minute FDSN cutoff at 21:28:25 UTC plus 4 with incomplete traces). This reflects algorithmic decisions and has not yet been benchmarked against an external catalog (IG-EPN/USGS).
- **Acquisition coverage:** **88.0 %** (352 of 400 expected 30 s blocks processed; 48 missing blocks; maximum gap 927.7 s / 15.5 min).
- **Pick repeatability and timing:** PhaseNet picks on `RE626_20261020T212551_748Z` and a duplicate trigger 6.3 s earlier agreed within `Δpick ≈ 0.13 s` (nominal NTP synchronization error `< 0.2 s`).

The English scientific poster ([`../docs/scientific-poster.pdf`](../docs/scientific-poster.pdf) / [`../docs/scientific-poster.png`](../docs/scientific-poster.png)) reports the same breakdown.

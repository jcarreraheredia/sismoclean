# USFQ LEOPARD Seismograph: noise-robust event detection for a Raspberry Shake 4D station

Universidad San Francisco de Quito (USFQ), LEOPARD Laboratory, Department of Physics, Quito, Ecuador

This repository is the EL-BONGO WP2 FabLabs record of **sismoclean**, a seismic processing pipeline written by José Fernando Carrera Heredia for station RE626.

## Purpose

To run a seismic station built on open instrumentation reliably in an environment with high anthropogenic noise (footsteps, vehicle traffic, laboratory equipment). An isolated station in such a place produces continuous false alarms. The pipeline keeps the station useful without dedicated infrastructure by checking each local trigger against nearby public stations and discarding those seen only locally.

## Hardware

- Raspberry Shake 4D, station code `RE626` (network `AM`), on a Raspberry Pi 3B+, in Cumbayá on the USFQ campus (site altitude: 2,320 m, per StationXML metadata).
- Channel `EHZ`: vertical 4.5 Hz geophone, 24-bit ADC.
- Channels `ENZ`, `ENN`, `ENE`: triaxial MEMS accelerometer, ±2g, 19-bit ADC.
- 100 Hz sampling on all four channels; NTP time synchronization.
- Factory enclosure and levelling base on a solid concrete floor, under an insulating dome. No custom parts.

Details: [hardware/README.md](hardware/README.md).

## Pipeline stages

1. **Acquisition:** MiniSEED over SeedLink on the local network (port 18000), so the station needs no open ports to the Internet.
2. **Causal filtering** of each 30 s block: high-pass 0.7 Hz (Butterworth, order 2); cascade of IIR notch filters at 29.79, 18.07 and 42.24 Hz (Q = 30), for the main structural resonance of the laboratory (18.07 Hz) and high-frequency lines; band-pass 2.0 to 20.0 Hz (Butterworth, order 4).
3. **STA/LTA detection** on `EHZ`: STA 1.0 s, LTA 20.0 s, trigger on 3.2, off 1.4. A provisional alert is issued immediately.
4. **Deferred multi-station veto:** 70 minutes after each trigger (the Raspberry Shake FDSN archive lags about 60 minutes), traces of the reference stations R2A1F (about 1.0 km) and R53D1 (about 6.3 km) are downloaded. A coincidence within ±5 s at one or more stations gives **KEPT**; a trigger seen only at RE626 gives **VETO**.
5. **PhaseNet phase picking** of P and S arrivals on KEPT events (threshold 0.15).
6. **Storage and display:** rotated CSV files and a local HTML5/Canvas web viewer (`http://127.0.0.1:8080/`).

Details: [docs/pipeline-architecture.md](docs/pipeline-architecture.md). Installation and operation: [docs/operations-manual.md](docs/operations-manual.md).

## Reported results

Results from the production audit window on **2026-10-20, 19:18:58 to 22:38:24 UTC** (3 h 19 min 26 s; reproducible from [`data/processed/eventos_auditoria.csv`](data/processed/eventos_auditoria.csv), [`data/processed/canales.csv`](data/processed/canales.csv), and [`data/processed/bloques.csv`](data/processed/bloques.csv)):

- **Algorithmic veto rate:** **80.2 %** — 89 of 111 resolved triggers discarded as single-station local noise (95 % Wilson confidence interval: 71.8 % to 86.5 %). Across the 184 triggers in the audit window: 89 VETO (48.4 %), 22 KEPT (12.0 %: 15 confirmed by R53D1 only, 7 by R2A1F only, 0 by both), and 73 PENDING (39.7 %: 69 after the 70-minute FDSN cutoff at 21:28:25 UTC plus 4 with incomplete traces). This is an algorithmic decision rate; no external seismic catalog (IG-EPN/USGS) ground-truth comparison has been performed yet.
- **Pick repeatability and timing:** for the confirmed KEPT event `RE626_20261020T212551_748Z` (2026-10-20 21:25:51.748 UTC) and a duplicate trigger 6.3 s earlier, PhaseNet picks agreed within **Δpick ≈ 0.13 s**. Nominal NTP synchronization accuracy is `< 0.2 s`, well inside the ±5.0 s multi-station veto tolerance.
- **Acquisition coverage:** **88.0 %** — 352 of 400 expected 30 s blocks processed during the audit window (48 missing blocks; maximum gap 927.7 s / 15.5 min).

Figures: [results/](results/).

## Folder guide

| Folder | Content |
| --- | --- |
| [`docs/`](docs/) | [Pipeline architecture](docs/pipeline-architecture.md), [operations manual](docs/operations-manual.md), [scientific poster (EN)](docs/scientific-poster.pdf), [references](docs/references.md); original Spanish markdown documents in [`docs/original-es/`](docs/original-es/) |
| [`data/`](data/) | Sample MiniSEED trace (`raw/`) and pipeline CSV outputs (`processed/`, including `eventos_auditoria.csv`) from 2026-10-20 |
| [`software/`](software/) | Python package `vivo` (`src/vivo/`), launcher `run.sh`, installers, YAML configuration, diagnostic scripts, offline `tests/fixtures/`, systemd templates, web viewer |
| [`firmware/`](firmware/) | No custom firmware: the station runs Raspberry Shake OS with its SeedLink server. Setup notes only |
| [`hardware/`](hardware/) | Sensors and mounting; `cad_3d/` placeholder (TODO) |
| [`results/`](results/) | Filtering, detection, veto and coverage figures |
| [`media/`](media/) | Placeholder for station photographs (TODO) |
| [`MAPPING.md`](MAPPING.md) | Every file of the source and where it is now |

Code comments, command-line messages and the viewer interface are in Spanish, and the configuration keys are Spanish words (`tiempos`, `deteccion`, `umbrales`). They are left unchanged because the code depends on them.

## Quick start

```bash
cd software
python3 -m venv .venv && source .venv/bin/activate
pip install torch==2.2.2 --index-url https://download.pytorch.org/whl/cpu
pip install -r requirements.txt
./run.sh setup --host <SHAKE_LAN_IP>
./run.sh preflight
./run.sh live        # continuous acquisition with deferred veto
./run.sh viewer      # http://127.0.0.1:8080/
```

To change the reference stations, edit `cluster`, `deteccion.umbrales` and `phasenet.compare_stations` in `software/config/config.yaml` ([operations manual](docs/operations-manual.md)).

## Authors and roles

- José Fernando Carrera Heredia, undergraduate physics student, Department of Physics, USFQ: design, implementation, documentation.
- Edgar Carrera, LEOPARD director, USFQ: supervision.

## Original repository

https://github.com/jcarreraheredia/sismoclean, pinned at commit [`5366d1fcadb206f1deb3550710469210c4da66c9`](https://github.com/jcarreraheredia/sismoclean/tree/5366d1fcadb206f1deb3550710469210c4da66c9) (26 November 2026). This repository starts from a single commit based on that version; the full development history is in the original repository.

## Equipment

The Raspberry Shake 4D RE626 is the unit acquired through the EL-BONGO physics project.

## Acknowledgement

Co-funded by the Erasmus+ Programme of the European Union, project EL-BONGO physics (101179251).

## License

MIT License, Copyright (c) 2026 José Fernando Carrera Heredia. See [LICENSE](LICENSE).

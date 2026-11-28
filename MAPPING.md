# Source to destination mapping

Source: https://github.com/jcarreraheredia/sismoclean at commit `5366d1fcadb206f1deb3550710469210c4da66c9`. Every file of that commit is listed. This repository starts from a single squashed commit; the full history stays in the original repository.

## Moved or renamed

| Source | Destination | Note |
| --- | --- | --- |
| `docs/ARQUITECTURA_PIPELINE.md` | `docs/pipeline-architecture.md` | Translated to English. Spanish original in `docs/original-es/ARQUITECTURA_PIPELINE.md` |
| `docs/MANUAL_OPERATIVO.md` | `docs/operations-manual.md` | Translated to English. Spanish original in `docs/original-es/MANUAL_OPERATIVO.md` |
| `docs/poster_cientifico_sismografo.pdf` | `docs/original-es/poster_cientifico_sismografo.pdf` | Unchanged |
| `results/poster_v7_1.png` | `docs/original-es/poster_v7_1.png` | Unchanged. Image of the Spanish poster |
| `media/01_antes_y_despues_filtrado.png` | `results/01_before_after_filtering.png` | Unchanged. Plot, not a setup photograph |
| `media/02_deteccion_evento_sismico.png` | `results/02_seismic_event_detection.png` | Unchanged. Plot |
| `media/03_discriminacion_ruido_vs_sismo.png` | `results/03_noise_vs_earthquake_discrimination.png` | Unchanged. Plot |

## Translated in place (Spanish original kept in `docs/original-es/`)

| Source | Spanish original |
| --- | --- |
| `README.md` (rewritten for WP2 FabLabs) | `docs/original-es/README.md` (author email removed) |
| `data/README.md` (plus a note on the actual file columns) | `docs/original-es/data-README.md` |
| `hardware/README.md` | `docs/original-es/hardware-README.md` |
| `hardware/cad_3d/README.md` (plus TODO) | `docs/original-es/hardware-cad_3d-README.md` |
| `firmware/README.md` | `docs/original-es/firmware-README.md` |
| `media/README.md` (now a placeholder; figure descriptions moved to `results/README.md`) | `docs/original-es/media-README.md` |
| `results/README.md` (plus descriptions of the three moved plots and the poster breakdown) | `docs/original-es/results-README.md` |

## Edited in place (comments and text only, no code or keys)

| File | Change |
| --- | --- |
| `software/config/config.example.yaml` | Comments translated. A private LAN IP address in a comment replaced with `<SHAKE_LAN_IP>` |
| `software/config/config.yaml` | Header comment translated |
| `software/requirements.txt` | Comments translated |
| `software/systemd/vivo-v5.service.in`, `software/systemd/vivo-viewer.service.in` | `Description=` lines and one comment translated |
| `software/logs/LEEME.txt`, `software/viewer/data/LEEME.txt` | Translated; file names kept because `.gitignore` and the code refer to them |

In the English docs, the example IP `192.168.1.50` became `<SHAKE_LAN_IP>`, and the clone URL in the operations manual points to this repository.

## Unchanged, same path

`.gitignore`, `LICENSE`, `data/raw/RE626_test.mseed`, `data/processed/bloques.csv`, `data/processed/canales.csv`, `data/processed/live.csv`, `data/processed/RE626_20261020T212551_748Z_R2A1F.csv`, `data/processed/RE626_20261020T212551_748Z_R53D1.csv`, `data/processed/RE626_20261020T212551_748Z_RE626.csv`, `results/fig_confirmation.png`, `results/fig_kept_waveform.png`, `results/fig_status.png`, `results/fig_timeline.png`, `results/fig_veto_waveforms.png`, `software/install.sh`, `software/install-systemd.sh`, `software/run.sh`, `software/scripts/diagnostico_red.sh`, `software/scripts/medir_retardo.py`, `software/scripts/rs_fdsn.py`, `software/src/vivo/__init__.py`, `software/src/vivo/__main__.py`, `software/src/vivo/cli.py`, `software/src/vivo/config.py`, `software/src/vivo/csvstore.py`, `software/src/vivo/engine.py`, `software/src/vivo/fdsn.py`, `software/src/vivo/phasenet_stage.py`, `software/src/vivo/seedlink.py`, `software/src/vivo/signal.py`, `software/src/vivo/traces.py`, `software/viewer/app.js`, `software/viewer/index.html`, `software/viewer/style.css`.

## New files

`MAPPING.md`, `docs/references.md`.

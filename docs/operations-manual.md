# Operations manual and deployment guide

This document describes the procedures for installing, configuring, checking and running the seismic monitoring system in production.

Translated from [`original-es/MANUAL_OPERATIVO.md`](original-es/MANUAL_OPERATIVO.md).

## 1. System requirements

### Operating system

- Recommended distribution: Ubuntu 20.04 LTS, 22.04 LTS or 24.04 LTS (x86_64 or ARM64).
- Disk space: at least 2 GB free for dependencies and trace storage.
- RAM: at least 2 GB (4 GB recommended for PhaseNet inference).

### Base system dependencies

On Debian/Ubuntu based systems:

```bash
sudo apt update
sudo apt install -y python3 python3-pip python3-venv chrony netcat-openbsd curl
```

## 2. Software installation

1. Clone or copy the repository on the host computer:

```bash
git clone https://gitmilab.redclara.net/el-bongo/wp2fablabs/usfq-leopard-seismograph.git
cd usfq-leopard-seismograph/software
```

2. Create and activate a Python virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

3. Install the Python dependencies.
The `torch==2.2.2+cpu` wheel is not hosted on the standard PyPI index, so it must be installed from the PyTorch repository before the requirements file:

```bash
pip install torch==2.2.2 --index-url https://download.pytorch.org/whl/cpu
pip install -r requirements.txt
```

> **Note on `install.sh`:** the `install.sh` script is designed for self-contained offline packages that expect local folders (`vendor/wheels/` and `.python/`). When this repository is cloned from Git, those heavy binaries are not included. If `install.sh` is run, it detects that the wheelhouse is missing and tries to install dependencies from the Internet, where the direct download of `torch==2.2.2+cpu` fails on PyPI without the `--index-url` flag shown above. In addition, the final offline replay check requires `tests/fixtures/hour1_*.mseed`, which are not included in this repository; in that case `install.sh` prints a warning (`AVISO`) and continues without aborting, and the step can be skipped with `./install.sh --no-preflight`. Manual installation with `venv` and `pip` is therefore recommended.

## 3. Network and station configuration

The main configuration file is `software/config/config.yaml`. It can also be configured interactively or with flags by running `./run.sh setup --host <SHAKE_LAN_IP>`.

### Essential parameters

```yaml
station:
  network: "AM"
  station: "RE626"
  location: "00"
  channels: ["EHZ", "ENE", "ENN", "ENZ"]
  fs: 100.0

seedlink:
  host: "<SHAKE_LAN_IP>"   # Local IP address of the Raspberry Shake (or rs.local)
  port: 18000
  timeout_s: 20

fdsn:
  base: "https://data.raspberryshake.org/fdsnws"
  verify_ssl: false      # Required because the TLS certificate of data.raspberryshake.org has expired
  timeout_s: 60
  retries: 4

tiempos:
  bloque_s: 30
  margen_s: 30
  atraso_fdsn_s: 4200    # 70 minutes to compensate for the FDSN archive latency
  poll_confirm_s: 60

deteccion:
  tol_onset_s: 5.0      # Arrival time tolerance for the multi-station veto
  pad_solape_s: 2.0     # Time overlap margin between traces
```

The configuration keys are in Spanish in the code (`tiempos` = timing, `deteccion` = detection, `bloque_s` = block length, `margen_s` = margin, `atraso_fdsn_s` = FDSN delay, `pad_solape_s` = overlap padding, `umbrales` = thresholds, `banda` = band, `orden_hp`/`orden_bp` = filter orders). They must be kept as they are.

### Connectivity check

Before starting the service, check that the computer can reach the SeedLink port of the station and the Internet for FDSN queries:

```bash
bash scripts/diagnostico_red.sh <SHAKE_LAN_IP>
```

Expected result:

- External port 18000 to the Internet: closed or filtered by the institutional firewall (normal).
- Port 443 to the FDSN servers: connection succeeds.
- Local port 18000 to the Raspberry Shake: connection open and working.

## 4. Run modes

All subcommands are run through `./run.sh`, which sets up the runtime environment and `PYTHONPATH` automatically.

### Set the station IP

Writes the station IP into `config/config.yaml`:

```bash
./run.sh setup --host <SHAKE_LAN_IP>
```

### Dependency check (preflight)

Checks that the libraries, configuration and paths are ready:

```bash
./run.sh preflight
```

Additional options:

- `./run.sh preflight --online`: also checks live connectivity to SeedLink and FDSN.
- `./run.sh preflight --phase`: tests loading the PhaseNet model with the M4.5 test fixture (requires fixtures in `tests/fixtures/`).
- `./run.sh preflight --replay`: runs the offline `hour1` detection/veto benchmark (requires `tests/fixtures/hour1_*.mseed`, not included in this repository).
- `./run.sh preflight --full`: runs `--replay`, `--phase`, and `--online` together (requires the offline fixtures in `tests/fixtures/`).

### Local SeedLink link diagnostics

Captures packets for 10 seconds to check that the 4 channels are received:

```bash
./run.sh lan-check
# Optional: set the duration in seconds
./run.sh lan-check --seconds 15
```

### FDSN query diagnostics

Downloads archived traces with the configured delay window (70 minutes by default):

```bash
./run.sh fdsn-check
# Optional: set the delay in seconds
./run.sh fdsn-check --atraso 4200
```

### Continuous 24/7 monitoring (hybrid production mode)

Starts the continuous LAN acquisition loop with deferred multi-station confirmation through FDSN:

```bash
./run.sh live
```

Optional flags of `./run.sh live`:

- `--duration-min <MIN>`: stops after the given number of minutes (useful for controlled tests).
- `--max-bloques <N>`: processes at most N blocks of 30 seconds and exits.
- `--no-phasenet`: disables PhaseNet CPU inference.
- `--fresh`: clears the generated CSV files and traces before starting.

### Status and health

Shows the event count (confirmed, vetoed, pending), health metrics and the latest recorded events:

```bash
./run.sh status
# Optional: set how many events to show
./run.sh status --last 15
```

> **Note on the `replay` subcommand (offline test):** `./run.sh replay` is programmed to replay the offline `hour1` benchmark (60 triggers / 25 confirmed without network). However, it requires the historical traces `tests/fixtures/hour1_*.mseed`, which are not included in this repository. To validate the installation in this environment, use `./run.sh preflight`.

## 5. Local web viewer

Starts the local web server with cache control:

```bash
./run.sh viewer
# Optional: change port or network interface
./run.sh viewer --port 8080 --host 127.0.0.1
```

Open in a web browser:
`http://127.0.0.1:8080/`

The interface includes:

- Real-time signal display with Canvas.
- Chronological table of triggers (provisional, confirmed and vetoed).
- Detailed waveform inspection per event.

## 6. Continuous service with systemd

To make sure the pipeline and local web viewer start automatically after the operating system reboots and keep running unattended, use the provided installer script `software/install-systemd.sh` (requires `sudo` and a working `.venv/bin/python` created in Section 2).

The templates in `software/systemd/` are:

- `vivo-v5.service.in`: runs `/bin/bash @DIR@/run.sh live` (continuous acquisition and deferred veto).
- `vivo-viewer.service.in`: runs `/bin/bash @DIR@/run.sh viewer --host 127.0.0.1 --port 8080` (local web interface).

Running `./install-systemd.sh` creates the required runtime directories (`viewer/data/trazas`, `viewer/data/trazas_raw`, `logs`), replaces the `@DIR@` and `@USER@` placeholders in both `.in` templates, copies the resulting unit files to `/etc/systemd/system/`, reloads systemd, and enables and starts both services:

```bash
cd software
./install-systemd.sh
```

To check service status and follow the logs:

```bash
sudo systemctl status vivo-v5.service vivo-viewer.service
journalctl -u vivo-v5 -f
journalctl -u vivo-viewer -f
```

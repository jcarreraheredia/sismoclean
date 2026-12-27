# sismoclean — Causal Seismic Filtering & Multi-Station Veto Pipeline

**English Summary:** `sismoclean` is an open-source seismic monitoring pipeline for a noisy urban Raspberry Shake 4D (`AM.RE626`, USFQ Cumbaya, Ecuador, 100 Hz). It ingests continuous MiniSEED data over LAN via SeedLink, applies a causal IIR filter chain (`HP 0.7 Hz + Notch 18.07 Hz + BP 2–20 Hz`, `sosfilt`), triggers candidate onsets with STA/LTA, and performs a 70-minute delayed multi-station FDSN veto against nearby reference stations (`AM.R2A1F` ~1.0 km, `AM.R53D1` ~6.3 km) before running PhaseNet P/S picking on a separate zero-phase `1–45 Hz` path.

**Key Audited Numbers:**
- **Causal filter delay (`fs = 100 Hz`):** `0.00` pre-arrival ringing; measured group delay **`34.3–42.7 ms`** across `8–15 Hz` (median `38.7 ms` in `3–15 Hz`, `64.8 ms` at `5 Hz`, `394.7 ms` at `2.0 Hz`). PhaseNet picks separately on zero-phase `1–45 Hz`.
- **Live audit (`2026-10-20`, `3 h 19 min 26 s`):** `184` triggers -> `89 VETO`, `22 KEPT`, `73 PENDING` (**`89/111 = 80.2%`** algorithmic veto rate, 95% Wilson CI `71.8%–86.5%`; multi-station rejection does **not** prove non-seismic origin without catalog labels).
- **Catalog check (same `3 h 19 min` window):** `1` IG-EPN cataloged earthquake (`MLv 3.3`, `21:33:56 UTC`, Sucua, ~276 km SSE); **missed (`1/1`)** due to low urban SNR and a `58.5 s` SeedLink gap overlapping the expected P-wave arrival. Offline benchmark (`2026-09-10` M5.3, `2026-09-15` M4.5): **`2/2` retained** with `73%–75%` noise-trigger rejection.
- **Tested continuous runtime:** **`3 h 19 min 26 s`** without crash (`352/399` 30 s blocks = `88.2%` coverage, max gap `897.7 s` / `15.0 min`). Multi-day (24–72 h+) soak testing is pending.

![Before and after causal filtering on RE626](media/01_antes_y_despues_filtrado.png)
*RE626 (`EHZ`, 100 Hz) before and after the causal detection chain (`HP 0.7 Hz + Notch 18.07 Hz + BP 2–20 Hz`), showing waveform cleanup and PSD attenuation of the `18.07 Hz` structural resonance and out-of-band noise.*

---

Entregable WP2 FabLabs – EL-BONGO Physics

## Información del Proyecto y Autor

- **Autor:** José Fernando Carrera Heredia
- **Programa:** Pregrado en Física
- **Institución:** Universidad San Francisco de Quito (USFQ)
- **Repositorio oficial:** https://github.com/jcarreraheredia/sismoclean

---

## 1. Propósito y Descripción General

El objetivo de este proyecto es operar una estación sísmica de instrumentación abierta en un entorno urbano y de laboratorio con alto nivel de ruido antropogénico (pisadas, tráfico vehicular y maquinaria), donde una estación aislada produce decenas de disparos por hora.

El sistema combina:
- Una estación **Raspberry Shake 4D** (`AM.RE626.00`) ubicada en Cumbayá (USFQ).
- Un canal de velocidad vertical (`EHZ`, geófono 4.5 Hz, 24 bits) y tres canales de aceleración ortogonal (`ENZ`, `ENN`, `ENE`, MEMS ±2g, 19 bits) a `100 Hz`.
- Una cadena de **filtrado digital causal** (`scipy.signal.sosfilt`) para detección sin precursores acausales antes del arribo (con retardo de grupo medido y documentado en la sección 2).
- Detección automática **STA/LTA** (Short-Term Average / Long-Term Average).
- Un mecanismo de **veto multi-estación diferido** que consulta estaciones de referencia cercanas vía FDSN (`R2A1F` ~1.0 km y `R53D1` ~6.3 km) para distinguir disparos coincidentes de perturbaciones exclusivas de `RE626`.
- Picking de fases P y S con **PhaseNet** sobre una rama independiente de fase cero (`1–45 Hz`).
- Un visor web local ligero en HTML5 y Canvas.

---

## 2. Cómo Funciona el Sistema y Respuesta Medida de los Filtros

El procesamiento sigue un ciclo continuo en seis etapas:

1. **Adquisición local por SeedLink (puerto 18000 en LAN):**
   La estación `RE626` transmite paquetes MiniSEED a `100 Hz` dentro de la red local, sin abrir puertos externos en el cortafuegos institucional.

2. **Acondicionamiento y filtrado causal (`Filters.detection`, `sosfilt` a `fs = 100 Hz`):**
   Cada bloque de 30 s (con 30 s de margen previo) pasa por:
   - **Paso-Alto:** `0.7 Hz`, Butterworth orden 2 (suprime deriva DC y bajas frecuencias).
   - **Notch IIR (`deteccion.notch: [18.07]`, `Q = 30`):** suprime la resonancia mecánica estructural principal dentro de la banda de paso sísmica. Las líneas de alta frecuencia `29.79 Hz` y `42.24 Hz` detectadas en el estudio inicial de ruido de banda ancha **se eliminaron de la configuración activa** porque el paso-banda Butterworth orden 4 (`2–20 Hz`) ya las atenúa en **`-24.0 dB`** y **`-62.5 dB`**, respectivamente (solo se recomienda reactivarlas si `banda[1]` supera `25 Hz`).
   - **Paso-Banda:** `2.0–20.0 Hz`, Butterworth orden 4 (concentra energía de sismos locales y regionales).

   **Retardo de fase y de grupo medido (filtros causales):**
   Un filtro IIR causal **sí introduce retardo de fase/grupo**, por lo que no debe afirmarse que carece de distorsión temporal. Sus características medidas en `fs = 100 Hz` son:
   - **Sin pre-ringing acausal:** sobre una sinusoide amortiguada causal de `5 Hz` iniciada en `t_0`, la energía antes de `t_0` es exactamente `0.00` (frente al `20.1%` del pico con `sosfiltfilt`, que desplaza el umbral del 10% a `-110 ms` respecto a `t_0`; el filtro causal lo desplaza a `+30 ms`, contra `+10 ms` en la señal original).
   - **Retardo de grupo medido (`scipy.signal.group_delay`, cadena `HP 0.7 + Notch 18.07 + BP 2–20 Hz`):**

| Frecuencia (Hz) | Atenuación `HP+BP` (dB) | Atenuación `+Notch 18.07` (dB) | Retardo de grupo causal (ms) |
| :---: | :---: | :---: | :---: |
| 2.00 | -3.07 | -3.07 | 394.7 |
| 3.00 | -0.07 | -0.07 | 166.4 |
| 4.00 | -0.01 | -0.01 | 92.5 |
| 5.00 | -0.00 | -0.00 | 64.8 |
| 8.00 | -0.00 | -0.00 | 38.9 |
| 10.00 | -0.00 | -0.00 | 34.7 |
| 12.00 | -0.00 | -0.01 | 34.7 |
| 15.00 | -0.11 | -0.15 | 42.7 |
| 18.07 | -1.07 | -281.39 | (muesca notch) |
| 20.00 | -3.01 | -3.12 | 59.3 |
| 29.79 | **-24.01** | -24.01 | (fuera de banda, notch retirado) |
| 42.24 | **-62.49** | -62.49 | (fuera de banda, notch retirado) |

   En la banda `3–15 Hz`, el retardo de grupo medido varía entre `34.3 ms` y `166.4 ms` (mediana **`38.7 ms`**), y se mantiene entre **`34.3 ms` y `42.7 ms`** en `8–15 Hz`.

   - **Impacto operativo:** este retardo es pequeño frente a la ventana de coincidencia multi-estación (`tol_onset_s = 5.0 s`). Además, **PhaseNet no usa esta cadena causal**: `Filters.phasenet` aplica un paso-banda independiente `1–45 Hz` de fase cero (`sosfilt` adelante y atrás, replicando ObsPy) para estimar los arribos P y S.

3. **Detección STA/LTA (canal `EHZ`):**
   Se calcula la razón entre ventana corta (`STA = 1.0 s`) y larga (`LTA = 20.0 s`). Al superar el umbral `on = 3.2` (`off = 1.4`), se registra un disparo provisional con marca UTC.

4. **Confirmación y veto diferido (70 minutos):**
   Debido a la latencia de consolidación del archivo FDSN de Raspberry Shake (~60 min), cada disparo provisional se evalúa 70 min después contra las estaciones vecinas configuradas (`R2A1F` y `R53D1`):
   - **KEPT:** al menos una estación de referencia presenta un disparo STA/LTA coincidente dentro de `tol_onset_s = ±5.0 s` o solape con `pad_solape_s = 2.0 s`.
   - **VETO:** ninguna estación de referencia coincide en esa ventana (tasa de rechazo algorítmico auditada: `80.2%` en `111` disparos resueltos; ver alcances y comparación de catálogo en la sección 6).

5. **Picking de fases con PhaseNet:**
   Sobre los eventos `KEPT`, PhaseNet evalúa las componentes triaxiales (`ENZ/ENN/ENE`) y `EHZ` triplicado en `R53D1` (umbral de probabilidad `0.15`) para emitir alertas con picks P/S.

6. **Persistencia y visor web:**
   Los resultados se escriben en archivos CSV rotados y se sirven localmente en una interfaz HTML5/Canvas (`http://127.0.0.1:8080/`).

---

## 3. Estructura del Repositorio

```text
sismoclean/
├── LICENSE                 # Licencia MIT
├── README.md               # Presentación, métricas verificadas y guía rápida
├── .gitignore              # Reglas de exclusión git
├── data/                   # Muestras de datos experimentales
│   ├── processed/          # CSV de auditoría (bloques, canales, live, eventos_auditoria y trazas)
│   ├── raw/                # Trazas crudas en formato MiniSEED (.mseed)
│   └── README.md
├── docs/                   # Documentación técnica y operativa
│   ├── ARQUITECTURA_PIPELINE.md
│   ├── INSTALACION.md      # Instalación manual y aclaración completa sobre install.sh
│   └── MANUAL_OPERATIVO.md
├── firmware/               # Documentación del sistema embebido
│   └── README.md
├── hardware/               # Especificaciones mecánicas, sensores y montaje
│   ├── cad_3d/
│   └── README.md
├── media/                  # Figuras comparativas
│   ├── 01_antes_y_despues_filtrado.png
│   ├── 02_deteccion_evento_sismico.png
│   ├── 03_discriminacion_ruido_vs_sismo.png
│   └── README.md
├── results/                # Figuras de validación y métricas
│   ├── fig_confirmation.png
│   ├── fig_kept_waveform.png
│   ├── fig_status.png
│   ├── fig_timeline.png
│   ├── fig_veto_waveforms.png
│   └── README.md
└── software/               # Código fuente del pipeline y scripts
    ├── config/             # config.yaml y config.example.yaml
    ├── logs/               # Directorio de logs (ignorado en git)
    ├── scripts/            # Diagnóstico de red, medición de retardo y helper FDSN
    ├── src/vivo/           # Módulos Python (adquisición, filtros, motor, PhaseNet)
    ├── systemd/            # Plantillas de servicio Linux
    ├── viewer/             # Visor web local (HTML5, JS y CSS)
    ├── install-systemd.sh
    ├── install.sh
    ├── requirements.txt
    └── run.sh
```

---

## 4. Guía Rápida de Instalación y Puesta en Marcha

Requisitos: Linux (Ubuntu 20.04/22.04/24.04 recomendado) o Python 3.10+, en la misma LAN que la Raspberry Shake.

```bash
git clone https://github.com/jcarreraheredia/sismoclean.git
cd sismoclean/software

python3 -m venv .venv
source .venv/bin/activate
pip install torch==2.2.2 --index-url https://download.pytorch.org/whl/cpu
pip install -r requirements.txt

./run.sh setup --host 192.168.1.50
./run.sh preflight
./run.sh lan-check
./run.sh fdsn-check
./run.sh live        # Bucle de adquisición LAN + veto diferido FDSN
./run.sh viewer      # Visor web en http://127.0.0.1:8080/
./run.sh status      # Resumen de eventos y salud
```

Para la explicación detallada sobre `install.sh` (por qué se recomienda `venv` + `pip` desde Git, dependencia de `--index-url` para `torch==2.2.2+cpu`, uso de `--no-preflight` y ausencia de fixtures `hour1_*.mseed` en `main`), consulte [`docs/INSTALACION.md`](docs/INSTALACION.md) y [`docs/MANUAL_OPERATIVO.md`](docs/MANUAL_OPERATIVO.md).

---

## 5. Cómo Cambiar las Estaciones de Referencia para el Veto Sísmico

Todos los parámetros del clúster se configuran en **`software/config/config.yaml`**:

1. Ubique estaciones cercanas en https://stationview.raspberryshake.org/ (en este despliegue: `R2A1F` a ~1.0 km y `R53D1` a ~6.3 km).
2. Edite las secciones `cluster:`, `deteccion.umbrales:`, `deteccion.tol_onset_s` / `pad_solape_s` y `phasenet.compare_stations:`:

```yaml
cluster:
  - {network: "AM", station: "R2A1F", location: "00"}
  - {network: "AM", station: "R53D1", location: "00"}

deteccion:
  umbrales:
    RE626: {on: 3.2, off: 1.4}
    R2A1F: {on: 2.8, off: 1.2}
    R53D1: {on: 3.5, off: 1.5}
  tol_onset_s: 5.0
  pad_solape_s: 2.0

phasenet:
  compare_stations: ["R53D1"]
```

Si añade estaciones a mayor distancia (>30 km), aumente `tol_onset_s` (por ejemplo, `10.0–15.0 s`) para cubrir el tiempo de propagación.

---

## 6. Validación, Comparación con Catálogo y Tiempo Probado

### 6.1 Auditoría en vivo (`2026-10-20`, `data/processed/bloques.csv` y `eventos_auditoria.csv`)

- **Periodo auditado:** `2026-10-20, 19:18:58.973 – 22:38:24.970 UTC` (**3 h 19 min 26 s**, `14:18–17:38` hora local ECT).
- **Disparos en `RE626`:** **`184`** en total:
  - **`89 VETO`** (`48.4%` del total).
  - **`22 KEPT`** (`12.0%`: `15` solo por `R53D1`, `7` solo por `R2A1F`, `0` por ambas simultáneamente).
  - **`73 PENDING`** (`39.7%`: `69` posteriores al corte FDSN de 70 min en `21:28:24 UTC` y `4` con trazas incompletas en `20:53–20:54 UTC`).
- **Tasa algorítmica de veto sobre resueltos:** **`89 / 111 = 80.2%`** (IC 95% de Wilson: `71.8% – 86.5%`).
- **Limitación explícita:** descartar un disparo por falta de coincidencia en `R2A1F`/`R53D1` **no demuestra por sí solo que fuera una falsa alarma**; únicamente indica que no superó el umbral STA/LTA en las vecinas. Asimismo, `KEPT` sin filtro PhaseNet puede incluir ruido coincidente: en esta sesión solo `3 / 22` eventos `KEPT` alcanzaron probabilidad PhaseNet `>= 0.15` (incluyendo un par duplicado en `21:25:45` y `21:25:51 UTC` con repetibilidad de pick `Δpick_P = 0.13 s` y `Δpick_S = 0.02 s`).

### 6.2 Comparación con el catálogo del IG-EPN (Instituto Geofísico)

- **En la misma ventana auditada (`2026-10-20, 19:18–22:38 UTC`):** el IG-EPN registró **1 sismo** en Ecuador: **`MLv 3.3`**, profundidad `30.0 km`, origen `21:33:56 UTC` (`16:33:56` local), cerca de Sucúa, Morona Santiago (`2.595° S, 77.784° W`, ~`276 km` al SSE de `RE626`).
- **Sismos catalogados perdidos en esa ventana:** **`1 / 1`**. Esto es consistente con la baja relación señal/ruido esperada para un `MLv 3.3` a ~`276 km` en horario urbano vespertino y con un **hueco de SeedLink de `58.5 s` (`21:34:11.610 – 21:35:10.139 UTC`)** superpuesto al arribo esperado de la onda P (~`21:34:42 UTC`).
- **Benchmark offline con sismos catalogados (septiembre 2026):** en las pruebas controladas del estudio (`M 4.5` a ~`70 km` el `2026-09-15` y `M 5.3` a ~`400 km` el `2026-09-10`), el veto multi-estación retuvo **`2 / 2` sismos** (`kept`) mientras rechazó `8 / 11` (`73%`) y `3 / 4` (`75%`) disparos locales en esas ventanas. Una auditoría continua de varias semanas frente al catálogo completo del IG-EPN permanece como trabajo pendiente.

### 6.3 Tiempo continuo probado sin fallos

- **Duración continua auditada sin caída del proceso:** **`3 h 19 min 26 s`** (`352` de `399` bloques esperados de `30 s` = **`88.2%`** de cobertura; `47` bloques faltantes por cortes de red LAN/SeedLink; brecha máxima sin muestras **`897.7 s`** / `15.0 min` entre `19:21:58` y `19:36:56 UTC`; `0` reinicios del proceso).
- **Retención acotada:** el espacio en disco se mantiene acotado mediante rotación automática de CSV/trazas (`trace_days: 30`, `raw_trace_days: 7`, `viewer_events: 1000`) y reinicio mediante `systemd`. Sin embargo, **no se afirma operación indefinida**: aún está pendiente una prueba de resistencia continua de `24–72 h` o superior.

---

## 7. Licencia y Créditos

Distribuido bajo la Licencia MIT ([LICENSE](LICENSE)).

Desarrollo realizado en el Departamento de Física de la Universidad San Francisco de Quito (USFQ). Para detalles técnicos adicionales, consulte la carpeta [`docs/`](docs/).

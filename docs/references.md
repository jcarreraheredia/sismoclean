# References

## Method

- W. Zhu and G. C. Beroza (2019). *PhaseNet: a deep-neural-network-based seismic arrival-time picking method*. Geophysical Journal International, 216(1), 261-273. [doi:10.1093/gji/ggy423](https://doi.org/10.1093/gji/ggy423). Cited in the source as "Zhu & Beroza, 2019"; the full citation was added here.

## Software used by the pipeline

Versions as pinned in [`../software/requirements.txt`](../software/requirements.txt).

- ObsPy 1.4.1 (MiniSEED reading, SeedLink and FDSN clients): https://www.obspy.org
- SeisBench 0.12.6 (PhaseNet model loading): https://github.com/seisbench/seisbench
- PyTorch 2.2.2, CPU build: https://pytorch.org
- NumPy, SciPy (`scipy.signal.iirnotch`, `tf2sos`), pandas, PyYAML, h5py

## Data services and stations

- Raspberry Shake FDSN web services, used for the deferred veto: https://data.raspberryshake.org/fdsnws
- Raspberry Shake station map, used to choose the reference stations: https://stationview.raspberryshake.org/
- Stations (network `AM`): RE626 (local station, Cumbayá), R2A1F (about 1.0 km away), R53D1 (about 6.3 km away).

## Project documents

- [Pipeline architecture](pipeline-architecture.md)
- [Operations manual](operations-manual.md)
- Scientific poster (Spanish, A0): [`original-es/poster_cientifico_sismografo.pdf`](original-es/poster_cientifico_sismografo.pdf), image version [`original-es/poster_v7_1.png`](original-es/poster_v7_1.png)

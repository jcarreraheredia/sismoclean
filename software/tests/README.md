# Offline test fixtures

These MiniSEED fixtures allow validating the detection, multi-station veto, and PhaseNet stages from a fresh clone without network access or a connected Raspberry Shake (total size: ~9.0 MB).

| Fixture | Purpose |
| --- | --- |
| `hour1_RE626.mseed` | 1-hour reference trace for local station `RE626`. |
| `hour1_R2A1F.mseed`, `hour1_R2A1F_3C.mseed` | Reference station `R2A1F` (`EHZ` and 3C channels). |
| `hour1_R53D1.mseed`, `hour1_R53D1_3C.mseed` | Reference station `R53D1` (`EHZ` and 3C channels). |
| `ev_local_close_M45_20260915_*.mseed` | Local M4.5 event (2026-09-15) for PhaseNet 3C vs triplicated `EHZ` validation. |

Expected benchmark results:

```text
hour1: 60 triggers -> 35 VETO_CONFIRMADO + 25 KEPT
PhaseNet on R53D1: ~4 alerts
M4.5: real 3C ~0; triplicated EHZ R53D1 P=0.740, R2A1F P=0.574
```

Example commands (from `software/`):

```bash
./run.sh preflight --replay
./run.sh --data-dir tests/p1 replay --no-phasenet --fresh
./run.sh --data-dir tests/p2 replay --fresh
./run.sh phase-test
```

# Resultados Experimentales y Métricas de Rendimiento

Este directorio reúne las figuras científicas, estadísticas operativas y resultados del proceso de validación del sistema sismológico de la estación RE626.

## 1. Figuras Principales

### fig_kept_waveform.png
Muestra la forma de onda de un sismo regional confirmado (evento clasificado como KEPT).
- El arribo de la onda P y las fases posteriores se identifican con claridad tanto en la estación RE626 como en las estaciones de referencia R2A1F (a 1.0 km) y R53D1 (a 6.3 km).
- La correlación temporal entre las tres estaciones confirma el origen tectónico del evento.

### fig_veto_waveforms.png
Muestra un ejemplo representativo de falso disparo generado por ruido antropogénico local (evento clasificado como VETO).
- Se observa un transitorio de alta energía en la estación RE626 (origen mecánico o vibración en el edificio).
- Las estaciones de referencia R2A1F y R53D1 permanecen en niveles basales de ruido, demostrando que la perturbación fue puramente local y justificando su descarte automático.

### fig_confirmation.png
Esquema de decisión y flujo estadístico del sistema de confirmación y veto diferido (70 minutos).

### fig_timeline.png
Diagrama de cobertura temporal que ilustra la continuidad de la adquisición en bloques de 30 segundos, el seguimiento de la latencia de llegada de paquetes y la resolución de brechas temporales.

### fig_status.png
Distribución de estados del conjunto de alertas auditadas:
- Disparos provisionales totales.
- Proporción de eventos vetados por monostación (ruido local).
- Proporción de eventos confirmados por coincidencia multi-estación.

## 2. Métricas Auditadas de Desempeño

### Sesión en vivo auditada (`2026-10-20, 19:18:58 – 22:38:24 UTC`, `3 h 19 min 26 s`)
- **Tasa algorítmica de veto:** `89 VETO / 111 resueltos = 80.2 %` (IC 95 % Wilson: `71.8 % – 86.5 %`). Desglose completo de `184` disparos provisionales en `../data/processed/eventos_auditoria.csv`: `89 VETO` (`48.4 %`), `22 KEPT` (`12.0 %`: `15` solo `R53D1`, `7` solo `R2A1F`, `0` ambas), `73 PENDING` (`39.7 %`).
- **Alcance del veto:** el descarte indica ausencia de disparo STA/LTA simultáneo en `R2A1F`/`R53D1`, no prueba por sí solo que el disparo careciera de origen sísmico. Solo `3 / 22` eventos `KEPT` alcanzaron probabilidad PhaseNet `>= 0.15` (par duplicado `21:25:45 / 21:25:51 UTC` con `Δpick_P = 0.13 s`).
- **Comparación con catálogo IG-EPN (misma ventana):** `1` sismo catalogado (`MLv 3.3`, `21:33:56 UTC`, Sucúa, ~`276 km` SSE) no fue detectado (`1 / 1` perdido) por baja SNR urbana esperada y un corte SeedLink de `58.5 s` (`21:34:11 – 21:35:10 UTC`) sobre el arribo P esperado.
- **Cobertura y estabilidad probada:** `352 / 399` bloques de `30 s` procesados (**`88.2 %`**), brecha máxima sin muestras **`897.7 s`** (`15.0 min`), `0` caídas del proceso durante las `3 h 19 min 26 s` auditadas. (Las pruebas de larga duración `24–72 h+` siguen pendientes; se retiraron afirmaciones no respaldadas de `99.5 %` de cobertura y de cero falsos positivos nocturnos).

### Benchmark offline con sismos catalogados (septiembre 2026)
- En las ventanas de `M 4.5` (`2026-09-15`, ~`70 km`) y `M 5.3` (`2026-09-10`, ~`400 km`), el esquema de veto retuvo `2 / 2` sismos y rechazó `73 %` (`8/11`) y `75 %` (`3/4`) de los disparos locales.

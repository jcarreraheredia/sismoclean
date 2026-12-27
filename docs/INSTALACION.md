# Guia de Instalacion y Uso de `install.sh`

Este documento concentra los detalles de instalacion manual desde Git y la aclaracion tecnica sobre el script `software/install.sh`.

## 1. Requisitos del Sistema

- Sistema operativo: Linux (Ubuntu 20.04, 22.04 o 24.04 LTS recomendado) o cualquier sistema con Python 3.10 o superior.
- Espacio en disco: minimo 2 GB libres para dependencias y trazas recientes.
- Memoria RAM: minimo 2 GB (recomendado 4 GB para inferencia de PhaseNet en CPU).
- Red: el equipo host debe estar en la misma red local (LAN) que la Raspberry Shake 4D y contar con salida HTTPS (puerto 443) hacia `data.raspberryshake.org` para el veto diferido FDSN.

En Ubuntu/Debian, instalar primero los paquetes base:

```bash
sudo apt update
sudo apt install -y python3 python3-pip python3-venv chrony netcat-openbsd curl
```

## 2. Instalacion Manual Recomendada (desde Git)

1. Clonar el repositorio e ingresar a `software/`:

```bash
git clone https://github.com/jcarreraheredia/sismoclean.git
cd sismoclean/software
```

2. Crear y activar el entorno virtual:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

3. Instalar PyTorch CPU y el resto de dependencias:

La rueda `torch==2.2.2+cpu` no se resuelve desde el indice estandar de PyPI sin especificar el repositorio oficial de PyTorch. Instálela antes de `requirements.txt`:

```bash
pip install torch==2.2.2 --index-url https://download.pytorch.org/whl/cpu
pip install -r requirements.txt
```

4. Configurar la direccion IP local de la estacion:

```bash
./run.sh setup --host 192.168.1.50
```

## 3. Aclaracion sobre `software/install.sh`

El script `./install.sh` esta pensado para paquetes autocontenidos offline que incluyen carpetas locales pesadas (`.python/` y `vendor/wheels/`). Esos binarios no se versionan en este repositorio Git.

Si ejecuta `./install.sh` directamente sobre un clon limpio de Git:

1. El script detecta la ausencia de `vendor/wheels/` e intenta instalar las dependencias desde Internet.
2. Sin preinstalar `torch==2.2.2` desde `https://download.pytorch.org/whl/cpu`, `pip` falla al intentar resolver `torch==2.2.2+cpu` en PyPI estandar.
3. Al final de la instalacion, el paso de replay offline busca `tests/fixtures/hour1_*.mseed` (no incluidos en la rama `main`). Si faltan, `install.sh` imprime un `AVISO` y continua sin abortar. Puede omitirse esta comprobacion con `./install.sh --no-preflight`.

Por estas razones, al instalar desde Git se recomienda el flujo manual con `venv` + `pip` descrito en la seccion anterior.

## 4. Verificacion con `preflight` y `replay`

El subcomando `./run.sh preflight` admite las siguientes banderas:

- `./run.sh preflight`: comprueba version de Python, dependencias, permisos de escritura y archivos del visor web.
- `./run.sh preflight --online`: verifica adicionalmente conectividad activa hacia SeedLink (LAN) y FDSN (`data.raspberryshake.org`).
- `./run.sh preflight --phase`: evalua la carga e inferencia de PhaseNet sobre el fixture `ev_local_close_M45_20260915_*.mseed`.
- `./run.sh preflight --replay`: ejecuta el replay offline del benchmark `hour1` (requiere `tests/fixtures/hour1_*.mseed`).
- `./run.sh preflight --full`: combina `--replay`, `--phase` y `--online`.

> **Nota sobre `replay`:** El comando `./run.sh replay` reproduce el benchmark offline de 1 hora (`60` disparos en `RE626`, `25` confirmados y `35` vetados). Las trazas MiniSEED `tests/fixtures/hour1_*.mseed` no estan incluidas en la rama `main`; para validar una instalacion limpia sin esos fixtures use `./run.sh preflight` o `./run.sh preflight --online`.

Para configuracion operativa, visor web y servicios `systemd`, consulte [`MANUAL_OPERATIVO.md`](MANUAL_OPERATIVO.md).

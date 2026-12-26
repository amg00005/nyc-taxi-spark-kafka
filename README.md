[English](README.en.md) · **Español**

<p align="center"><img src="assets/cabecera.svg" alt="Viajes de taxi por hora dibujados como edificios" width="100%"></p>

# NYC Taxi: batch y streaming con Spark y Kafka

Trabajo final de Arquitectura de Datos (UAX). Procesa los viajes de Yellow Taxi de Nueva York de enero de 2025 con una arquitectura lakehouse y simula viajes en tiempo real con Kafka.

**Autora:** Amaia Martín Grande

## Qué hace

**Batch (`notebooks/taxis.ipynb`)**
- Bronze: 3.475.226 viajes, tal como vienen en el origen.
- Silver: 3.254.338 viajes después de quitar nulos, duplicados e importes o distancias no válidos.
- Gold: viajes, distancia e importe por hora, zonas con más recogidas, propina por número de pasajeros y ticket medio por borough.
- Clasificador de propina alta (más del 20 % de la tarifa) con regresión logística en MLlib. AUC de 0,58: con solo distancia, tarifa y pasajeros predice poco más que el azar.

**Streaming (`notebooks/streaming_taxi.ipynb`)**
- `src/producer_taxi.py` envía viajes simulados al topic `taxi_trips`.
- Spark Structured Streaming los cruza con las zonas y calcula KPIs por borough en ventanas de 10 segundos.

La explicación completa está en [`docs/memoria.pdf`](docs/memoria.pdf).

## Cómo ejecutarlo

Necesitas Python 3.10 o superior, Docker y Java 17. Los notebooks buscan Java con `/usr/libexec/java_home`, que solo existe en macOS; en otro sistema, define `JAVA_HOME` a mano.

1. Instala las dependencias:
   ```bash
   python -m venv venv && source venv/bin/activate
   pip install -r requirements.txt
   ```
2. Descarga `yellow_tripdata_2025-01.parquet` de la [web de NYC TLC](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) y ponlo en `data/raw/`.
3. Ejecuta `notebooks/taxis.ipynb`.
4. Para el streaming, arranca Kafka y el productor, y ejecuta `notebooks/streaming_taxi.ipynb`:
   ```bash
   docker compose up -d
   python src/producer_taxi.py
   ```
5. Al terminar, para el productor con Ctrl+C y Kafka con `docker compose down`.

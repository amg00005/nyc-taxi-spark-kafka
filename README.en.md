**English** · [Español](README.md)

<p align="center"><img src="assets/header.svg" alt="Hourly taxi trips drawn as a skyline" width="100%"></p>

# NYC Taxi: batch and streaming with Spark and Kafka

Final project for Data Architecture (UAX). It processes New York Yellow Taxi trips from January 2025 with a lakehouse architecture and simulates live trips with Kafka.

**Author:** Amaia Martín Grande

## What it does

**Batch (`notebooks/taxis.ipynb`)**
- Bronze: 3,475,226 trips, exactly as published.
- Silver: 3,254,338 trips after removing nulls, duplicates and invalid fares or distances.
- Gold: trips, distance and fare by hour, busiest pickup zones, tips by passenger count and average ticket by borough.
- High-tip classifier (over 20% of the fare) with logistic regression in MLlib. AUC of 0.58: distance, fare and passenger count alone predict little better than chance.

**Streaming (`notebooks/streaming_taxi.ipynb`)**
- `src/producer_taxi.py` sends simulated trips to the `taxi_trips` topic.
- Spark Structured Streaming joins them with the zones and computes KPIs by borough in 10-second windows.

The full report is in [`docs/memoria.pdf`](docs/memoria.pdf) (in Spanish).

## How to run it

You need Python 3.10 or later, Docker and Java 17. The notebooks look for Java with `/usr/libexec/java_home`, which only exists on macOS. On other systems, set `JAVA_HOME` yourself.

1. Install the dependencies:
   ```bash
   python -m venv venv && source venv/bin/activate
   pip install -r requirements.txt
   ```
2. Download `yellow_tripdata_2025-01.parquet` from the [NYC TLC website](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) into `data/raw/`.
3. Run `notebooks/taxis.ipynb`.
4. For streaming, start Kafka and the producer, then run `notebooks/streaming_taxi.ipynb`:
   ```bash
   docker compose up -d
   python src/producer_taxi.py
   ```
5. When you finish, stop the producer with Ctrl+C and Kafka with `docker compose down`.

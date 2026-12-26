**English** · [Español (PDF)](memoria.pdf)

# Final report: batch and streaming with Spark and Kafka on NYC taxis

Amaia Martín Grande. English translation of the original report; see the PDF for the screenshots.

## Introduction

This project builds a complete system to ingest, process and analyse data with:

- Apache Spark (batch and streaming)
- Apache Kafka (streaming)
- A lakehouse (raw, bronze, silver, gold)
- MLlib
- Real-time charts

The goal is to process real New York taxi data, produce useful KPIs and build a streaming system that receives trips in real time.

## Datasets

- Yellow Taxi, January 2025 (3.4 million records).
- NYC Taxi Zone Lookup, used to turn zone codes into places.

Both go in `data/raw`.

## Batch processing

### Bronze layer

The original dataset is loaded with no cleaning or validation: 3,475,226 records. Spark detects the data types automatically thanks to the Parquet format.

### Silver layer

Cleaning, validation and optimisation:

- Remove null timestamps.
- Remove trips that end before they start.
- Keep only positive distances.
- Remove negative amounts.
- Set a missing `passenger_count` to 1.
- Remove exact duplicates.
- UDF that sorts trips by distance (short, medium, long).
- Repartition and cache to speed up queries.
- Join with `taxi_zone_lookup.csv` to add borough and zone.

A separate dataset is prepared for MLlib. The aim is a classifier that predicts whether a tip will be high, meaning over 20% of the fare.

### Gold layer

Aggregated data, KPIs and analytical views built from silver:

1. Trips by hour of the day, to find peak demand.
2. Average distance and cost by hour.
3. Zones with the most trips (top 10 pickups).
4. Average tip by number of passengers.
5. Trips by borough.
6. Average ticket by borough.

## Streaming with Kafka and Spark

Kafka is the event queue and Spark the engine. The goal is to simulate a constant flow of taxi trips and refresh the metrics every few seconds.

### Producer

It sends about 5 trips per second (300 per minute, the minimum required) to the `taxi_trips` topic. Each trip has:

- `pickup_datetime`: current time
- `passenger_count`: 1 to 4
- `trip_distance`: 0.3 to 12
- `fare_amount`: 4 to 55 USD
- `tip_amount`: 0 to 15 USD
- `PULocationID`: pickup zone, spread across several boroughs so the live charts are varied

### Running it

1. **Start Kafka** with Docker Desktop open: `docker compose up -d`. This starts Zookeeper and the Kafka broker on `localhost:9092`.
2. **Activate the virtual environment**: `source venv/bin/activate`.
3. **Run the producer**: `python src/producer_taxi.py`. Keep this terminal open.
4. **Run `streaming_taxi.ipynb`**. The notebook:
   - creates the Spark session with the Kafka connector,
   - reads the topic with `readStream`,
   - parses the JSON and turns the pickup time into a timestamp,
   - joins each trip with its borough and zone,
   - computes KPIs in 10-second windows: trips by borough, average distance, average fare and total tips,
   - draws a bar chart that refreshes every 5 seconds with `foreachBatch(plot_kpi)`.

To stop: run `query_now.stop()` in the notebook, press Ctrl+C in the producer's terminal, then `docker compose down`.

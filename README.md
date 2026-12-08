# Divvy Bike Data Analyzer

A C++ command-line program that reads Divvy station and trip files and lets the user explore the data.

The program loads station and trip records into dynamically allocated arrays. It can summarize the data, look up stations, group trips by duration, show starting-time counts, and find stations near a set of coordinates.

## Build

```bash
g++ -std=c++11 -Wall -Wextra -pedantic main.cpp -o divvy-bike
```

## Run

Start the program from the directory containing the sample data files:

```bash
./divvy-bike
```

When prompted, enter a station file such as `stations.txt`, followed by a trip file such as `trips.txt`.

## Commands

- `stats` — station count, trip count, and total capacity
- `durations` — trip counts grouped by duration
- `starting` — trip starts by hour
- `nearme latitude longitude miles` — stations within a distance
- `stations` — list stations
- `find name` — search for a station name
- `trips start-time end-time` — summarize trips in a time range
- `#` — stop the program
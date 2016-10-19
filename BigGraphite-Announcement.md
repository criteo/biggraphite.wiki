
# Graphite

# Distributed Time Series Databases

## Existing solutions, and why they didn't work for us

### InfluxDB

### OpenTSDB

### Cyanite

### KairosDB

# Gluing Graphite and Cassandra

## Graphite plugin API

* Carbon: `TimeSeriesDatabase` https://github.com/graphite-project/carbon/blob/master/lib/carbon/database.py#L21
* Graphite: `Finder` and `Reader` https://github.com/graphite-project/graphite-web/blob/master/docs/storage-backends.rst

## Time Series with Cassandra

### Naive approach
```sql
CREATE TABLE IF NOT EXISTS datapoints (
  metric text,           # Metric
  timestamp int,         # time_start_ms + offset * precision = timestamp
  value double,          # Value for the point.
  PRIMARY KEY (metric, timestamp)"
)  WITH CLUSTERING ORDER BY (timestamp DESC);
```

Issues:
* Aggregation
* Expiration
* Wide rows

### Final schema

```sql
CREATE TABLE IF NOT EXISTS datapoints_<stage.duration>_<stage.resolution>s (
  metric uuid,           # Metric UUID.
  time_start_ms bigint,  # Lower bound for this row.
  offset smallint,       # time_start_ms + offset * precision = timestamp
  value double,          # Value for the point.
  count int,             # If value is sum, divide by count to get the avg.
  PRIMARY KEY ((metric, time_start_ms), offset)"
)  WITH CLUSTERING ORDER BY (offset DESC)
   AND default_time_to_live = <stage.duration>
   AND memtable_flush_period_in_ms = 300000"
```

Related links:
* https://academy.datastax.com/resources/getting-started-time-series-data-modeling
* http://www.datastax.com/dev/blog/advanced-time-series-data-modelling
* https://github.com/criteo/biggraphite/blob/master/CASSANDRA_DESIGN.md

## Some numbers

* QPS
* Latency
* Bytes

# The future

* Native API, keeping it simple
* Compatibility: OpenTSDB, InfluxDB
* Drivers: RiakTS
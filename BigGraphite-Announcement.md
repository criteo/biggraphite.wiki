
# Graphite

People love or hate Graphite (https://graphiteapp.org/, https://github.com/graphite-project), and whatever might be you advice on it, it's huge part of the open source monitoring ecosystem. It comes with a Django-based real-time graphing system ([Graphite Web](https://github.com/graphite-project/graphite-web)), a metric relay and aggregator ([Carbon](https://github.com/graphite-project/carbon)) and two file based TSDB ([whisper](https://github.com/graphite-project/whisper) and [Ceres](https://github.com/graphite-project/graphite-web)).


Graphite works using the push model, where applications send points periodically to a metric receiver. It also has fixed period retention and doesn't allow (or work well with) dynamic resolutions. This means that applications usually send their metrics every minutes or so.

Graphs are then rendered using Graphite Web directly, or using a frontend such as [Grafana](http://grafana.org/).

# Distributed Time Series Databases

A [Time Series Database](https://en.wikipedia.org/wiki/Time_series_database) also known as TSDB is a database optimized to handle timeseries. TimeSeries can be seen as a sort of `Map<String, SortedMap<DateTime, Double>>`: in other words, a bi-dimensional map indexed by a string (the metric name) and a time and which value is a double. Each metric is basically associated with a series of points. This is pretty useful to represent the evolution of counters and gauges over time.

A distributed TSDB is useful when the load can't be handled by a single machine, or when one wants to improve availability in cause of machine outage. It's the same concept as a regular [distributed database](https://en.wikipedia.org/wiki/Distributed_database).

For us, the need was obvious: we use Graphite as our main monitoring system, and we don't want the loss of a single machine to affect anyone. We also want to be able to simply add new machines if we need to add more capacity, that with a minimal operational cost.

## Graphite clustering

The first limit you'll hit with Graphite is likely to be storage capacity. Today's machines have a few TiB of storage but that a limit that is easy to reach. Carbon comes with ways to shard metrics to multiple carbon-cache instances: it basically uses [consistent hashing](https://en.wikipedia.org/wiki/Consistent_hashing).

```
                                         +------------------+  +---+
                                         |                  |  |   |
                                +-------->  carbon-cache 0  |  |web<-----+
           +----------------+   |        |                  |  |   |     | +----------------+
           |                |   |        +------------------+  +---+     | |                |
points     |  carbon-relay  +---+                                        +-+  graphite-web  |
+---------->                |   |        +------------------+  +---+     | |                |
           +----------------+   |        |                  |  |   |     | +---------^------+
                                +-------->  carbon-cache 1  |  |web<-----+           |
                                         |                  |  |   |                 |
                                         +------------------+  +---+                 |
                                                                                     +

                                                                                  Graphs
```

Some links to know more:
* http://bitprophet.org/blog/2013/03/07/graphite/
* https://grey-boundary.io/the-architecture-of-clustering-graphite/


## Problems, and requirements

Issues:
* Fragility of the clustering code on Graphite Web
* Few tools for Carbon and complex configuration

Requirements:
* Perfect Graphite compatibility
* Smooth migration path
* Fully open-source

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

# Graphite

# Distributed Time Series Databases

## Existing solutions, and why they didn't work for us

### InfluxDB

### OpenTSDB

### Cyanite

### KairosDB

# Gluing Graphite and Cassandra

## Graphite plugin API

* 
## Time Series with Cassandra

```sql
CREATE TABLE IF NOT EXISTS datapoints_<stage.duration>_<stage.resolution>s (
  metric uuid,"           // Metric UUID.
  time_start_ms bigint,"  // Lower bound for this row.
  offset smallint,"       // time_start_ms + offset * precision = timestamp
  value double,"          // Value for the point.
  count int,"             // If value is sum, divide by count to get the avg.
  PRIMARY KEY ((metric, time_start_ms), offset)"
)  WITH CLUSTERING ORDER BY (offset DESC)"
   AND default_time_to_live = <stage.duration>
   AND memtable_flush_period_in_ms = 300000"
```

Related links:
* https://academy.datastax.com/resources/getting-started-time-series-data-modeling
* http://www.datastax.com/dev/blog/advanced-time-series-data-modelling
* https://github.com/criteo/biggraphite/blob/master/CASSANDRA_DESIGN.md

#
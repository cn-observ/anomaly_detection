# Anomaly Detection and Forecasting

## Goal

Detect injected anomalies and forecast resources, using only statistical methods in PromQL.

## Recording rules

```yaml
# Total requests per second of the loadsim server.
- record: namespace:loadsim_requests:rate5m
  expr: sum by (namespace) (rate(loadsim_requests_total[5m]))
# Memory in use per container in bytes.
- record: namespace_container:container_memory_working_set_bytes:max
  expr: max by (namespace, container) (container_memory_working_set_bytes{container!=""})
# Size of the loadsim data file in bytes.
- record: namespace:loadsim_data_bytes:max
  expr: max by (namespace) (loadsim_data_bytes)
```

## Anomalies

**Point anomaly**

If an individual data instance can be considered as anomalous with respect to the rest of data, then the instance is termed a point anomaly.

`z = ( current data value − mean of the data sample ) / standard deviation of the data sample`

```promql
(
  namespace:loadsim_requests:rate5m
  -
  predict_linear(namespace:loadsim_requests:rate5m[30m] offset 10m, 0)
)
/
stddev_over_time(
  (
    namespace:loadsim_requests:rate5m
    -
    predict_linear(namespace:loadsim_requests:rate5m[30m] offset 10m, 0)
  )[1d:1m] offset 10m
)
```

The current request rate is compared with a baseline instead of a fixed mean, because the rate follows a daily curve. The baseline is a straight line through the 30 minutes before the last 10 minutes, extended to now. The last 10 minutes are left out, so a spike does not pull the baseline up. The standard deviation of the gap comes from the last day.

**Contextual anomaly**

If a data instance is anomalous in a specific context, but not otherwise, then it is termed a contextual anomaly.

`z = ( current data value − mean of the data sample in the same context ) / standard deviation of the data sample in the same context`

```promql
(
  avg_over_time(namespace:loadsim_requests:rate5m[30m])
  /
  avg_over_time(namespace:loadsim_requests:rate5m[30m] offset 1d)
  - 1
)
/
stddev_over_time(
  (
    avg_over_time(namespace:loadsim_requests:rate5m[30m])
    /
    avg_over_time(namespace:loadsim_requests:rate5m[30m] offset 1d)
    - 1
  )[1d:5m] offset 1d
)
```

The context is the time of day. The average of the last 30 minutes is compared with the same 30 minutes yesterday. Both windows have the same length, so the ramps in the morning and evening do not cause a gap every day. The gap is relative, because the load differs strongly by time of day. The standard deviation of the gap comes from the day before, so a long anomaly does not hide itself.

**Collective anomaly (Trend)**

If a collection of related data instances is anomalous with respect to the entire data set, it is termed a collective anomaly.

`z = ( current slope − mean of the slopes ) / standard deviation of the slopes`

```promql
(
  deriv(namespace_container:container_memory_working_set_bytes:max{namespace="loadsim", container="server"}[1h])
  -
  avg_over_time(deriv(namespace_container:container_memory_working_set_bytes:max{namespace="loadsim", container="server"}[1h])[1d:5m] offset 1d)
)
/
stddev_over_time(deriv(namespace_container:container_memory_working_set_bytes:max{namespace="loadsim", container="server"}[1h])[1d:5m] offset 1d)
```

The collection is the memory of the last hour, summed up by its slope. A slow drift such as a memory leak gives a slope that is unusual compared with the slopes of the day before. The day before is used instead of the last day, so a long leak does not hide itself. A restart drops the memory, which lowers the sensitivity for one day, starting one day after the restart.

## Forecasts

**Fill level**

A linear trend can be modelled by simply using x_{1,t} = t as a predictor.

`forecast = intercept + slope × time`

```promql
predict_linear(namespace:loadsim_data_bytes:max[1d], 24 * 3600)
```

```promql
predict_linear(namespace:loadsim_data_bytes:max[3d], 7 * 24 * 3600)
```

A straight line through the fill level of the last day is extended 24 hours, and a line through the last three days is extended 7 days. Once a forecast reaches the capacity, the storage runs full within that time.

**Time until full**

The slope β1 represents the average predicted change in y resulting from a one unit increase in x.

`time until full = ( capacity − current fill level ) / slope`

```promql
(
  max by (namespace) (loadsim_data_capacity_bytes)
  -
  namespace:loadsim_data_bytes:max
)
/
deriv(namespace:loadsim_data_bytes:max[1d])
```

The free space is divided by the growth per second of the last day.

**Request rate forecast**

We set each forecast to be equal to the last observed value from the same season.

`forecast = last observed value from the same season`

```promql
quantile_over_time(0.5, namespace:loadsim_requests:rate5m[1h] offset 23h30m)
*
(
  avg_over_time(namespace:loadsim_requests:rate5m[6h] offset 1h)
  /
  avg_over_time(namespace:loadsim_requests:rate5m[6h] offset 25h)
)
```

The season is one day, so the forecast starts from the median of the hour around the same time yesterday. The median drops short spikes such as yesterday's point anomaly, so they do not come back as a forecast. It is scaled by how busy the last six hours were compared with the same six hours yesterday, so a generally higher or lower load carries over. The scaling only uses data up to one hour before, so the forecast could have been made one hour in advance.

## Injections

### Point Anomaly Injection

Increase replicas of loadgen `e` from 1 to 3 for 10 minutes.

Time start: 3.12. 04:01 PM argo sync
Time end: 3.12 4:11 PM argo sync

### Contextual Anomaly Injection

Increase replicas of loadgen `a` by 1 every 30 minutes, from 1 to 4.

Time start step 1 (a: 2): 3.12 17:02
Time start step 2 (a: 3): 3.12 17:52
Time start step 3 (a: 4): 3.12 18:29

### Memory

Set a memory leak of 128 bytes per request on the server through the admin endpoint.

Time start: 5.12 16:22
Time edit: 5.12 18:16 Reduced to 32 bytes per request


## References

- V. Chandola, A. Banerjee, V. Kumar. *Anomaly Detection: A Survey*. ACM Computing Surveys 41(3), Article 15, 2009. [doi:10.1145/1541880.1541882](https://doi.org/10.1145/1541880.1541882). Defines point, contextual and collective anomalies.
- Prometheus. *Query functions*. [prometheus.io/docs/prometheus/latest/querying/functions](https://prometheus.io/docs/prometheus/latest/querying/functions/). Documents `avg_over_time`, `stddev_over_time`, `deriv` and `predict_linear`.
- R. J. Hyndman, G. Athanasopoulos. *Forecasting: Principles and Practice*. 3rd edition, OTexts, 2021. [otexts.com/fpp3](https://otexts.com/fpp3/). Describes the seasonal naive method the request rate forecast builds on.

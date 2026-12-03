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

A single value, spike or drop, that deviates strongly from the recent baseline. The baseline is the linear trend over the last hour. The gap is relative, so it means the same at night and at peak load. The standard deviation comes from the six hours before the last ten minutes, so a sudden anomaly does not hide itself. It counts as an anomaly when the absolute Z-Score exceeds 3.

`Z-Score = ( current value / baseline - 1 ) / standard deviation`

```promql
(
  namespace:loadsim_requests:rate5m
  /
  predict_linear(namespace:loadsim_requests:rate5m[1h], 0)
  - 1
)
/
stddev_over_time(
  (
    namespace:loadsim_requests:rate5m
    /
    predict_linear(namespace:loadsim_requests:rate5m[1h], 0)
    - 1
  )[6h:1m] offset 10m
)
```

**Contextual anomaly**

A value that is normal in general but unusual for the time it occurs, such as peak traffic at night. The current value, averaged over 15 minutes, is compared with the hour around the same time yesterday. The gap is relative, and the standard deviation comes from the day before, so a long anomaly does not hide itself. It counts as an anomaly when the absolute Z-Score exceeds 3. It needs about three days of data.

`Z-Score = ( current value / value same time yesterday - 1 ) / standard deviation`

```promql
(
  avg_over_time(namespace:loadsim_requests:rate5m[15m])
  /
  avg_over_time(namespace:loadsim_requests:rate5m[1h] offset 23h30m)
  - 1
)
/
stddev_over_time(
  (
    avg_over_time(namespace:loadsim_requests:rate5m[15m])
    /
    avg_over_time(namespace:loadsim_requests:rate5m[1h] offset 23h30m)
    - 1
  )[1d:5m] offset 1d
)
```

**Collective anomaly (Trend)**

A sequence of values that is anomalous as a whole, although no single point stands out. Here detected as a slow drift, such as a memory leak, through its slope. It counts as an anomaly when the absolute Z-Score exceeds 3. A restart drops the memory, which lowers the sensitivity for one day.

`Z-Score = ( current slope - baseline slope ) / standard deviation of the slope`

```promql
(
  deriv(namespace_container:container_memory_working_set_bytes:max{namespace="loadsim", container="server"}[1h])
  -
  avg_over_time(deriv(namespace_container:container_memory_working_set_bytes:max{namespace="loadsim", container="server"}[1h])[1d:5m])
)
/
stddev_over_time(deriv(namespace_container:container_memory_working_set_bytes:max{namespace="loadsim", container="server"}[1h])[1d:5m])
```

## Forecasts

**Fill level**

A linear regression over the recent fill level, extended 24 hours and 7 days into the future. Once a prediction reaches the capacity, the storage runs full within that time.

`Prediction = regression value now + slope × time ahead`

```promql
predict_linear(namespace:loadsim_data_bytes:max[1d], 24 * 3600)
```

```promql
predict_linear(namespace:loadsim_data_bytes:max[3d], 7 * 24 * 3600)
```

**Time until full**

The time until the fill level reaches the capacity at the current growth rate.

`Time until full = ( capacity - fill level now ) / slope`

```promql
(
  max by (namespace) (loadsim_data_capacity_bytes)
  -
  namespace:loadsim_data_bytes:max
)
/
deriv(namespace:loadsim_data_bytes:max[1d])
```

**Request rate forecast**

The rate at the same time yesterday, scaled by how busy the last six hours were compared with the same six hours yesterday. The scaling only uses data up to one hour before, so the forecast could have been made one hour in advance. It needs a little more than one day of data.

`Forecast = value same time yesterday × ( average last 6h / average same 6h yesterday )`

```promql
namespace:loadsim_requests:rate5m offset 1d
*
(
  avg_over_time(namespace:loadsim_requests:rate5m[6h] offset 1h)
  /
  avg_over_time(namespace:loadsim_requests:rate5m[6h] offset 25h)
)
```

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

## References

- V. Chandola, A. Banerjee, V. Kumar. *Anomaly Detection: A Survey*. ACM Computing Surveys 41(3), Article 15, 2009. [doi:10.1145/1541880.1541882](https://doi.org/10.1145/1541880.1541882). Defines point, contextual and collective anomalies.
- Prometheus. *Query functions*. [prometheus.io/docs/prometheus/latest/querying/functions](https://prometheus.io/docs/prometheus/latest/querying/functions/). Documents `avg_over_time`, `stddev_over_time`, `deriv` and `predict_linear`.
- R. J. Hyndman, G. Athanasopoulos. *Forecasting: Principles and Practice*. 3rd edition, OTexts, 2021. [otexts.com/fpp3](https://otexts.com/fpp3/). Describes the seasonal naive method the request rate forecast builds on.

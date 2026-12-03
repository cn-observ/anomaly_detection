# Anomaly Detection and Forecasting

## Goal

Detect injected anomalies and forecast resources, using only statistical methods in PromQL.

## Setup

tbd.

## Anomalies

**Point anomaly**

A single value, spike or drop, that deviates strongly from the recent baseline. It counts as an anomaly when the absolute Z-Score exceeds 3.

`Z-Score = ( current value - baseline ) / standard deviation`

```
r = x - predict_linear(x[1h], 0)
r / stddev_over_time(r[1h:1m])
```

**Contextual anomaly**

A value that is normal in general but unusual for the time it occurs, such as peak traffic at night. It counts as an anomaly when the absolute Z-Score exceeds 3.

`Z-Score = ( current value - expected value at this time ) / standard deviation`

```
r = x - forecast
r / stddev_over_time(r[1d:5m])
```

**Collective anomaly (Trend)**

A sequence of values that is anomalous as a whole, although no single point stands out. Here detected as a slow drift, such as a memory leak, through its slope. It counts as an anomaly when the absolute Z-Score exceeds 3.

`Z-Score = ( current slope - baseline slope ) / standard deviation of the slope`

```
m = quantile_over_time(0.5, x[15m])
s = deriv(m[1h]) unless on() (time() - max(kube_pod_container_state_started) < 3600)
(s - avg_over_time(s[3d:5m])) / stddev_over_time(s[3d:5m])
```

## Forecasts

**Fill level**

A linear regression over the recent fill level, extended 24 hours and 7 days into the future. Once a prediction reaches the capacity, the storage runs full within that time.

`Prediction = regression value now + slope × time ahead`

```
predict_linear(x[1d], 24 * 3600)
```

```
predict_linear(x[3d], 7 * 24 * 3600)
```

**Time until full**

The time until the fill level reaches the capacity at the current growth rate.

`Time until full = ( capacity - fill level now ) / slope`

```
(capacity - x) / deriv(x[1d])
```

**Request rate forecast**

A seasonal forecast that takes the rate at the same time on each of the last three days, scales each by the change since then, and uses the median. It needs a little more than one day of data and uses up to three days.

`Forecast = median over n = 1..3 of ( value same time n days ago × ( average last 6h / average same 6h n days ago ) )`

```
f(n) = x offset nd * (avg_over_time(x[6h] offset 1h) / avg_over_time(x[6h] offset (n * 24 + 1)h))
quantile without (day) (0.5,
  label_replace(f(1), "day", "1", "", "")
  or label_replace(f(2), "day", "2", "", "")
  or label_replace(f(3), "day", "3", "", "")
)
```

## Functions

- `x[1h]`: Range selector. All samples of `x` from the last hour.
- `avg_over_time(x[1h])`: Mean of all samples in the range. Used as the baseline.
- `stddev_over_time(x[1h])`: Standard deviation of all samples in the range. It shows how strongly the values usually spread around the mean.
- `quantile_over_time(0.5, x[15m])`: Median of all samples in the range. Unlike the mean it ignores single outliers.
- `offset 1d`: Shifts the query into the past, here by one day.
- `deriv(x[1h])`: Slope per second, from a linear regression over the range. Positive means rising, negative means falling.
- `predict_linear(x[6h], t)`: Value in `t` seconds, from a linear regression over the range. With `t = 0` it is the value of the regression line now.
- `r[1d:5m]`: Subquery. Evaluates the expression `r` every 5 minutes over the last day, so that `_over_time` functions can work on a computed expression.
- `a unless on() b`: Drops all results of `a` as soon as `b` returns anything.
- `label_replace(v, "day", "1", "", "")`: Adds the label `day="1"` to every series of `v`, so that series from different offsets can be told apart.
- `a or b`: All series of `a`, plus the series of `b` that have no match in `a`.
- `quantile without (day) (0.5, v)`: Median across the series of `v` that differ only in the label `day`.

## References

- V. Chandola, A. Banerjee, V. Kumar. *Anomaly Detection: A Survey*. ACM Computing Surveys 41(3), Article 15, 2009. [doi:10.1145/1541880.1541882](https://doi.org/10.1145/1541880.1541882). Defines point, contextual and collective anomalies.
- Prometheus. *Query functions*. [prometheus.io/docs/prometheus/latest/querying/functions](https://prometheus.io/docs/prometheus/latest/querying/functions/). Documents `avg_over_time`, `stddev_over_time`, `quantile_over_time`, `deriv` and `predict_linear`.

# Chapter 8 — Manual Instrumentation: Metrics

## 1. The Metrics Pipeline

```text
MeterProvider → Meter → instrument → (View) → MetricReader → MetricExporter
```

```python
def create_meter(name: str, version: str) -> metric_api.Meter:
    reader = PeriodicExportingMetricReader(
        ConsoleMetricExporter(), export_interval_millis=5000
    )
    provider = MeterProvider(metric_readers=[reader], views=create_views())
    metric_api.set_meter_provider(provider)
    return metric_api.get_meter(name, version)
```

| Concept | Meaning |
|---|---|
| **Meter** | Creates instruments; it does not record anything |
| **Instrument** | Records measurements |
| **Measurement** | One recorded value, such as `+1` |
| **Data point** | Aggregated measurements, as exported |

## 2. Instruments

| Instrument | Behaviour | Example |
|---|---|---|
| Counter | Only increases | Total requests |
| UpDownCounter | Increases and decreases; can be summed | Open connections |
| Gauge | Current value; summing it makes no sense | CPU utilization |
| Histogram | Distribution of values in buckets | Request duration |

- **Synchronous:** called where the event happens (`add`, `record`).
- **Asynchronous (observable):** a **callback** that the reader invokes on collection.
- The histogram has no asynchronous variant.

Create instruments **once**, not inside a request handler.

## 3. Reading the Output

| Section | Identifies |
|---|---|
| `resource` | The service |
| `scope` | The name and version given to `get_meter` |
| `metrics` | The instrument |
| `data_points` | Value, attributes, and timestamps |

- `aggregation_temporality`: `2` is **cumulative** (total since start), `1` is **delta** (since the last collection).
- `is_monotonic`: `true` if the sum only increases. It applies to sums, not to gauges.

## 4. Dimensions and Cardinality

Each unique combination of attributes is a separate **time series**. Attributes multiply:

```text
3 methods × 5 routes × 4 status codes = up to 60 series
                       × 100,000 users = up to 6,000,000 series
```

- Good dimensions have few, known values: method, route, status code.
- Avoid user IDs, trace IDs, and raw URLs. Those details belong in traces or logs.
- `request.path` in Flask records any URL a client tries. The route template is safer.

## 5. The Four Golden Signals

| Signal | Question | Instrument in the lab |
|---|---|---|
| **Traffic** | How many requests? | Counter |
| **Errors** | How many fail? | Counter with a `state` attribute |
| **Latency** | How long do they take? | Histogram |
| **Saturation** | How full is the resource? | Observable gauge |

- `error_rate` in the lab is a **count**. The rate is calculated later: failures ÷ total.
- **Utilization** is how busy a resource is; **saturation** is the work waiting for it.
- **P95** is the value below which 95% of the measurements fall. Averages hide slow requests.

## 6. Views

A View changes what the SDK outputs without changing the instrumentation.

```python
View(instrument_type=Counter, instrument_name="traffic_volume", name="test")      # rename
View(instrument_type=ObservableGauge, instrument_name="process.cpu.utilization",
     aggregation=DropAggregation())                                                # drop
View(instrument_type=Histogram, instrument_name="*",
     aggregation=ExplicitBucketHistogramAggregation((0.005, 0.01, 0.05, 0.1, 0.5, 1, 5)))  # buckets
```

**Bucket bounds must use the same unit as the measurement.** The SDK version used in the lab has default bounds suited to milliseconds, so durations in seconds almost all fall into the same bucket.

## 7. Traces and Metrics Compared

| Traces | Metrics |
|---|---|
| One request | Many requests, aggregated |
| `TracerProvider`, `Tracer` | `MeterProvider`, `Meter` |
| `SpanProcessor` | `MetricReader` |
| Can be sampled | Count every event |

### Key takeaway

**Start from the question, choose the instrument that answers it, and keep the dimensions few and bounded.**

---
*Study notes based on Chapter 8 course material from LFS148 — Getting Started with OpenTelemetry.*

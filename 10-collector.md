# Chapter 10 — OpenTelemetry Collector

## 1. Why Use a Collector?

It **decouples** generating telemetry from processing and exporting it.

| | Without a Collector | With a Collector |
|---|---|---|
| Configuration | Spread across applications | In one place |
| Changing the pipeline | Redeploy each application | Change only the Collector |
| SDK configuration | Larger | Leaner |
| Troubleshooting | Many places | One place |
| Processing cost | Paid by the application | Offloaded to another process |

The Collector runs **outside** the application code. It does not replace the SDK, and it does not store telemetry long term.

## 2. The Pipeline

```text
receivers → processors → exporters        (one pipeline per signal)
```

| Component | Role | Examples |
|---|---|---|
| **Receiver** | Gets data in and converts it to an internal format | `otlp`, `zipkin`, `statsd`, `prometheus` |
| **Processor** | Changes the data on its way | `batch`, `filter`, `attributes` |
| **Exporter** | Sends data to a backend or another Collector | `otlp`, `debug` |

Receivers can be:

- **Push:** the source sends the data (`otlp`, `zipkin`, `statsd`).
- **Pull:** the Collector fetches the data (`prometheus`).

The **contrib** distribution includes many more components than **core**.

## 3. Processors

| Reason | Example |
|---|---|
| Data quality | Add, rename, or delete attributes |
| Governance and compliance | Route data to specific backends |
| Cost | Drop unwanted data, tail-based sampling |
| Security | Scrub sensitive data |
| Data flow | Batch, retry, memory limit |

**Order matters.** A sensible order:

```text
memory_limiter → filter → attributes → batch
```

In practice, retry is usually configured in the **exporter** (`retry_on_failure`).

## 4. Configuration

```text
1. Define   receivers, processors, exporters
2. Enable   service.pipelines
```

- A component that is defined but not listed in a pipeline is **not used**.
- Processors run in the order listed in the **pipeline**, not in the order they are defined.
- Component IDs are `type/name`, such as `otlp/2`. The name allows several components of the same type.
- Pipeline IDs follow the same idea: `traces/errors`.

## 5. Deployment Patterns

| Pattern | Location | Strength | Weakness |
|---|---|---|---|
| **Sidecar** | Same pod as the application | Uses `localhost`, minimal latency | One Collector per pod |
| **Node agent** | One per node (`DaemonSet`) | Close to the applications; can read host data | Shares the node's resources |
| **Standalone service** | Dedicated deployment behind a load balancer | Scales with demand; does not compete with applications | Extra network latency |

Patterns can be combined, because one Collector can send OTLP to another:

```text
application → sidecar (initial filtering) → standalone (tail sampling) → backend
```

- **Tail sampling needs the complete trace**, so a sidecar cannot do it when a trace spans several pods.
- With several standalone Collectors, all spans of a trace must reach the same one, for example with the `loadbalancing` exporter.
- There is no single perfect deployment.

## 6. Lab: A Basic Pipeline

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:

exporters:
  debug:
    verbosity: detailed

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug]
    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug]
    logs:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug]
```

- `0.0.0.0` makes the ports reachable from outside the container.
- `debug` prints the telemetry to the Collector's own output: `docker compose logs -f otelcol`.

In Python, replace the console exporters:

| Signal | From | To |
|---|---|---|
| Traces | `ConsoleSpanExporter` | `OTLPSpanExporter` |
| Metrics | `ConsoleMetricExporter` | `OTLPMetricExporter` |
| Logs | `ConsoleLogExporter` | `OTLPLogExporter` |

```python
OTLPSpanExporter(endpoint="localhost:4317", insecure=True)
```

### Corrections to the lab text

- The Python classes use **Span**, not Trace: `ConsoleSpanExporter` and `OTLPSpanExporter`.
- In the Prometheus receiver example, `config:` must be nested **inside** `prometheus:`.

## Quick Review

| Question | Answer |
|---|---|
| Must the Collector be embedded in the application code? | No, it is a separate process |
| Does it optimize memory inside the SDK? | No, it moves work out of the application |
| Why does a sidecar have low latency? | It communicates over `localhost` |
| gRPC and HTTP ports for OTLP? | `4317` and `4318` |

### Key takeaway

**Define the components, enable them in a pipeline, and keep telemetry decisions out of the application.**

---
*Study notes based on Chapter 10 course material from LFS148 — Getting Started with OpenTelemetry.*

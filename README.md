# Getting Started with OpenTelemetry — LFS148

Study notes for the Linux Foundation course **LFS148 — Getting Started with OpenTelemetry**.

## Chapters

- [Chapter 1 — Observability Fundamentals](README.md)
- [Chapter 2 — OpenTelemetry Framework](02-opentelemetry-framework.md)
- [Chapter 3 — Instrumentation](03-instrumentation.md)
- [Lab — Automatic Instrumentation](lab-automatic-instrumentation.md)
- [Chapter 7 — Manual Instrumentation: Traces](07-manual-tracing.md)
- [Chapter 8 — Manual Instrumentation: Metrics](08-manual-metrics.md)
- [Chapter 9 — Manual Instrumentation: Logs](09-manual-logs.md)
- [Chapter 10 — OpenTelemetry Collector](10-collector.md)

---

## 1. Workload and Resource Analysis

**Observability** is the ability to infer a system's internal state from its external outputs. It is especially important in distributed systems, where independent computers and services work together and make troubleshooting more complex.

An observable-system model considers three factors:

1. **Workload:** the operations or transactions a system performs to fulfill its objectives.
2. **Software abstractions:** the components that structure the system, such as load balancers, services, pods, and containers.
3. **Resources:** the physical computing resources used to perform the work, such as CPU, memory, disk, and network.

Application developers often focus on workload, while operations teams tend to focus on physical resources. Understanding a system requires combining both perspectives.

Telemetry is commonly captured through **logs, metrics, and traces**.

## 2. The Three Pillars of Observability

### Logs

A **log** is an append-only record of events that occur in a system. A log entry typically contains:

- **Timestamp:** when the event occurred.
- **Message:** details about the event.

Log formats differ between software types and even between projects using similar technologies.

Logs have evolved from human-readable text to **structured logging**, where events are represented as key/value pairs so machines can process them more easily.

Because containerized applications are distributed and often ephemeral, collecting logs by connecting to individual machines is impractical. Logging agents and protocols forward records to centralized services, where they can be stored, searched, and filtered.

### Metrics

A **metric** is a numerical value derived by applying a statistical measure to a group of events. Metrics are aggregates that provide a high-level view of a system and can be graphed over time.

Common metric types shown in this chapter are:

- **Counter:** a cumulative value that increases as events occur.
- **Gauge:** a value that can increase or decrease.
- **Histogram:** groups observations into buckets to show their distribution.
- **Summary:** provides statistical summaries of observations.

Metric systems use instruments to extract measurements, formats and protocols to represent and transmit them, time-series databases to store them, and frontends to present them.

### Traces

**Distributed tracing** follows a request or transaction as it travels through the components of a distributed system.

Traditional logs can make it difficult to reconstruct the chain of events across services. Operators may need extensive filtering, timestamp comparisons, and application-specific knowledge.

Google's **Dapper** helped popularize distributed tracing. The central idea is to add transactional context to telemetry so related events can be connected, causality can be inferred, and the journey of a request can be reconstructed.

- **Trace ID:** identifies a complete trace.
- **Span ID:** identifies an individual operation within a trace.

### Quick comparison

| Signal | Main purpose | Question it helps answer |
|---|---|---|
| Logs | Record individual events and their details | What happened? |
| Metrics | Show aggregated numerical behavior over time | How is the system behaving? |
| Traces | Follow a request across components | Where did the request go, and where did it slow down or fail? |

## 3. Problems with Traditional, Pillar-Based Observability

Mature tools exist for generating, collecting, storing, and analyzing logs, metrics, and traces. However, managing these signals in separate systems creates several problems.

### Siloed Telemetry

When telemetry signals are stored in disconnected tools, investigating an incident requires moving between them:

1. Detect an alert or anomaly in a metrics dashboard.
2. Compare other metrics around the same time.
3. Switch to the logging system and filter for related events.
4. Try to reconstruct the transaction and the services involved.

This process is difficult because traditional logging systems may not preserve enough context, such as trace IDs and span IDs. The operator must manually connect fragmented information, creating significant **cognitive load**.

### Lack of an Instrumentation Standard

Telemetry can be inconsistent across services and components. Without common conventions and identifiers, correlating events across services is difficult.

Different solution-specific libraries also make it harder to integrate telemetry into one coherent system. The result is fragmented views of system behavior.

### No Built-in Instrumentation in Open Source Software

Applications depend heavily on open source libraries, frameworks, and components. Their maintainers understand which internal events are important, but there has not always been a common way to expose this information through native instrumentation.

Using vendor-specific instrumentation adds dependencies and can force users to adopt a particular observability solution.

An alternative is to expose **observability hooks** and let users connect them through custom **adapters**. This is flexible, but adapters must be maintained as software changes and may add overhead when converting between telemetry formats.

Tracing also needs agreement on how trace context is propagated between components.

### Struggling Observability Vendors / High Barrier for Entry

Maintaining integrations for a growing, heterogeneous software ecosystem is expensive. Vendors may struggle to provide instrumentation for every library, framework, and component.

This can make customers reluctant to adopt a solution. Vendors may end up investing heavily in **N-to-N format converters** rather than analysis capabilities. Converting telemetry from foreign formats can also degrade data quality and make analysis harder.

## 4. What Is OpenTelemetry?

**OpenTelemetry (OTel)** is an open source project that provides standardized tools and APIs for generating, collecting, and exporting telemetry data: traces, metrics, and logs.

Its goals include:

- **Unified telemetry:** make it easier to correlate logs, metrics, and traces.
- **Vendor neutrality:** allow telemetry to be sent to different backends instead of tying instrumentation to one provider.
- **Cross-platform support:** support multiple programming languages and platforms.

### What OpenTelemetry Is Not

OpenTelemetry is not:

- **An all-in-one monitoring platform:** it does not replace platforms such as Datadog, New Relic, or Prometheus.
- **A storage or dashboarding solution:** it does not itself store or visualize telemetry; external systems such as Grafana, Jaeger, or Prometheus can handle storage and presentation.
- **A pre-configured monitoring tool:** it requires configuration and integration and does not automatically provide monitoring or alerting out of the box.
- **A performance optimizer:** it provides diagnostic data, but developers must interpret that data and make performance improvements.

In short, OpenTelemetry standardizes telemetry generation, collection, and export. Other platforms can store, visualize, analyze, and alert on that data.

## 5. Why Is OpenTelemetry Promising?

The chapter highlights four key benefits:

1. **Instrument once, use everywhere:** instrument code once and reuse that instrumentation with different backends. The project follows stability processes; once an API is declared stable, users should not experience breaking API changes.
2. **Separate telemetry generation from analysis:** keep instrumentation independent from the platform that analyzes the data. This makes it easier to change vendors without re-instrumenting the application.
3. **Make software observable by default:** open source maintainers can include native, vendor-neutral instrumentation in their projects.
4. **Improve how telemetry is used:** link logs, metrics, and traces through shared context. For example, an operator could move from an unusual metric directly to related logs, reducing cognitive load.

## 6. Key Takeaways

- Observability combines workload, software abstractions, and physical resources to understand system behavior.
- Logs capture detailed events, metrics provide aggregated measurements, and traces reconstruct request flows.
- Separate telemetry systems and inconsistent instrumentation make root-cause analysis harder.
- OpenTelemetry is an open, vendor-neutral approach to generating, collecting, and exporting correlated telemetry.
- OpenTelemetry complements observability backends; it is not itself an all-in-one monitoring, storage, dashboarding, or optimization platform.

## Quick Review

| Term | Remember |
|---|---|
| Append-only log | A record to which new events are appended |
| Structured logging | Logs represented as machine-readable key/value data |
| Counter | Cumulative metric that increases |
| Gauge | Metric that can increase or decrease |
| Histogram | Metric that groups observations into buckets |
| Summary | Statistical summary of observations |
| Trace ID | Identifies a trace |
| Span ID | Identifies an operation within a trace |
| Siloed telemetry | Signals stored in disconnected systems |
| Instrumentation | Code or mechanisms that produce telemetry |
| Vendor-neutral | Not tied to one observability provider |
| Cognitive load | Mental effort required to connect fragmented information |

---
*Study notes based on Chapter 1 course material from LFS148 — Getting Started with OpenTelemetry.*

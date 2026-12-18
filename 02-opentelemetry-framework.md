# Chapter 2 — OpenTelemetry Framework

## 1. OpenTelemetry Specification

The **OpenTelemetry Specification** is language-agnostic. It defines common terminology and technical requirements so telemetry can be generated consistently across languages and platforms.

The specification covers the main signals:

- **Tracing**
- **Metrics**
- **Logs**

For each signal, it defines an **API specification** and an **SDK specification**. It also defines data-related standards such as **OTLP** and **Semantic Conventions**.

### API Specification

- Defines the conceptual interfaces that implementations must follow.
- Describes how telemetry can be generated, processed, and exported.
- Helps keep implementations compatible.

### SDK Specification

- Guides language-specific SDK implementations.
- Defines requirements for an implementation to conform to the API.
- Covers configuration, processing, and exporting telemetry.

### Data standards

- **Semantic Conventions:** standardize common telemetry attribute names and meanings.
- **OTLP:** defines how telemetry is encoded and transported.

## 2. Vendor-Neutral, Language-Specific Instrumentation

Applications use language-specific OpenTelemetry implementations that conform to the language-agnostic specification.

OpenTelemetry separates the **API** from the **SDK**:

| API | SDK |
|---|---|
| Defines interfaces and constants. | Implements the API. |
| Used by application and library developers to add vendor-neutral instrumentation. | Contains the logic to generate, process, and export telemetry. |
| Does not perform telemetry operations by default. | Provides the actual implementation. |

At application startup, a **Provider** is registered for each signal. API calls are then routed to the corresponding Provider.

If no Provider is registered, OpenTelemetry uses a **No-op implementation**, which makes API calls do nothing.

### Instrumentation approaches

1. **Automatic instrumentation:** captures telemetry without requiring source-code changes, when supported.
2. **Instrumentation libraries:** provide ready-made integrations for libraries and frameworks; they may or may not require code changes.
3. **Manual instrumentation:** developers add instrumentation directly to application code for precise control.

### Why separate API and SDK?

- Libraries can include lightweight, vendor-neutral instrumentation.
- Users are not forced to take on SDK dependencies they may not need.
- It reduces potential dependency conflicts.
- Users can select a suitable SDK implementation.
- Applications can include instrumentation without necessarily paying its runtime cost when no SDK Provider is enabled.

## 3. OpenTelemetry Collector

The **OpenTelemetry Collector** is a standalone component that manages telemetry pipelines between instrumented applications or infrastructure and telemetry backends.

Its core pipeline has three stages:

1. **Receive:** accept telemetry from different sources.
2. **Process:** filter, transform, normalize, enrich with metadata, buffer, and route telemetry.
3. **Export:** forward telemetry to one or more destinations.

The Collector helps operators centralize telemetry handling instead of building and maintaining separate pipelines for every source and backend.

## 4. OTLP — OpenTelemetry Protocol

**OTLP** is an open, vendor-neutral protocol that defines:

- How telemetry data is encoded.
- How encoded telemetry is transported over a network.

It can be used between telemetry producers, Collectors, and backends. OTLP improves interoperability and reduces the need for many proprietary format adapters.

The Collector can also receive and export other formats, such as Prometheus metrics or Zipkin traces. OTLP is often preferred because it aligns with OpenTelemetry's data model and can reduce format-conversion overhead.

### Transport mechanisms

OTLP supports:

- HTTP/1.1
- HTTP/2
- gRPC

The choice depends on application requirements such as performance, reliability, and security.

### Encoding formats

- **Protocol Buffers (Protobuf):** compact binary encoding that is efficient for network transmission and supports schema evolution.
- **JSON:** human-readable, but generally produces larger payloads and more network traffic.

## 5. End-to-End Flow

1. Applications and infrastructure generate telemetry through instrumentation.
2. OpenTelemetry APIs and SDKs provide language-specific instrumentation.
3. Telemetry is transmitted, commonly using OTLP.
4. The Collector receives, processes, and exports telemetry.
5. Telemetry backends store and analyze the data using their own tools.

## 6. Quick Review

| Component | Main responsibility |
|---|---|
| Specification | Defines common terminology and requirements. |
| API | Defines interfaces used to instrument code. |
| SDK | Implements the API and handles telemetry operations. |
| Provider | Connects API calls to the implementation for a signal. |
| No-op | Default behavior that performs no telemetry operation when no Provider is registered. |
| Automatic instrumentation | Captures telemetry with minimal or no code changes. |
| Instrumentation library | Provides an integration for a library or framework. |
| Manual instrumentation | Adds telemetry directly in application code. |
| Collector | Receives, processes, and exports telemetry. |
| OTLP | Encodes and transports telemetry. |
| Semantic Conventions | Standardize telemetry attribute names and meanings. |
| Protobuf / JSON | Supported telemetry encoding formats. |

### Key takeaway

**The OpenTelemetry Specification defines the rules; the API provides instrumentation interfaces; the SDK implements telemetry behavior; the Collector manages telemetry pipelines; and OTLP transports telemetry between components.**

---
*Study notes based on Chapter 2 course material from LFS148 — Getting Started with OpenTelemetry.*

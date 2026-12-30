# Lab — Automatic Instrumentation in Java and Python

## 1. The Scenario

A Flask UI calls a Spring Boot backend, which uses a database. Both are instrumented at startup and send traces to Jaeger.

```text
browser → Flask (5000) → Spring Boot (8080) → H2
             │                │
             └──── OTLP ──────┴──→ Jaeger (4317 gRPC, 4318 HTTP, 16686 UI)
```

## 2. Zero-Code Instrumentation

| | Java | Python |
|---|---|---|
| Get it | One agent JAR with all its instrumentations | `opentelemetry-distro`, then `opentelemetry-bootstrap --action=install` |
| Run it | `java -javaagent:./opentelemetry-javaagent.jar -jar app.jar` | `opentelemetry-instrument python app.py` |
| Rebuild | No | No |

`opentelemetry-bootstrap` looks at the installed packages and installs the matching instrumentation libraries.

### Configuration through environment variables

```bash
export OTEL_SERVICE_NAME=todoui-flask
export OTEL_TRACES_EXPORTER=otlp      # or console
export OTEL_METRICS_EXPORTER=none
export OTEL_LOGS_EXPORTER=none
export OTEL_EXPORTER_OTLP_ENDPOINT=localhost:4317
export OTEL_EXPORTER_OTLP_INSECURE=true
```

- Without configuration, the Java agent sends to `localhost:4318` and logs errors if nothing listens there. **The application keeps working.**
- `export` only affects the current terminal.

## 3. Reading the Trace

One `GET /todos/` produces a span per layer, all with the same `trace_id`:

```text
Tomcat       GET /todos/               SERVER
Spring Data   └ TodoRepository.findAll  INTERNAL
Hibernate        └ SELECT … Todo        INTERNAL
JDBC                └ SELECT testdb.todo CLIENT
```

| Span kind | Meaning |
|---|---|
| `SERVER` | Handles a request from another component |
| `INTERNAL` | Work inside the application |
| `CLIENT` | Calls another component, such as a database |

The console prints the innermost span first because a span is exported when it **ends**.

## 4. The Limitation

Automatic instrumentation covers known points in libraries. It does not see custom methods or internal variables. A slow custom method shows up as a **gap** in the trace.

## 5. Filling the Gap

### Java: annotations

Add `io.opentelemetry.instrumentation:opentelemetry-instrumentation-annotations`, annotate, and rebuild:

```java
@WithSpan
String someInternalMethod(@SpanAttribute String todo) { … }
```

The annotations only mark the method. **The agent creates the span.**

Methods can also be selected without code changes:

```bash
export OTEL_INSTRUMENTATION_METHODS_INCLUDE="io.novatec.todobackend.TodobackendApplication[someInternalMethod]"
```

Span attributes cannot be configured this way; they need code.

### Python: automatic plus manual

```python
tracer = trace.get_tracer("todo.tracer")

with tracer.start_as_current_span("add") as span:
    span.set_attribute("todo.value", new_todo)
```

The manual span joins the automatic trace because both use the same provider.

## 6. Quick Review

| Term | Remember |
|---|---|
| Zero-code | Changes the start command, not the source |
| `@WithSpan` | Creates a span for a method |
| `@SpanAttribute` | Records a parameter as an attribute |
| Polyglot trace | Python and Java spans share one `trace_id` |

### Key takeaway

**Automatic instrumentation gives the skeleton of the trace. The more specific the detail you need, the more instrumentation code you write.**

---
*Study notes based on the automatic instrumentation labs from LFS148 — Getting Started with OpenTelemetry.*

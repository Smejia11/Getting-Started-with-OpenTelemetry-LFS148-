# Chapter 7 — Manual Instrumentation: Traces

## 1. API and SDK

| Part | Role | Examples |
|---|---|---|
| **API** | What application code calls | `start_as_current_span`, `set_attribute` |
| **SDK** | Processes and exports the data | `TracerProvider`, `BatchSpanProcessor`, exporters |

Without a registered SDK provider, the API uses a **no-op** implementation: nothing is exported **and there is no error**. Libraries should depend only on the API.

## 2. The Tracing Pipeline

```text
TracerProvider → Tracer → span → SpanProcessor → SpanExporter → console or backend
```

```python
def create_tracer(name: str, version: str) -> trace.Tracer:
    provider = TracerProvider(resource=create_resource(name, version))
    provider.add_span_processor(BatchSpanProcessor(ConsoleSpanExporter()))
    trace.set_tracer_provider(provider)
    return trace.get_tracer(name, version)
```

## 3. Anatomy of a Span

| Field | Answers |
|---|---|
| `name` | Which operation? |
| `trace_id` | Which request? |
| `span_id` | Which operation instance? |
| `parent_id` | Who called it? `null` for the root span |
| `start_time`, `end_time` | How long did it take? |
| `attributes` | With what data? Describes **this operation** |
| `resource` | Which service? The same for **every span** of the process |

## 4. Creating Spans

```python
@app.route("/")
@tracer.start_as_current_span("index")
def index():
    span = trace.get_current_span()
    span.set_attribute(SpanAttributes.HTTP_REQUEST_METHOD, request.method)
    do_stuff()
```

- `start_as_current_span` makes the span current, so spans created inside it become its **children**.
- **Decorator order matters.** `@app.route` goes on top. If the tracer decorator is above it, Flask registers the undecorated function and no span is created.
- Use **semantic conventions** for attribute names.

## 5. Context Propagation

Context flows by itself inside a process. Between services it must travel with the request.

```text
service A ── inject ──→ traceparent header ── extract ──→ service B
```

| Service A | Service B |
|---|---|
| `trace_id` | the same `trace_id` |
| `span_id` | becomes the `parent_id` |
| | generates its own `span_id` |

### Sending

```python
headers = {}
inject(headers)
requests.get(url, headers=headers)   # forgetting headers=headers breaks the trace silently
```

### Receiving

```python
@app.before_request
def before_request_func():
    ctx = extract(request.headers)
    request.environ["previous_ctx_token"] = context.attach(ctx)

@app.teardown_request
def teardown_request_func(err):
    token = request.environ.get("previous_ctx_token")
    if token:
        context.detach(token)
```

`extract` only reads the header. `attach` makes the context current, which is where the tracer looks. `detach` restores the previous one.

### The `traceparent` header

```text
00-b9041f02352d1558fcdd9ea3804da1f0-aa8b34aa3f883298-01
version        trace_id              parent span id   flags
```

OpenTelemetry uses **W3C Trace Context** by default. Zipkin's **B3** is an alternative format.

## 6. Quick Review

| Term | Remember |
|---|---|
| No-op provider | Default when no SDK is registered |
| `SpanProcessor` | Receives finished spans; may batch them |
| `SpanExporter` | Delivers spans to a destination |
| `inject` / `extract` | Write / read context in a carrier |
| `attach` / `detach` | Activate / restore a context |
| Propagator | Serializes context so it can cross the network |

### Key takeaway

**A trace is a set of spans that share a `trace_id`. Context is what connects them, inside a process and across services.**

---
*Study notes based on Chapter 7 course material from LFS148 — Getting Started with OpenTelemetry.*

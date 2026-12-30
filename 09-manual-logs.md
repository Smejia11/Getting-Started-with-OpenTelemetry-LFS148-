# Chapter 9 — Manual Instrumentation: Logs

## 1. Why OpenTelemetry Logging?

| Before | With OpenTelemetry |
|---|---|
| One agent per signal | One Collector |
| Three platforms with **no correlation** | The signals are **correlated** |

In OpenTelemetry, data that is neither part of a trace nor a metric is a **log**. Events are specialized log entries.

## 2. A Bridge, Not a New Logger

Traces and metrics have new APIs. Logging **integrates with the logging library you already use**.

```text
logging → LoggingHandler → LogRecordProcessor → LogRecordExporter → Collector
```

| Concept | Role |
|---|---|
| **Logs Bridge API** | Connects logging libraries to OpenTelemetry; **not meant for application developers** |
| **LoggerProvider** | Creates loggers and holds the `Resource` |
| **LoggingHandler** | Connects Python's `logging` module to OpenTelemetry |
| **LogRecordProcessor** | Receives each record: `Simple` (immediately) or `Batch` (in groups) |
| **LogRecordExporter** | Sends the records to the console or the Collector |

## 3. The LogRecord

The common data model that other formats, such as syslog or Apache logs, can be mapped to.

| Field | Example |
|---|---|
| `timestamp` | When it happened |
| `severity_text` | `INFO` |
| `body` | The message |
| `attributes` | Extra key/value data |
| `trace_id`, `span_id` | The active span |
| `resource` | `service.name` |

## 4. Python Logging Basics

```text
DEBUG < INFO < WARNING < ERROR < CRITICAL
               └─ shown by default from here
```

```python
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s - %(name)s - %(process)d - %(levelname)s - %(message)s",
)
```

- By default, messages go to **stderr**.
- `%(name)s` is the **logger** name. It is `root` unless you use `logging.getLogger(__name__)`.
- `logging.warn` is deprecated; use `logging.warning`.

## 5. Manual Setup

`logging_utils.py`

```python
from opentelemetry.sdk._logs import LoggerProvider, LoggingHandler
from opentelemetry.sdk._logs.export import ConsoleLogExporter, SimpleLogRecordProcessor
from opentelemetry.sdk.resources import Resource

logger_provider = LoggerProvider(
    resource=Resource.create({"service.name": "example-app"}),
)
logger_provider.add_log_record_processor(SimpleLogRecordProcessor(ConsoleLogExporter()))
handler = LoggingHandler(logger_provider=logger_provider)
```

`app.py`

```python
import logging
from logging_utils import handler

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger()
logger.addHandler(handler)
```

**Order matters.** `basicConfig` does nothing if the root logger already has a handler, so calling it after `addHandler` leaves the level at `WARNING` and hides `INFO` logs.

## 6. Correlating Logs with Traces

The log copies the IDs of the **active span**. Without one, they are zero.

```python
logger.info("outside")                              # trace_id 0x0000...
with tracer.start_as_current_span("index"):
    logger.info("inside")                           # trace_id 0x1ebd...
```

The logging call does not change; only the span is added.

## 7. Good Practices

- Use `BatchLogRecordProcessor` in production.
- Do not log personal data. The lab output includes a name and an address; a user ID is enough.
- Use the severity that matches the event, instead of raising it to make it visible.

## Quick Review

| Question | Answer |
|---|---|
| Should application developers call the Logs Bridge API? | No, the logging library does |
| Why is `trace_id` zero? | There is no active span |
| Why is the `INFO` log missing? | The default level is `WARNING` |
| Simple or Batch? | Simple to learn, Batch in production |

### Key takeaway

**Keep your logger, attach a handler, and log inside a span: the `trace_id` links the log to its trace.**

---
*Study notes based on Chapter 9 course material from LFS148 — Getting Started with OpenTelemetry.*

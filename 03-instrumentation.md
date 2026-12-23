# Chapter 3 — Instrumentation

## 1. What Is Instrumentation?

**Instrumentation** is the work of making an application report what it is doing while it runs, by adding code or by using tools that add it. An instrumented application emits telemetry: **traces, metrics, and logs**.

It is the first step of observability. Without it, the Collector and the backends have nothing to show:

```text
instrument → Collector → backend (Jaeger, Prometheus) → understand
```

Two consequences to keep in mind:

- **It depends on the language.** Each runtime is instrumented in its own way. OpenTelemetry keeps the result consistent through shared conventions and OTLP.
- **More specific questions need more specific instrumentation.** Generic tools can report an HTTP request; only your code knows what that request means to the business.

## 2. Three Types of Instrumentation

| Type | Effort | Control | Code changes |
|---|---|---|---|
| **Automatic** | Low | Limited | None |
| **Instrumentation libraries** | Moderate | Medium | None to moderate |
| **Manual** | High | Full | Extensive |

The documentation also uses two broader terms:

- **Zero-code:** automatic instrumentation.
- **Code-based:** manual instrumentation, and usually libraries that are set up in code.

### Automatic

An agent or launcher attaches to the application at startup. The source code stays the same; only the start command changes.

```bash
# Java
java -javaagent:./opentelemetry-javaagent.jar -jar app.jar

# Python
opentelemetry-instrument python app.py

# Node.js
node --require @opentelemetry/auto-instrumentations-node/register index.js
```

### Instrumentation libraries

A separate package adds telemetry to one framework or library, such as Express, Django, or Spring. You choose which ones to load.

```js
startNodeSdk({
  instrumentations: [new HttpInstrumentation(), new ExpressInstrumentation()],
});
```

### Manual

You call the OpenTelemetry API inside your own logic.

```js
tracer.startActiveSpan('calculate-total', (span) => {
  span.setAttribute('event.guests', guests);
  // business logic
  span.end();
});
```

## 3. Instrumentation Libraries: Benefits and Challenges

Some frameworks have **native** instrumentation: they emit OpenTelemetry data themselves. A library fills the gap when they do not.

| Benefits | Challenges |
|---|---|
| Cover third-party code you do not own. | Add dependencies whose versions must stay compatible. |
| Avoid writing a span for every route or query. | May have less support than native integrations. |

Good habits:

- Commit the lockfile.
- Upgrade the `@opentelemetry/*` packages together.
- Check whether a package is deprecated before adopting it.

## 4. How Automatic Instrumentation Works

### Java: bytecode manipulation

A Java agent changes classes in memory as the JVM loads them. The files on disk are not modified.

```text
original class → agent transformer → instrumented class in the JVM
```

| Element | Role |
|---|---|
| `premain` | Entry point that runs before the application's `main`. |
| `agentmain` | Entry point for attaching an agent to a JVM that is already running. |
| `ClassFileTransformer` | Receives a class as bytes and can return a modified version. |
| Byte Buddy | Library that makes bytecode changes easier to write. |
| `opentelemetry-javaagent.jar` | Ready-made agent that bundles instrumentation for many frameworks. |

### Other languages

| Language | Mechanism |
|---|---|
| Node.js | Intercepts module loading and wraps functions. |
| Python | Replaces functions at startup (monkey patching). |
| Go | Compiles to native code, so it relies on other approaches such as eBPF or compile-time instrumentation. |

Support for automatic instrumentation therefore varies between languages.

### Trade-offs

- **Benefit:** quick visibility into HTTP calls, databases, and messaging with no code changes.
- **Costs:** some startup and runtime overhead, spans you may not need, and no knowledge of business logic.

## 5. Choosing an Approach

1. Does the framework emit OpenTelemetry data natively? Use that.
2. If not, is there an instrumentation library? Use it, directly or through automatic instrumentation.
3. Do you need business data, or is there no library? Instrument manually.

The approaches are **complementary**. A common setup is automatic instrumentation as a baseline, with manual spans and metrics where the business logic matters.

## 6. Quick Review

| Term | Remember |
|---|---|
| Instrumentation | Makes an application emit telemetry. |
| Automatic / zero-code | Low effort, limited control, no code changes. |
| Instrumentation library | Adapter for a framework without native support. |
| Native instrumentation | Built into the framework itself. |
| Manual instrumentation | Full control, more effort and maintenance. |
| Java agent | Modifies bytecode at load time. |
| `premain` / `agentmain` | Before `main` / on a running JVM. |

### Key takeaway

**Automatic instrumentation tells you what happened; manual instrumentation tells you what it means. Libraries sit in between, and most applications combine them.**

---
*Study notes based on Chapter 3 course material from LFS148 — Getting Started with OpenTelemetry.*

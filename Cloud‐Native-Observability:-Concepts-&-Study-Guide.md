> A general-purpose reference for understanding observability and monitoring principles in modern Spring Boot applications.

---

## Table of Contents

1. [Observability vs. Monitoring — The Distinction](#1-observability-vs-monitoring--the-distinction)
2. [The Three (+ One) Pillars of Observability](#2-the-three--one-pillars-of-observability)
3. [Logging Deep-Dive](#3-logging-deep-dive)
4. [Health Probes & Liveness / Readiness](#4-health-probes--liveness--readiness)
5. [Metrics & Monitoring](#5-metrics--monitoring)
6. [Distributed Tracing](#6-distributed-tracing)
7. [Spring Boot Actuator: Production Management](#7-spring-boot-actuator-production-management)
8. [OpenTelemetry — The Universal Standard](#8-opentelemetry--the-universal-standard)
9. [The Grafana Observability Stack](#9-the-grafana-observability-stack)
10. [12/15-Factor Methodology & Observability](#10-1215-factor-methodology--observability)
11. [Pull-Based vs. Push-Based Strategies](#11-pull-based-vs-push-based-strategies)
12. [Further Reading & Official Resources](#12-further-reading--official-resources)

---

## 1. Observability vs. Monitoring — The Distinction

These terms are often used interchangeably but carry very different meanings:

| | **Monitoring** | **Observability** |
| :--- | :--- | :--- |
| **Nature** | Reactive — checking for known failure states | Proactive — understanding system behaviour without pre-knowing the questions |
| **Questions answered** | "Is the service down?" "Did this alert fire?" | "Why is latency spiking on this one customer's requests?" |
| **Pre-condition** | You must know what to look for in advance | Works even for novel, unanticipated failure modes |
| **Approach** | Dashboards, thresholds, paging | Logs, traces, metrics, correlated together |

"Monitoring involves checking the telemetry available for the application and defining alerts for known failure states."

"Observability goes beyond that and aims at reaching a state where we can ask arbitrary questions about the system without knowing the question in advance."

**Observability** is formally defined as: *"A measure of how well we can infer the internal state of an application from its outputs."*

In a cloud-native system, you achieve observability by combining:

- Structured **Logs** (what happened, when, in which context)
- **Health probes** (is the system able to serve traffic now?)
- Numerical **Metrics** (how is the system performing over time?)
- **Distributed Traces** (how does a single request flow across multiple services?)

---

## 2. The Three (+ One) Pillars of Observability

```mermaid
graph TD
    OBS[Observability]
    OBS --> LOGS["Logs — Event Records"]
    OBS --> METRICS["Metrics — Numerical Aggregations"]
    OBS --> TRACES["Traces — Request Journeys"]
    OBS --> HEALTH["Health Probes — Operational State"]

    LOGS --> LOKI[Grafana Loki]
    METRICS --> PROM[Prometheus]
    TRACES --> TEMPO[Grafana Tempo]
    HEALTH --> ACTUATOR[Spring Boot Actuator]

    LOKI --> GRAFANA[Grafana]
    PROM --> GRAFANA
    TEMPO --> GRAFANA
```

The fourth "pillar" — **Health** — is sometimes considered separate but is equally essential, especially for container orchestration platforms like Kubernetes.

---

## 3. Logging Deep-Dive

### What are Logs?

Logs (or *event logs*) are **discrete records** of something that happened at a specific moment in time. A log record typically contains:

- A **timestamp** — *When* did the event happen?
- A **log level** — How severe or important is this event?
- **Contextual metadata** — Which thread, class, trace ID, user was involved?
- A **human-readable message** — What actually happened?

### Log Levels (most granular → most important)

| Level | When to use |
| :---- | :---------- |
| `TRACE` | Very fine-grained diagnostic output (e.g., every DB query). |
| `DEBUG` | Developer-useful detail for diagnosing issues. Too verbose for production. |
| `INFO` | Normal operational milestone (startup complete, request received). Production-safe. |
| `WARN` | Something unexpected happened, but the system continues. Degraded service. |
| `ERROR` | System is in an inconsistent state; action is required. User-visible failures. |

**Practical rule**: Enable `INFO` in production. Temporarily elevate specific loggers to `DEBUG` using **Spring Boot Actuator's `/actuator/loggers`** endpoint — *no restart required*.

### SLF4J: The Vendor-Neutral Logging Facade

[SLF4J](https://www.slf4j.org/) (Simple Logging Facade for Java) is the standard interface for writing logging code in Java:

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

@RestController
public class BookController {
    private static final Logger log = LoggerFactory.getLogger(BookController.class);

    @GetMapping
    public Iterable<Book> get() {
        log.info("Fetching the list of books in the catalog");
        return bookService.viewBookList();
    }
}
```

By using `Logger` from SLF4J — not directly from Logback or Log4j2 — you can **swap the logging library** without ever touching your application code.

### Logback (Spring Boot Default)

Spring Boot auto-configures [Logback](https://logback.qos.ch/) by default. You can switch to [Log4j2](https://logging.apache.org/log4j/2.x/) by excluding the default starter, but Logback covers most production use cases.

### Log Groups in Spring Boot

Define "log groups" to apply a single log level to multiple related packages:

```yaml
logging:
  group:
    circuitbreaker: io.github.resilience4j, org.springframework.cloud.circuitbreaker
  level:
    circuitbreaker: info
```

Spring Boot ships two built-in groups: `web` (Spring MVC / WebFlux) and `sql` (JDBC).

### Structured Logging & MDC

Structured logs are formatted as **key-value pairs or JSON** rather than unstructured plain text. This dramatically improves searchability in aggregation systems like Loki.

**MDC (Mapped Diagnostic Context)** is the standard Logback/Log4j2 mechanism for attaching per-request data (trace ID, user ID, tenant) to every log message automatically on that thread. The OpenTelemetry Java Agent populates `trace_id` and `span_id` into the MDC automatically, enabling log-to-trace correlation:

```yaml
# Modern Spring Boot correlation pattern (auto-populated by OTel Java Agent)
logging:
  pattern:
    correlation: "[${spring.application.name:},%X{trace_id:-},%X{span_id:-}] "
  include-application-name: false
```

Every log line then automatically embeds `[service-name, trace-id, span-id]`, enabling **direct log-to-trace navigation** in Grafana.

### Cloud-Native Logging Strategy: 15-Factor Rule

**Factor 6** of the [15-Factor App methodology](https://15factor.net/): Treat logs as an **event stream** written to `stdout` / `stderr`. The application should **never manage log files, rotation, or shipping** — that is the platform's responsibility.

### Log Aggregation Architecture

```mermaid
sequenceDiagram
    participant App as Spring Boot App stdout
    participant Driver as Docker Logging Driver fluentd
    participant FB as Fluent Bit Collector
    participant Loki as Grafana Loki
    participant Grafana as Grafana LogQL

    App->>Driver: writes structured log to stdout
    Driver->>FB: forwards via Fluentd protocol port 24224
    FB->>FB: enriches with container_name labels
    FB->>Loki: HTTP push to /loki/api/v1/push
    Grafana->>Loki: LogQL query
    Loki-->>Grafana: matching log streams
```

**Key insight**: The application knows nothing about Fluent Bit or Loki. You can swap any component (e.g., replace Loki with Elasticsearch) without touching application code.

---

## 4. Health Probes & Liveness / Readiness

### What are Health Probes?

Health probes are dedicated HTTP endpoints that cloud platforms (Kubernetes, Nomad, etc.) call periodically to determine whether to send traffic to, restart, or remove an instance.

Spring Boot Actuator exposes them at:

- `/actuator/health/liveness` — Is the JVM process alive and in a valid internal state?
- `/actuator/health/readiness` — Is the application ready to accept new requests right now?
- `/actuator/health` — Full health report including all components.

### Liveness vs. Readiness — The Critical Distinction

| | **Liveness** | **Readiness** |
| :--- | :--- | :--- |
| **Answers the question** | "Is the process in an unrecoverable state?" | "Can I send traffic to this instance right now?" |
| **What happens when DOWN** | Platform **restarts the container** | Platform **stops routing traffic** (no restart) |
| **What makes it fail** | JVM deadlock, OutOfMemoryError, corrupt internal state | Startup still in progress, overloaded, backing service temporarily unavailable |
| **Should include external checks?** | **NO** — a failing DB makes liveness false, causing restart loop and cascading failure | **Selectively YES** — only if the app cannot function at all without that service |

> [!WARNING]
> **Common mistake**: Putting external dependencies (databases, external APIs) in the **liveness** probe. If those services go down, Kubernetes will restart all your instances repeatedly, creating a restart loop and amplifying the outage. Only use liveness for **internal** application health (the JVM state itself).

### Customising Readiness to Include Specific Components

```yaml
# application.yml — Example: include Redis in readiness check
management:
  endpoint:
    health:
      probes:
        enabled: true
      group:
        readiness:
          include: readinessState, redis   # Redis failure means cannot handle sessions -> not ready
```

The decision of which external services to include in the readiness probe should be driven by whether the application can meaningfully degrade its functionality without that service:

- **Include**: Any service the app *cannot* function at all without (e.g., Redis for session-only apps).
- **Exclude**: Services where the app adopts resilience patterns (circuit breakers, fallbacks) and can still serve degraded responses.

### Health Endpoint Response States

| Status | HTTP Code | Meaning |
| :------- | :---------- | :-------- |
| `UP` | `200 OK` | Application is healthy |
| `DOWN` | `503 Service Unavailable` | Application is unhealthy |
| `OUT_OF_SERVICE` | `503` | Deliberately taken offline |
| `UNKNOWN` | `200 OK` | Cannot determine health |

---

## 5. Metrics & Monitoring

### What are Metrics?

Metrics are **numeric measurements, aggregated at regular time intervals**. Unlike logs (discrete events), metrics answer questions like:

- "What's the current CPU usage?" (gauge)
- "How many HTTP requests have been processed in the last minute?" (counter)
- "What's the p95 latency of this endpoint?" (histogram)
- "How long did this task take?" (timer)

### Micrometer: The Vendor-Neutral Metrics Facade

[Micrometer](https://micrometer.io/) is to metrics what SLF4J is to logs — a **vendor-neutral facade** over different metrics backends:

```mermaid
flowchart LR
    APP[Spring Boot App]
    MIC[Micrometer API]
    APP --> MIC
    MIC --> PROM["Prometheus / OpenMetrics"]
    MIC --> DD[Datadog]
    MIC --> TNZ["VMware Tanzu"]
    MIC --> HC[Honeycomb]
    MIC --> NR["New Relic"]
```

Spring Boot auto-configures Micrometer and instruments many common libraries automatically:

- **JVM**: heap/non-heap memory, GC pauses, thread count, class loading
- **HTTP**: request duration, status codes, active requests (Spring MVC, WebFlux)
- **Data**: JDBC connection pool, Hibernate query durations, R2DBC connections
- **Cloud**: Spring Cloud Gateway route metrics (when on classpath)
- **Resilience**: Resilience4J circuit breaker states (via `resilience4j-micrometer`)
- **Messaging**: RabbitMQ, Kafka consumer/producer metrics

### Adding Common Application Tags

Tag all metrics with the application name so you can filter across services in Grafana/Prometheus:

```yaml
management:
  metrics:
    tags:
      application: ${spring.application.name}
```

This adds `application="edge-service"` to every metric, enabling cross-service comparisons.

### Prometheus Exposition Format & OpenMetrics

Prometheus pulls metrics from `/actuator/prometheus` using a plain-text format. Example:

```text
# HELP jvm_threads_states_threads The current number of threads
# TYPE jvm_threads_states_threads gauge
jvm_threads_states_threads{state="runnable",application="catalog-service"} 11.0
jvm_threads_states_threads{state="waiting",application="catalog-service"} 13.0
```

This format has been standardised as **[OpenMetrics](https://openmetrics.io/)** (CNCF-incubating). Spring Boot supports both. To request OpenMetrics format:

```bash
curl http://localhost:9001/actuator/prometheus \
  -H 'Accept: application/openmetrics-text; version=1.0.0; charset=utf-8'
```

### Essential PromQL Queries to Know

```promql
# Request rate per service per status (RED Method: Rate)
sum(rate(http_server_requests_seconds_count[5m])) by (application, status)

# 95th percentile latency (RED Method: Duration)
histogram_quantile(0.95,
  sum(rate(http_server_requests_seconds_bucket[5m])) by (le, application, uri)
)

# Error rate (RED Method: Errors)
rate(http_server_requests_seconds_count{status=~"5.."}[5m])

# JVM Heap Usage ratio
jvm_memory_used_bytes{area="heap"} / jvm_memory_max_bytes{area="heap"}

# Circuit breaker failure rate
resilience4j_circuitbreaker_failure_rate
```

> [!TIP]
> The **RED Method** for microservices: track **Rate** (requests/sec), **Errors** (error rate), **Duration** (latency) for every service. The **USE Method** for infrastructure resources: **Utilization**, **Saturation**, **Errors** for CPU/memory/I/O.

---

## 6. Distributed Tracing

### Why Logs and Metrics Alone Are Not Enough

In a microservices architecture, a single user-facing request may traverse 5–10 services. When something goes wrong, logs and metrics can tell you *that* something failed and roughly *where*, but they cannot easily show you the *complete journey* of a specific failing request across service boundaries.

### Core Concepts

| Concept | Definition |
| :--- | :--- |
| **Trace** | The complete end-to-end record of a single request/transaction, identified by a unique **Trace ID** (typically a 32-character hex string). A trace is composed of one or more spans across one or more services. |
| **Span** | A single timed operation within a trace (e.g., "HTTP handler", "DB query", "outbound HTTP call"). Identified by a `traceId + spanId` pair. Has a start time, end time, and optional metadata (tags/attributes). |
| **Tags / Attributes** | Key-value metadata on a span: `http.method`, `http.status_code`, `db.statement`, `net.peer.name`, etc. |
| **Context Propagation** | The mechanism by which `traceId` and `spanId` are passed from service to service, typically via HTTP headers (`traceparent`, `tracestate` in W3C format). |
| **Baggage** | User-defined data propagated alongside the trace context (e.g., tenant ID, user ID) — used for correlation, not telemetry. |

### A Trace in Practice

```mermaid
sequenceDiagram
    participant Browser
    participant Edge as "Edge Service — Span 1: accept-request"
    participant Cat as "Catalog Service — Span 2: handle-GET-books"
    participant DB as "PostgreSQL — Span 3: SELECT books"

    Browser->>Edge: GET /books
    Note over Edge: traceId=abc123, spanId=span001
    Edge->>Cat: GET /books with W3C traceparent header
    Note over Cat: traceId=abc123, spanId=span002, parentSpan=span001
    Cat->>DB: SELECT books query
    Note over DB: traceId=abc123, spanId=span003, parentSpan=span002
    DB-->>Cat: rows
    Cat-->>Edge: 200 books JSON
    Edge-->>Browser: 200 books JSON
```

All three spans share the same `traceId=abc123`, forming one **distributed trace** with a parent-child hierarchy (the waterfall view in Grafana Tempo).

### Context Propagation Formats

| Format | Status | Used by |
| :--- | :--- | :--- |
| **W3C TraceContext** — `traceparent` header | Current standard | OpenTelemetry (default), all modern frameworks |
| **B3** — `X-B3-TraceId` header | Legacy but widely supported | Zipkin, older Spring Cloud Sleuth apps |
| **Jaeger** — `uber-trace-id` | Jaeger-specific | Jaeger backend |

> [!IMPORTANT]
> All services in a distributed system must use the **same propagation format**, or traces will be fragmented into disconnected traces in the backend.

### The OpenTelemetry Java Agent — How It Works Internally

The OTel Java Agent is a single JAR attached at JVM startup via the standard `-javaagent` flag:

```bash
java -javaagent:/path/to/opentelemetry-javaagent.jar \
     -DOTEL_SERVICE_NAME=my-service \
     -DOTEL_EXPORTER_OTLP_ENDPOINT=http://tempo:4317 \
     -jar my-app.jar
```

Internally it uses the **Java Instrumentation API** (`java.lang.instrument`) to:

1. Attach a `ClassFileTransformer` to the JVM at startup.
2. Intercept class loading events and **inject bytecode** into known library classes (Spring, Netty, JDBC, R2DBC, Redis, Kafka, RabbitMQ, gRPC, etc.)
3. Create spans automatically for every intercepted operation, without source code changes.
4. Propagate trace context (W3C headers) on all outbound HTTP calls and messaging.
5. Inject `trace_id` and `span_id` into the SLF4J MDC so log correlation is automatic.

### Historical Context: From Sleuth to OTel

| Library | Status in 2025+ | Notes |
| :--- | :--- | :--- |
| **Spring Cloud Sleuth** | Deprecated (EOL) | Was the original tracing abstraction for Spring. Donated internals to Micrometer. |
| **OpenZipkin / Zipkin** | Still active, but niche | The original distributed tracing system. |
| **OpenTracing / OpenCensus** | Both deprecated | Merged into OpenTelemetry. |
| **Micrometer Tracing** | Current Spring standard | Vendor-neutral facade in Spring Boot 3+/4+ over OTel or Brave (Zipkin). |
| **OpenTelemetry Java Agent** | CNCF graduated | Recommended zero-code instrumentation. Used directly or alongside Micrometer Tracing. |

### Sampling Strategies

High-throughput services cannot trace every request at full cost. Sampling reduces storage overhead:

| Strategy | Description | Trade-off |
| :--- | :--- | :--- |
| **Always On** | Trace 100% of requests | Maximum data, high storage cost |
| **Always Off** | Trace nothing | Zero overhead, blind to all issues |
| **Trace ID Ratio** | Trace a random X% | Misses low-frequency errors |
| **Parent-based** (OTel default) | Follows parent's sampling decision | Consistent within a trace |
| **Tail-based** (via OTel Collector) | Decide after the full trace is collected | Captures all errors; requires a collector in the pipeline |

> [!TIP]
> **Recommended for production**: Use **tail-based sampling** via the OTel Collector — collect all spans, but only *store* traces that contain errors or exceed a latency SLO. This gives you 100% error visibility at a fraction of the storage cost.

---

## 7. Spring Boot Actuator: Production Management

Spring Boot Actuator (`spring-boot-starter-actuator`) provides **management and operational endpoints** for production visibility and control.

### Key Endpoints Reference

| Endpoint | Purpose | Practical Use |
| :--- | :--- | :--- |
| `/actuator/health` | Overall health + component details | Load balancer health check, monitoring alerts |
| `/actuator/health/liveness` | Internal process liveness | Kubernetes liveness probe |
| `/actuator/health/readiness` | Traffic readiness | Kubernetes readiness probe |
| `/actuator/prometheus` | Metrics in Prometheus/OpenMetrics format | Scraped by Prometheus every N seconds |
| `/actuator/metrics` | Generic metrics browser | Ad-hoc metric lookup (human-readable) |
| `/actuator/loggers` | View and **change** log levels at runtime | Debug in production without restart |
| `/actuator/info` | Custom app info (build, OS, Java, custom props) | Deployment verification, CI traceability |
| `/actuator/env` | Effective Spring Environment properties | Config debugging |
| `/actuator/configprops` | All `@ConfigurationProperties` values | Config debugging |
| `/actuator/mappings` | All registered HTTP routes | API documentation supplement |
| `/actuator/flyway` | Flyway migration history + status | DB migration monitoring and alerting |
| `/actuator/heapdump` | Download JVM heap dump `.hprof` | Memory leak diagnosis |
| `/actuator/threaddump` | Thread dump as JSON | Deadlock / thread starvation diagnosis |
| `/actuator/sessions` | List/delete active Spring Session entries | Session management (Redis Sessions) |
| `/actuator/gateway/routes` | Spring Cloud Gateway routing table | Live routing inspection |
| `/actuator/bindings` | Spring Cloud Stream binding states | Message broker debugging |

### Security Recommendation

> [!CAUTION]
> Actuator endpoints expose sensitive internal information. In production:
>
> 1. **Expose a minimal set** — only the endpoints you actively monitor.
> 2. **Protect them** — use a separate internal management port (`management.server.port=8081`) not exposed via Ingress, or require mutual TLS / HTTP Basic auth separate from the main app.
> 3. **In Kubernetes**: Block Actuator paths at the Ingress/Gateway level; allow only internal cluster traffic.

### Dynamic Log Level Change (No Restart Required)

```bash
# View current effective level
curl http://localhost:9001/actuator/loggers/io.github.resilience4j

# Temporarily enable DEBUG at runtime (persists until restart)
curl -X POST http://localhost:9001/actuator/loggers/io.github.resilience4j \
     -H 'Content-Type: application/json' \
     -d '{"configuredLevel": "DEBUG"}'

# Reset to default (inherits from root logger)
curl -X POST http://localhost:9001/actuator/loggers/io.github.resilience4j \
     -H 'Content-Type: application/json' \
     -d '{"configuredLevel": null}'
```

### Heap Dump Analysis Workflow

1. **Collect** via Actuator:

   ```bash
   curl -O http://localhost:9001/actuator/heapdump
   # Downloads a heapdump.hprof file
   ```

2. **Analyse** with a dedicated tool:
   - **Eclipse Memory Analyzer (MAT)** — Free, powerful. [eclipse.dev/mat](https://eclipse.dev/mat/). Use the "Leak Suspects" report for quick results.
   - **VisualVM** — Free, often bundled with JDKs. [visualvm.github.io](https://visualvm.github.io/)
   - **JDK Mission Control (JMC)** — Free, from Adoptium. [adoptium.net/jmc](https://adoptium.net/)
3. **Look for**: Retained heap size by class, objects not reachable by GC roots, reference chains, dominator tree.

### Exposing Build Information in `/actuator/info`

```kotlin
// build.gradle.kts — generate a build-info.properties file at build time
springBoot {
    buildInfo()   // creates META-INF/build-info.properties parsed by BuildProperties
}
```

Result from `/actuator/info`:

```json
{
  "build": { "artifact": "my-service", "version": "1.2.0", "time": "2026-10-10T09:00:00Z" },
  "java": { "version": "25", "vendor": { "name": "Eclipse Adoptium" } },
  "os": { "name": "Linux", "arch": "aarch64" }
}
```

---

## 8. OpenTelemetry — The Universal Standard

[OpenTelemetry](https://opentelemetry.io/) (OTel) is a **CNCF-graduated** project providing:

- A **vendor-neutral API & SDK** for producing telemetry data.
- An **OpenTelemetry Collector** for receiving, processing, and exporting to multiple backends simultaneously.
- **Instrumentation libraries** for 30+ languages and 100+ frameworks.
- The **OTLP protocol** as a universal telemetry wire format.

### Why OpenTelemetry Matters

Before OTel, each observability vendor (Datadog, New Relic, Jaeger, Zipkin) required different SDKs, agents, and instrumentation. OTel creates a **unified instrumentation layer**: instrument your app *once*, then send data to *any backend*:

```mermaid
flowchart LR
    APP[Spring Boot App] --> OTEL[OTel Java Agent]
    OTEL --> COL[OTel Collector optional]
    COL --> TEMPO[Grafana Tempo]
    COL --> JAEGER[Jaeger]
    COL --> DD[Datadog]
    COL --> HC[Honeycomb]
    COL --> GCP[Google Cloud Trace]
    COL --> AWS[AWS X-Ray via ADOT]
```

### Signals Covered by OpenTelemetry

| Signal | OTel Support | Spring Boot Integration |
| :--- | :--- | :--- |
| **Traces / Spans** | Core, stable | OTel Java Agent or Micrometer Tracing |
| **Metrics** | Stable | OTel Agent (set `OTEL_METRICS_EXPORTER`) or Micrometer separately |
| **Logs** | Stable (OTel 1.x+) | OTel Agent (set `OTEL_LOGS_EXPORTER`) or Fluent Bit separately |
| **Profiling** | Experimental | Emerging standard (Pyroscope, Grafana Beyla) |

### Key Agent Environment Variables

| Variable | Description | Example |
| :--- | :--- | :--- |
| `OTEL_SERVICE_NAME` | Service name shown in tracing backend | `catalog-service` |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | Collector or backend endpoint | `http://tempo:4317` |
| `OTEL_EXPORTER_OTLP_PROTOCOL` | Wire protocol | `grpc` or `http/protobuf` |
| `OTEL_TRACES_SAMPLER` | Sampling strategy | `always_on`, `traceidratio`, `parentbased_always_on` |
| `OTEL_TRACES_SAMPLER_ARG` | Sampler argument for ratio | `0.1` = sample 10% |
| `OTEL_METRICS_EXPORTER` | Override metrics exporter | `none` — let Micrometer handle Prometheus |
| `OTEL_LOGS_EXPORTER` | Override logs exporter | `none` — let Fluent Bit handle logs |
| `OTEL_PROPAGATORS` | Propagation format | `tracecontext,baggage` (W3C default) |
| `OTEL_RESOURCE_ATTRIBUTES` | Additional resource attributes | `deployment.environment=production` |

---

## 9. The Grafana Observability Stack

The Grafana Labs open-source stack provides a **complete, self-hosted observability platform**:

| Component | Role | Key Port |
| :--- | :--- | :--- |
| [**Grafana**](https://grafana.com/oss/grafana) | Visualization, querying, dashboards, alerting | `3000` |
| [**Loki**](https://grafana.com/oss/loki) | Log aggregation & storage (label-indexed, not full-text) | `3100` |
| [**Tempo**](https://grafana.com/oss/tempo) | Distributed traces backend, OTLP-native | `4317` (OTLP gRPC), `3100` (HTTP) |
| [**Prometheus**](https://prometheus.io) | Metrics pull-based aggregation & time-series DB | `9090` |
| [**Fluent Bit**](https://fluentbit.io) | Log collection, parsing, routing (CNCF graduated) | `24224` |
| [**Mimir**](https://grafana.com/oss/mimir) | Horizontally scalable long-term metrics storage | optional |
| [**Pyroscope**](https://grafana.com/oss/pyroscope) | Continuous profiling backend | optional |

### Cross-Navigation: The Killer Feature

The real power of this stack is **seamless navigation between signals** within Grafana:

```mermaid
flowchart LR
    LOGS["Loki Logs — TraceID badge"] -- click trace ID --> TRACES
    TRACES["Tempo Traces — Logs for this span"] -- jump to time window --> LOGS
    METRICS["Prometheus Metrics — Service Map"] -- via ServiceMap --> TRACES
    TRACES -- TraceMetrics exemplars --> METRICS
```

This is enabled via Grafana's datasource provisioning configuration (no code changes needed).

### Loki — Key Design Principles

Loki is intentionally **label-indexed** (not full-text indexed like Elasticsearch). This is what makes it far cheaper to run at scale:

- **Labels** (like `container_name`, `namespace`, `pod`) are indexed — use with low cardinality values only.
- **Log content** is stored but not indexed — searched via grep-like line filters at query time.
- **Cost implication**: Adding a high-cardinality label (like user ID) to every log stream can explode Loki's index and cause severe performance degradation.

### Essential LogQL Patterns

```logql
# Select a log stream by label
{container_name="catalog-service"}

# Line filters
|= "ERROR"                           # contains string
!= "actuator/health"                 # does not contain
|~ "(?i)timeout|deadline"            # regex match (case-insensitive)
!~ "debug"                           # regex not match

# Parsing
| json                               # parse JSON log body into fields
| logfmt                             # parse key=value logfmt format

# Derived labels
| label_format app=container_name    # rename a label

# Metric queries (aggregation over log streams)
rate({container_name="edge-service"} |= "ERROR" [1m])       # error rate
count_over_time({container_name="order-service"}[5m])        # total log count
```

---

## 10. 12/15-Factor Methodology & Observability

The [15-Factor App](https://15factor.net/) methodology (an evolution of Heroku's [12-Factor](https://12factor.net/)) explicitly addresses observability. Two factors are directly relevant:

### Factor 6: Logs (Treat as Event Streams)

> *"A twelve-factor app never concerns itself with routing or storage of its output stream. It should not attempt to write to or manage logfiles."*

**In practice**: Application writes to `stdout` only. The container orchestrator and log driver route logs to the aggregation system. This keeps the app stateless and the infrastructure flexible — you can switch from Loki to Elasticsearch without touching any app code.

### Factor 14: Telemetry (Observability as a Design Concern)

> *"Treat your applications as space probes and reason about what kind of telemetry you'd need to monitor and control your applications remotely."*

**In practice**: Design for remote diagnostics from day one. Think about what questions operators will need to answer in production — before you ever go to production. Adding observability as an afterthought is far more expensive than building it in from the start.

---

## 11. Pull-Based vs. Push-Based Strategies

This distinction appears in both metrics and tracing:

| | **Pull / Scrape** | **Push** |
| :--- | :--- | :--- |
| **Metrics example** | Prometheus scrapes `/actuator/prometheus` | App pushes to Prometheus Pushgateway |
| **Tracing example** | — | OTel Agent sends spans to Tempo via OTLP |
| **Advantage** | Collector controls cadence; app has no network knowledge of collector | Works for short-lived jobs; no inbound firewall rules needed on the app |
| **Disadvantage** | App must be reachable by collector; loses data from ephemeral jobs | App needs collector address configured; slightly more coupling |
| **Best for** | Long-running microservices | Batch jobs, serverless functions, CI pipelines, ephemeral tasks |

---

## 12. Further Reading & Official Resources

### Books

- **[Cloud Native Spring in Action](https://www.manning.com/books/cloud-native-spring-in-action)** — Thomas Vitale (Manning, 2023). Chapter 13 is the direct source for this document.
- **[Observability Engineering](https://www.oreilly.com/library/view/observability-engineering/9781492076551/)** — Charity Majors et al. (O'Reilly, 2022). The definitive book on modern observability.
- **[Distributed Systems Observability](https://www.oreilly.com/library/view/distributed-systems-observability/9781492033431/)** — Cindy Sridharan (O'Reilly, free PDF). Short and comprehensive.

---

### Official Documentation

#### Spring Boot & Micrometer

- [Spring Boot Actuator Reference](https://docs.spring.io/spring-boot/reference/actuator/index.html) — All endpoints, configuration, security.
- [Micrometer Docs](https://micrometer.io/docs) — Registry configuration, metric types, custom instrumentation.
- [Micrometer Tracing Reference](https://micrometer.io/docs/tracing) — Brave and OTel bridges for Spring Boot 3+.
- [Spring Boot Logging Reference](https://docs.spring.io/spring-boot/reference/features/logging.html) — Log groups, patterns, configuration.

#### OpenTelemetry

- [OpenTelemetry Official Docs](https://opentelemetry.io/docs/) — Concepts, language SDKs, getting started.
- [OTel Java Agent Configuration](https://opentelemetry.io/docs/zero-code/java/agent/configuration/) — All environment variable options, suppressing instrumentation.
- [OTel Supported Libraries for Java](https://github.com/open-telemetry/opentelemetry-java-instrumentation/blob/main/docs/supported-libraries.md) — Which libraries are auto-instrumented.
- [OTel Collector Configuration](https://opentelemetry.io/docs/collector/configuration/) — Pipelines, exporters, tail-based sampling processor.
- [OTel Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/) — Standard attribute naming (`http.method`, `db.system`, `net.peer.name`, etc.)

#### Grafana Stack

- [Grafana Explore](https://grafana.com/docs/grafana/latest/explore/) — LogQL, TraceQL, PromQL in the Explore interface.
- [Grafana Loki LogQL Reference](https://grafana.com/docs/loki/latest/query/) — All LogQL operators and pipeline stages.
- [Grafana Tempo TraceQL](https://grafana.com/docs/tempo/latest/traceql/) — Powerful trace query language (like SQL for traces).
- [Prometheus PromQL Basics](https://prometheus.io/docs/prometheus/latest/querying/basics/) — Functions, operators, recording rules.
- [Prometheus HTTP SD / Kubernetes SD](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#kubernetes_sd_config) — Auto-discovery in Kubernetes.
- [Fluent Bit Documentation](https://docs.fluentbit.io/manual/) — Inputs, parsers, filters, output plugins.

#### CNCF Standards

- [CNCF Observability Whitepaper](https://github.com/cncf/tag-observability/blob/main/whitepaper.md) — Comprehensive overview from the CNCF TAG.
- [OpenMetrics Specification](https://openmetrics.io/) — The standardised evolution of Prometheus exposition format.
- [W3C TraceContext Specification](https://www.w3.org/TR/trace-context/) — The `traceparent` / `tracestate` HTTP header standard.

---

### Concepts Worth Exploring Further

| Concept | Short Description | Resource |
| :--- | :--- | :--- |
| **SLOs & Error Budgets** | Define reliability targets as measurable Service Level Objectives; use error budgets to balance reliability and feature velocity | [Google SRE Book — SLOs](https://sre.google/sre-book/service-level-objectives/) |
| **RED Method** | For microservices: Rate, Errors, Duration — the three key metrics to watch per service | [Tom Wilkie's RED Method](https://grafana.com/blog/2018/08/02/the-red-method-how-to-instrument-your-services/) |
| **USE Method** | For resources (CPU, memory, I/O): Utilization, Saturation, Errors | [Brendan Gregg's USE Method](https://www.brendangregg.com/usemethod.html) |
| **OTel Collector** | Acts as a local agent or gateway: receives, batches, filters, and routes telemetry to multiple backends simultaneously | [OTel Collector docs](https://opentelemetry.io/docs/collector/) |
| **Tail-Based Sampling** | Route all spans through a collector; retain only traces with errors or that exceed latency thresholds — 100% error visibility at a fraction of storage cost | [OTel Tail Sampling Processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/tailsamplingprocessor) |
| **TraceQL** | Grafana Tempo's query language for searching traces by service, span attributes, duration, and status (analogous to PromQL for metrics) | [Tempo TraceQL](https://grafana.com/docs/tempo/latest/traceql/) |
| **Exemplars** | Links embedded in a Prometheus metric sample that point directly to the related distributed trace — bridges metrics and traces | [Grafana Exemplars Guide](https://grafana.com/docs/grafana/latest/fundamentals/exemplars/) |
| **Continuous Profiling** | Always-on, low-overhead sampling of CPU and memory allocation in production — the "fourth pillar" | [Grafana Pyroscope](https://grafana.com/docs/pyroscope/latest/) |
| **eBPF Observability** | Zero-instrumentation observability using Linux kernel eBPF — no agent JAR or code changes needed | [Grafana Beyla](https://grafana.com/docs/beyla/latest/), [Pixie](https://pixielabs.ai/) |
| **Spring Observability** | Initiative to make Spring libraries natively observable via Micrometer instrumentation (spans, metrics) as a first-class concern | [Spring Observability blog post](https://spring.io/blog/2022/10/12/observability-with-spring-boot-3) |

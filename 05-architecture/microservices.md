# Microservices

## What is microservice architecture, and how does it differ from a monolith?

- `Microservice architecture` structures an application as a set of small, independently deployable services, each owning a specific business capability and its own data. Services communicate over the network (HTTP/REST, gRPC, or messaging).
- A `monolith` packages all functionality into one deployable unit sharing one codebase and usually one database.

**Pros:**

- independent deployment (you can release the payment service without redeploying orders).
- independent scaling (scale only the hot service).
- technology freedom per service.
- fault isolation (i.e. No single point of failure).

**Cons:**

- operational complexity.
- network latency.
- distributed failures.
- data consistency challenges.
- need for strong observability and automation.

### What is a distributed monolith?

Services that are split physically but tightly coupled: they must be **_deployed together, share a database, or call each other synchronously in long chains_**. You get all the costs and none of the benefits.

### When would you NOT choose microservices?

- Product is small or the domain is simple.
- When the domain boundaries are unclear.
- When strong transactional consistency is essential.
- When latency and reliability are critical.
- When most services need to scale together.

### How would you migrate a monolith to microservices?

Use the `Strangler Fig pattern`:

- put a facade/gateway in front (It decides where a request should go: to the existing monolith or to a newly extracted microservice.).
- extract one bounded context at a time.
- route traffic to the new service.
- retire the old code gradually.

---

## How do you decide service boundaries?

Define microservice boundaries around `business capabilities` and `business rules`, not around technical layers or database tables.

---

## How do microservices communicate?

Microservices can communicate with each other as `Synchronous communication — HTTP/REST or gRPC` or `Asynchronous communication — messaging and events`.

- `Example: Order Service → Payment Service → Payment result`.
- `Example: Order Service → Message Broker → Notification Service`.

`Synchronous communication` (REST, gRPC) is request/response: the caller waits. It’s simple and fits queries where the user needs an immediate answer, like fetching product details. The downside is temporal coupling: if the downstream service is slow or down, the caller suffers, and long call chains multiply latency and failure probability.

`Asynchronous communication` (Kafka, RabbitMQ, SQS) uses messages or events. The producer doesn’t wait, which improves resilience and decoupling. It suits workflows like “order placed → send email, update inventory, notify analytics.” The trade-off is eventual consistency, harder debugging, and the need to handle duplicates and ordering.

### When would you use synchronous vs. asynchronous communication?

**Synchronous:**

- for reads and user-facing queries.
- authentication, Fetching data, Immediate business decisions, Simple request-response APIs.

**Asynchronous:**

- for state changes that fan out to other services.
- Notifications, Background processing, Event-driven workflows, Traffic spikes, Long-running tasks, Resilience.

### REST vs. gRPC: when would you pick gRPC?

- `REST` is usually the better default for `public-facing APIs`.
- while `gRPC` is often a better choice for `high-performance communication between internal microservices`.

### What’s the difference between a message queue and an event stream?

- `Queues` (RabbitMQ, SQS) deliver each message to one consumer and remove it.
- `Streams` (Kafka) retain an ordered log that multiple consumer groups can read and replay.

---

## How do you handle duplicate messages?

- Make consumers idempotent, e.g., store processed message IDs or use upserts so reprocessing has no side effects.

---

## How do you handle data management in microservices?

- Database per service allows each service to choose the right storage.
- Each service should own its data and expose it only through its API.

---

## Why “database per service”?

- A shared database creates hidden coupling: one team’s schema change can break another service, and services can’t be deployed or scaled independently.

---

## How do you query data that spans multiple services?

- API Composition (an aggregator calls several services and merges results)
- or CQRS with a read-optimized view built from events.

---

## How do you maintain data consistency across services without distributed transactions?

Use the `Saga pattern`: a business transaction is broken into a sequence of local transactions, each in one service. If a step fails, compensating transactions undo previous steps (e.g., refund payment if inventory reservation fails).

- If something fails, previously completed transactions are compensated using `compensating transactions`.

There are two ways to implement Saga:

- `Choreography`: Services communicate through events without a central coordinator.
- `Orchestration`: A central Saga orchestrator controls the workflow and tells each service what to do.

---

## What happens if a compensating transaction fails?

**_Retry with backoff;_** it must be idempotent. If retries are exhausted, **_move it to a dead-letter queue and alert for manual intervention_**.

---

## What is eventual consistency, and how do you explain it to a product owner?

Data across services will become consistent after a short delay. The UI should reflect that, e.g., showing “Order processing” instead of “Confirmed” immediately.

---

## What is an API Gateway and why do we need it?

An API Gateway is a **_single entry point for clients_**. It routes requests to the right service and handles cross-cutting concerns: authentication, rate limiting, SSL termination, request/response transformation, caching, and logging.

---

## What is the Backend for Frontend (BFF) pattern?

Separate gateways tailored for each client type (mobile, web, partners), so each gets an API shaped for its needs without bloating a single gateway.

---

## Isn’t the gateway a single point of failure?

- Yes! That's a valid concern, if it is deployed as a single instance without redundancy.
- Solution: Multiple API Gateway instances
  - Deploy multiple gateway instances behind a Load Balancer.

---

## How do you make microservices resilient to failures?

We make services resilient to failures by designing them to **_detect failures, isolate failures, recover automatically, and continue providing functionality wherever possible_**.

Key patterns:

- `Timeouts`: never wait indefinitely on a remote call.
- `Retries with exponential backoff and jitter`: for transient failures only, and only on idempotent operations.
- `Circuit Breaker`: after repeated failures, stop calling the failing service for a period and fail fast or return a fallback, giving it time to recover. States are Closed, Open, and Half-Open.
- `Bulkhead`: isolate resources (thread pools, connection pools) per dependency so one slow service can’t exhaust everything.
- `Fallbacks`: return cached data or a default response.
- `Rate limiting`: protect services from overload.

---

## How do services find each other? Explain service discovery and load balancing.

In dynamic environments, service instances scale up and down and change IPs, so hardcoded addresses don’t work. `Service discovery` maintains a registry of available instances.

### Service discovery

- Service Discovery is a mechanism through which microservices dynamically find the network locations of other services.
- Instead of knowing individual IP addresses, services communicate using logical service names.
  - `http://PAYMENT-SERVICE/payment`

1. Client-Side Service Discovery
   - In client-side discovery, the calling service is responsible for finding an available instance.
2. Server-Side Service Discovery
   - Here, the calling service doesn't select the destination instance itself.
   - Instead, it sends requests to a load balancer, and the load balancer identifies an available service instance.

### Load Balancing

Now that Order Service knows the available Payment Service instances, which one should receive the request?

This is where Load Balancing comes in.

- Load Balancing distributes incoming requests across multiple instances of a service.
- `Algorithms`: Round Robin, Weighted Round Robin, Random, Least Connections, Least Response Time.

### Liveness vs. readiness probes?

Liveness checks if the app is alive (restart if not). Readiness checks if it can take traffic.

---

## How do you monitor and debug a request flowing through multiple services?

Above is achieved by:

- `Centralized logging`: all services ship structured logs (JSON) to one place (Loki, CloudWatch).
- `Metrics`: latency, error rates, throughput, saturation, collected with Prometheus and visualized in Grafana. The RED method (Rate, Errors, Duration) works well for services.
- `Distributed tracing`: a `trace ID (correlation ID)` is generated at the entry point and propagated through every call and message. Tools like Jaeger, or OpenTelemetry show the full request path and where time was spent.

### A user reports an API is slow. How do you investigate?

Find the `trace` for that request, identify the **_slowest span_**, check that **_service’s metrics (CPU, DB latency, error spikes)_**, then drill into its logs using the **_trace ID_**.

### What is OpenTelemetry?

- OpenTelemetry (OTel) is an open-source observability framework that helps you generate, collect, and export telemetry data (traces, metrics, and logs) from distributed applications such as microservices.

---

## How do you handle security, deployment, and versioning in microservices?

- `Security`: Authenticate users at the gateway using OAuth2/OpenID Connect, typically issuing a JWT that’s passed to downstream services, which validate it and check scopes/roles. For service-to-service trust, use mTLS (often via a service mesh) or client-credentials tokens. Store secrets in a vault (HashiCorp Vault, AWS Secrets Manager), never in code.
- `Deployment`: Each service has its own CI/CD pipeline and is packaged as a container, usually orchestrated by Kubernetes. Safe release strategies include rolling updates, blue-green deployments (switch traffic between two environments), and canary releases (send a small percentage of traffic to the new version first).
- `Versioning`: Prefer backward-compatible changes (adding optional fields, never removing or renaming). When breaking changes are unavoidable, version the API (`/v1`, `/v2` or headers) and run both versions until consumers migrate.

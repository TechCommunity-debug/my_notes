# Event-Driven Architecture

## What is event-driven architecture?

In EDA, services communicate by **_producing and consuming events_**, which are facts about something that happened, such as `OrderPlaced`.

- Generally producer doesn’t know who consumes the event. This gives `loose coupling`, `independent scaling`, and `resilience`: if a consumer is down, events wait in the broker instead of the whole call chain failing.

---

## When would you choose EDA over synchronous request/response?

Choose EDA when:

- Multiple downstream (consumers) services react to the same event, such as notifications, analytics, and inventory.
- `Asynchronous processing`: Long-running tasks don't have to block the original request.
- `Loose coupling`: Producers don't need to know all the consumers.
- `Independent scaling`: Each consumer can scale according to its workload.
- `Resilience`: A durable broker can retain events while consumers are temporarily unavailable.

Prefer `synchronous calls` when the caller needs an immediate answer, such as validating a payment before showing a confirmation, or when the flow is simple and strong consistency matters.

### What new problems does EDA introduce?

- Look for eventual consistency.
- Harder debugging and tracing.
- Duplicate and out-of-order messages.
- Schema evolution (Schema evolution means changing the structure or format of an event over time while ensuring existing producers and consumers continue to work correctly).

### What is the difference between an Event and a Command?

**Event:**

- An `event` is notification of something that happened.
- An event announces something that has already happened.
- Can have multiple interested consumers.

**Command:**

- A `command` is a request to perform an action.
- A command is useful when you want a specific component to perform an action.
- Usually has a specific handler or target.

### What are the three styles of event usage?

1. `Event notification` is a thin event where consumers call back for details.
2. `Event-carried state transfer` is a fat event with all the needed data, so consumers don’t call back.
3. `Event sourcing` we store the history of what happened, and we can rebuild the current state by replaying that history. The event store keeps the sequence of events.

---

## Explain at-most-once, at-least-once, and exactly-once delivery. Which do you design for?

`At-most-once`:

- Deliver a message zero or one time.
- The consumer acknowledges `before processing`.
- Messages can be lost but are never duplicated.

`At-least-once`:

- Keep retrying until delivery is acknowledged.
- The consumer acknowledges `after processing`.
- Nothing is lost, but a crash between processing and acknowledging causes redelivery, which creates duplicates.

`Exactly-once`:

- Ensure the intended effect happens once.
- No lost or duplicate effects within the guarantee's defined scope.
- An order is created once despite repeated requests.

(Idempotency means that doing the same operation once or many times gives the same result. Repeating it has no extra effect after the first time.)

### A service saves an order to its database and then publishes an `OrderCreated` event. What can go wrong, and how do you fix it?

This is the dual-write problem. The DB commit and the publish to the broker are not atomic. If the DB commit succeeds and the publish fails, or the service crashes between the two, downstream systems never learn about the order. If you publish first and the DB write fails, consumers act on an order that doesn’t exist.

The standard fix is the transactional outbox pattern. In the same local transaction, write the order and a row to an outbox table. A separate relay process reads the outbox and publishes to the broker, then marks rows as sent.

### How do you handle a business transaction that spans multiple services, such as order, payment, and inventory?

Use the Saga pattern: a sequence of local transactions, where each step publishes an event or triggers the next step. If a step fails, compensating transactions undo previous steps. For example, if inventory reservation fails, refund the payment and cancel the order.

There are two styles:

- `Choreography`: Each service listens to events and reacts. There is no central coordinator. It is simple for 2–3 steps, but the overall flow becomes hard to see and debug as it grows.
- `Orchestration`: A central orchestrator, such as a dedicated service, Temporal, or Camunda, tells each service what to do and tracks state. It is easier to understand, monitor, and change, but the orchestrator is an extra component.

---

## A consumer keeps failing on one specific message. How do you handle it?

Answer: That is a poison message. Without handling, it blocks the partition, because Kafka consumers process in order, or it loops forever in a queue. A good strategy:

- Classify errors. Transient errors such as timeouts get retries with exponential backoff and jitter. Permanent errors such as validation failures or deserialization errors should not be retried.
- After the maximum retries, or immediately for permanent errors, send the message to a Dead Letter Queue (DLQ) with metadata: the error, stack trace, original topic and offset, and attempt count.
- Monitor and alert on DLQ size, and build tooling to inspect, fix, and replay messages.

### How do you evolve an event schema without breaking consumers?

Events are a public contract, and producers and consumers deploy independently, so changes have to be compatible. Use a schema registry (Confluent, Apicurio) with Avro or Protobuf, and enforce compatibility rules:

- Backward compatible: New consumers can read old events. Example: adding an optional field with a default.
- Forward compatible: Old consumers can read new events and ignore unknown fields.

---

## Explain Event Sourcing and CQRS. Do they always go together?

`Event Sourcing` stores state as an append-only sequence of events (`AccountOpened`, `MoneyDeposited`, `MoneyWithdrawn`) instead of just the current state. Current state is rebuilt by replaying events. This gives a full audit trail, the ability to see state at any point in time, and the ability to build new projections later.

`CQRS (Command Query Responsibility Segregation)` separates the write model (commands) from the read model (queries), with each optimized independently. For example, writes go to a normalized store, and reads come from denormalized views in Elasticsearch or Redis that are updated by events.

They are often used together, because event sourcing makes queries hard, so you need projections. However, each can be used alone. CQRS without event sourcing is common.

---

## `Message Broker` in EDA

- A message broker is `middleware` that **_receives messages from producers, routes or stores them, and delivers them to consumers_**.
- In Event-Driven Architecture, a message broker allows services to **_communicate asynchronously without needing to call each other directly_**.

Examples:

- Apache Kafka
- RabbitMQ
- Amazon SQS.

---

## How do you debug and monitor an event-driven system where one request flows through five services asynchronously?

Asynchronous flows lose the natural call stack, so you have to build observability in deliberately:

- `Correlation IDs and distributed tracing`: Generate a trace or correlation ID at the entry point and propagate it in event headers. OpenTelemetry supports context propagation through Kafka headers, so tools like Jaeger, Zipkin, or Tempo show the whole flow.
- `Structured logging`: Include the correlation ID, event ID, event type, and partition and offset in every log line.
- `Metrics`: Track consumer lag, processing time, error rate, DLQ size, and throughput per topic, with alerts on lag and DLQ growth.
- `Event metadata standards`: Every event should carry eventId, eventType, timestamp, source, correlationId, and schemaVersion. CloudEvents is a common standard for this.

### A customer says their order is stuck. Walk me through how you’d investigate.

- Look for a structured approach: find the correlation ID, trace across services, check which consumer last processed it, then check lag, DLQ, and error logs for that service.

### How do you test event-driven flows?

- Unit tests for handlers, integration tests with Testcontainers running real Kafka, contract tests for event schemas (Pact supports message contracts), and end-to-end tests that assert on eventual outcomes with timeouts.

---

## Message ordering in EDA

- Message ordering refers to the sequence in which events or messages are produced, delivered, and processed by consumers.
- It matters because events often depend on one another, and processing them in the wrong order can lead to incorrect application state.

| Type                     | Meaning                                                         | Example                                                    |
| ------------------------ | --------------------------------------------------------------- | ---------------------------------------------------------- |
| No ordering guarantee    | Messages may arrive or be processed in any order.               | Events handled by multiple independent consumers.          |
| FIFO ordering            | First In, First Out, within the scope guaranteed by the broker. | A queue processes A, B, then C.                            |
| Partition-level ordering | Messages are ordered within a particular partition or stream.   | Kafka preserves order within one partition.                |
| Global ordering          | All messages are processed in one consistent sequence.          | A single ordered event stream. This can limit scalability. |
| Causal ordering          | An event is processed after events it logically depends on.     | `OrderCreated` before `OrderShipped`.                      |

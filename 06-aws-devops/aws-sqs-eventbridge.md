# AWS SQS & EventBridge

Imagine an e-commerce app. When a customer places an order, several things must happen: charge the card, send an email, update inventory, notify the warehouse.

If the Order service calls each of these directly, one after another, you get two problems. If the email service is down, the whole order fails. And every time you add a new step, you have to change the Order service’s code. This is called tight coupling. SQS and EventBridge both fix it, in different ways.

---

## SQS (Simple Queue Service), the waiting line

SQS is a queue: a line where messages wait until someone processes them. Think of the token system at a bank. You take a token and sit down; a teller calls you when they’re free. You don’t stand at the counter blocking everyone.

**How it works:**

1. A producer (e.g. the Order service) sends a message to the queue: “Order #123 placed.”
2. The message sits in the queue safely, even if nobody is ready to read it yet.
3. A consumer/worker (e.g. the Email service) pulls the message, processes it, then deletes it.
4. If the consumer/worker crashes before deleting, the message becomes visible again after a timeout (the visibility timeout) and gets retried.

**Key ideas to remember:**

- `One message → one consumer/worker`. Once a worker processes a message, it’s gone. SQS is for “this job needs to be done once.”
- `Buffering`. If 10,000 orders arrive in a minute, the queue holds them and your workers process at their own pace. Nothing is lost.
- `Two types`. `Standard queues` are fast with near-unlimited throughput but may occasionally deliver a message twice or out of order. `FIFO` queues guarantee exact order and exactly-once processing but have lower throughput.
- `Dead Letter Queue (DLQ)`. **_If a message fails repeatedly, it’s moved to a separate queue so you can inspect it instead of retrying forever._**

`Throughput`: In Amazon SQS, throughput means how many messages a queue can send, receive, or process per second.

---

## EventBridge, the smart router

`EventBridge` is an `event bus (i.e. bus for events)`: a central post office that receives events and routes copies to everyone who’s interested, based on rules.

Think of a newspaper. The publisher doesn’t know who reads it; subscribers pick the sections they care about.

**How it works:**

1. A source publishes an event (a JSON message) to an event bus: `{"type": "OrderPlaced", "amount": 5000, "country": "IN"}`.
2. Rules on the bus check each event against a pattern, such as “all OrderPlaced events” or “only orders over ₹10,000”.
3. Each matching rule sends the event to one or more targets: a Lambda function, an SQS queue, Step Functions, another API, etc.

**Key ideas to remember:**

- `One event → many targets`. The same event can go to email, analytics, and fraud check simultaneously (this is called fan-out).
- `Content-based filtering`. Rules can route based on what’s inside the event.
- `Producers don’t know consumers`. Want a new service to react to orders? Just add a rule. The Order service code never changes.
- `Built-in AWS events`. Many AWS services (EC2, S3, CodePipeline) automatically publish events to EventBridge, so you can react to “an EC2 instance stopped” without writing a publisher.
- `Scheduler`. EventBridge can also trigger things on a schedule, like a cron job.

---

## How they (SQS & EventBridge) work together

This is where the order of learning pays off. A very common real-world pattern is:

`Order service → EventBridge → (rules) → SQS queues → worker services`

**_EventBridge decides who should get the event. SQS then gives each receiver a safe buffer, so if the Email service is slow or down, its messages wait in its own queue without affecting anyone else._**

### Flow

1. Order service (producer) creates event in EventBridge.
2. EventBridge decides who should get the event (via rules configured in it).
3. After deciding it adds the message to the SQS.
4. Then worker/consumer polls the message from SQS.
5. After processing worker deletes the message from SQS.

![SQS and EventBridge flow](../assets/aws-sqs-eventbridge.png)

### A service sends message to EventBridge and EB sends that to SQS and worker consumes the message. Then what is the use of EventBridge? Can producer not send message directly to SQS?

Yes, a producer can send messages directly to SQS. We don't always need EventBridge.

However, EventBridge is useful when we want to decouple the producer from multiple consumers.

With direct SQS, the producer needs to know which queues to send messages to. If we introduce new consumers, the producer may need code changes.

With EventBridge, the producer publishes an event to the event bus. EventBridge uses rules to decide which consumers should receive that event and routes it to their respective SQS queues.

**This provides:**

- `Loose coupling`: Producer doesn't need to know about consumers.
- `Event routing`: Different events can go to different destinations.
- `Filtering`: Consumers receive only the events they are interested in.
- `Scalability`: New consumers can be added by configuring new rules without changing the producer.
- `Reliability`: SQS buffers messages if a consumer is temporarily unavailable.

**In short:**

- `SQS` is used for message queuing and asynchronous processing.
- `EventBridge` is used for event routing and communication between services.
- `EventBridge + SQS` provides flexible event routing along with reliable message processing.

**One-line interview answer:** EventBridge decides where an event should go, while SQS ensures the message waits safely until a consumer is ready to process it.

---

## DLQ (Dead Letter Queue)

A DLQ (Dead Letter Queue) is just a normal SQS queue that you designate as the “failure bin” for another queue. It catches messages that keep failing so they don’t block or loop forever in your main queue.

`ReceiveCount`. SQS tracks how many times each message has been received by a consumer. Every time a consumer pulls the message, this counter goes up by 1.

`Visibility timeout`. When a consumer receives a message, SQS doesn’t delete it. It just hides it for a set time (say 30 seconds). If the consumer finishes successfully, it deletes the message. If the consumer crashes, throws an error, or simply doesn’t delete it in time, the message becomes visible again and can be received again.

`Redrive policy`. This is the setting on your main queue that connects it to the DLQ. It has two parts:

- `deadLetterTargetArn`: which queue is the DLQ
- `maxReceiveCount`: how many receives are allowed before giving up (e.g. 3)

### Step-by-step: how a message ends up in the DLQ

Say `maxReceiveCount = 3` and `visibility timeout = 30 seconds`. A message “Order #123” has bad data that makes your code crash every time.

- `Attempt 1`. Consumer receives the message. ReceiveCount = 1. Code crashes, message isn’t deleted.
- `After 30 seconds`, the message reappears in the main queue.
- `Attempt 2`. Consumer receives it again. ReceiveCount = 2. Crashes again.
- `After 30 seconds`, it reappears.
- `Attempt 3`. Received again. ReceiveCount = 3. Crashes again.
- `After 30 seconds`, it would reappear, but now ReceiveCount has reached maxReceiveCount. The next time SQS would hand it out, SQS moves it to the DLQ instead.

Two important points here. First, your code never “sends” anything to the DLQ. SQS moves the message automatically based on the receive count. Your code’s only job is to not delete a message it failed to process. Second, a “failure” from SQS’s point of view simply means “received but not deleted before the visibility timeout ended.” SQS doesn’t know about your exceptions; it only sees that the message wasn’t deleted.

---

## When to use which

`Choose SQS` when you have tasks that need to be done once, by one worker: sending emails, resizing images, processing orders in the background, smoothing out traffic spikes. This is the default choice for simple decoupling.

`Choose EventBridge` when something happens and several services need to react, especially with filtering (“only orders above ₹10,000”), when reacting to AWS service events, or when you want scheduled triggers. Good for event-driven microservices at moderate volume.

`Choose Kafka` when you have:

- Very high, continuous volume, like clickstreams, IoT sensor data, logs, or financial ticks.
- A need to replay history, e.g. rebuild a database or re-run analytics after fixing a bug.
- Many independent teams consuming the same data stream.
- Real-time stream processing (aggregations, windows, joins) with tools like Kafka Streams or Apache Flink.
- An existing Kafka setup, or a need to stay portable across clouds.

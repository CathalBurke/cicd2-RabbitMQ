# Lab 7 – RabbitMQ Part 1

FastAPI producer publishes orders to RabbitMQ orders_queue; a separate Python worker app/worker.py consumes, processes and ACKs them.

## Observations

**1. What is the difference between a producer, a queue and a consumer?**

The producer is the application that creates and sends messages – in this lab, the FastAPI orders endpoint. The queue lives inside the RabbitMQ broker and stores messages until they are taken. The consumer is a separate program that receives messages from the queue, processes them and sends an ACK back. The producer and consumer never talk directly; RabbitMQ sits between them.

**2. When the worker was stopped, why did the Ready count increase?**

With no consumer connected, RabbitMQ had nowhere to deliver messages, so each new order stayed in the queue with status Ready. After sending 3 orders with no worker running, orders_queue showed Ready = 3, Unacked = 0, Consumers = 0. The messages waited until a worker connected.

**3. What changed in RabbitMQ Management while the worker was processing a message?**

Consumers went from 0 to 1. One message moved from Ready to Unacknowledged, so during the first 12-second delay the queue showed Ready = [2], Unacked = [1]. When the worker finished and ACKed, that message was removed and the next one was delivered. After all three orders finished, the queue showed Ready = 0, Unacked = 0.

**4. What does HTTP 202 Accepted tell the client, and what does it not guarantee?**

It tells the client the request was valid and the order was accepted and queued for later processing. It does not guarantee the order has been processed, or that processing will succeed – that happens later in the worker, and the API doesn't know the outcome.

**5. Why is await useful when a FastAPI endpoint communicates with RabbitMQ?**

Connecting to RabbitMQ and publishing are network operations that take time. With await, the endpoint pauses while waiting without blocking the event loop, so FastAPI can handle other requests in the meantime. One slow network call doesn't hold everyone else up.

**6. What changed when you set prefetch_count=2? Did the worker actually process two orders at the same time?**

With 4 orders queued and prefetch set to 2, the queue showed Ready = 2, Unacked = 2, Total = 4 – RabbitMQ delivered a second message before the first was ACKed. The worker did not process two orders at the same time: the terminal still showed one order received, 12 seconds, processed, then the next. Prefetch only controls how many messages can be delivered without an ACK; the async for loop still handles them one at a time.

**7. With two consumers using prefetch_count=1, what did the Consumers and Unacknowledged counts show?**

Consumers = 2, because both worker processes were subscribed to orders_queue. After sending 6 orders, Unacked reached [2] – each worker held at most one unacknowledged message at a time. Worker A processed [3] orders and Worker B processed [3]. Each order went to only one worker, not both.

**8. What happened when one worker stopped before acknowledging an order? Why can the same message be delivered twice?**

When I pressed Ctrl+C on Worker A during the 12-second delay, Consumers dropped from 2 to 1 and order 401 was redelivered to Worker B, which printed the same order ID. RabbitMQ never received an ACK for it, so it requeued the message when Worker A's connection closed. The same message can be delivered twice because RabbitMQ only tracks delivery and acknowledgement, not whether the work was actually done – Worker A may have partly processed it. Consumers should therefore be idempotent, so processing a message twice causes no harm.

**9. In your own words, what does an event loop do while an async function is awaiting a network operation?**

The event loop is the scheduler for async code. When a function hits await on a network operation, the loop pauses that function and runs other ready tasks, such as other requests. When the network reply arrives, it resumes the paused function where it left off. It's concurrency while waiting, not parallel CPU processing.

## Extension – delivery_method

Added `delivery_method: str` to `OrderRequest` and printed it in the worker. With the worker stopped, I sent 2 orders and the queue showed Ready = 2. After restarting the worker, it printed:
    Processed: 2 x Phone (delivery)
    Processed: 1 x Laptop (collection)


---

# Lab 8 – Fanout and Topic Routing

### Fanout queues (one publish → Ready = 1 in both)
![Fanout queues](docs/fanout-queues.png)

### Topic bindings
![Topic bindings](docs/topic-bindings.png)

### Topic routing predictions

| Routing key | order.* | payment.# |
|---|---|---|
| order.created | Yes | No |
| order.cancelled | Yes | No |
| payment.success | No | Yes |
| payment.failed.card | No | Yes |
| order.created.online | No | No |
| payment | No | Yes |

Result: lab8.orders Ready = 2, lab8.payments Ready = 3. `order.created.online` matched neither binding and was dropped.

### Audit subscriber
lab8.audit (bound with `order.#` and `payment.#`) received all 3 test messages, Ready = 3. It received `order.created.online`, which lab8.orders did not, because `order.#` matches any number of words after `order.` while `order.*` matches exactly one. The Orders and Payments listeners still got their own copies, so the audit queue did not take messages away from them.

## Questions

**1. What is the difference between two consumers sharing one queue and two subscriber queues bound to a fanout exchange?**

Two consumers on one queue compete, so each message goes to only one of them (Lab 7). With fanout, each bound queue gets its own copy of every message, so lab8.notify and lab8.analytics both received every OrderCreated event.

**2. When Analytics was stopped, what happened to its Ready count and to Notification processing?**

lab8.analytics Ready went up to 1 because its copy of order 203 waited in its queue, while Notification kept processing normally. When Analytics restarted, it received 203 straight away and Ready went back to 0.

**3. What is the difference between order.* and order.#? Give an example that matches one but not the other.**

`*` matches exactly one word and `#` matches zero or more words. `order.created.online` matches `order.#` but not `order.*`.

**4. Why did the event_listener.py program work for different queues without new Python code?**

The queue name is passed as a command-line argument, and the routing is decided by the exchange bindings configured in RabbitMQ, not by the Python code. The same listener just consumes whatever queue it is pointed at.

**5. What is a poison message, and why does dead lettering require a configured route?**

A poison message keeps failing every time it is processed (e.g. malformed JSON), so retrying it forever blocks the queue. RabbitMQ doesn't know a message is bad: the consumer must reject it without requeue, and a dead-letter exchange must be configured on the queue, otherwise the rejected message is simply discarded.
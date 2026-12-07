# cicd2-rabbitmq

# Lab 7 – RabbitMQ Part 1

FastAPI producer publishes orders to RabbitMQ (`orders_queue`); a separate Python worker consumes and ACKs them.

## Observations

**1. What is the difference between a producer, a queue and a consumer?**

**2. When the worker was stopped, why did the Ready count increase?**

**3. What changed in RabbitMQ Management while the worker was processing a message?**

**4. What does HTTP 202 Accepted tell the client, and what does it not guarantee?**

**5. Why is await useful when a FastAPI endpoint communicates with RabbitMQ?**

**6. What changed when you set prefetch_count=2? Did the worker actually process two orders at the same time?**

**7. With two consumers using prefetch_count=1, what did the Consumers and Unacknowledged counts show?**

**8. What happened when one worker stopped before acknowledging an order? Why can the same message be delivered twice?**

**9. In your own words, what does an event loop do while an async function is awaiting a network operation?**
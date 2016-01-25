RestBus uses high performance techniques to achieve high throughput.
- RestBus pools AMQP channels.
- RestBus uses RabbitMQ's direct reply to feature on RabbitMQ servers that support it.

For best results, use one RestBus client per service throughout your application. *(One RestBus client will be able to message multiple services in the near future, but it's not currently supported.)*
RestBus clients are thread-safe and so can be used silmultaneously in different threads.

[Link and graphic to performance.]

Want even faster throughput:

Batch  
NoAck  
Skip serialization

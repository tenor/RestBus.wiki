RestBus is:

### Service Oriented

Not in the <a href="https://en.wikipedia.org/wiki/Service-oriented_architecture" target="_blank">SOA</a> sense (although that is encouraged), but in the sense that you _focus completely_ on developing and using your service endpoints, in your favorite web framework.  
You don't waste time configuring your message broker or orchestrating a messaging platform.

Some benefits of having service endpoints in a web framework are:
* You can easily adhere to web service architectural styles such as <a href="https://en.wikipedia.org/wiki/Representational_state_transfer" target="_blank">REST</a>.
* You can still consume your endpoints over HTTP or you can turn off the HTTP interface if you desire.
* You don't need to re-invent service constructs that already exist in HTTP, such as HTTP headers or verbs.
* You can plug in the bells and whistles provided by the web framework such as authentication, view engines, session, middleware, routing etc.  

### Easy to Use

RestBus aims to make <a href="https://en.wikipedia.org/wiki/Message-oriented_middleware" target="_blank">Message Oriented Middleware</a> ridiculously easy to use in the most common scenarios.  
If you can develop web applications with Web API, ServiceStack or ASP.Net Core and you are comfortable with <a href="https://msdn.microsoft.com/en-us/library/system.net.http.httpclient(v=vs.118).aspx" target="_blank">.Net's HttpClient</a>, then you can call your endpoints over RabbitMQ.

Your RabbitMQ installation does not need any configuration. RestBus will automatically create queues and exchanges as needed. 

### Unobtrusive

You know your service requirements and environment better than anyone else, so RestBus does not dictate how it should be used. There are no mandatory interfaces or serialization formats to follow. In fact serialization is completely optional.  
Unlike most other messaging libraries, RestBus is not even interested in the datatype of your messages.
You can send strings or binary objects to your service endpoint and RestBus is happy to transport them.

RestBus aims to be more like a library and less like a framework and is primarily concerned with providing a resilient, high performance, messaging layer. There are no higher level features like encryption, <a href="https://en.wikipedia.org/wiki/Long-running_transaction" target="_blank">sagas</a> or scheduling.  
You can certainly build those features to meet your needs.

### High Performance

The convenience of calling your service endpoints over a messaging layer should not require that performance is sacrificed.  
RestBus uses a variety of high performance techniques and [compares very favorably among other messaging libraries](../../RestBus.Benchmarks).

### Messaging Ecosystem

A long term goal of RestBus is to foster a service oriented, messaging ecosystem, where you don't worry about what message broker to use.  

As an example, once Azure Service Bus is implemented (on the [Roadmap](roadmap)), then you can switch your ASP.Net 5, Web API or ServiceStack service calls from RabbitMQ to Azure Service Bus and back, with relative ease and without modifying your services.

Similarly, once <a href="http://nancyfx.org/" target="_blank">Nancy framework</a> is supported (also on the [Roadmap](roadmap)), you'll be able to call it from any supported broker.
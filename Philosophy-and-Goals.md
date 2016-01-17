RestBus is:

### Service Oriented

Not in the <a href="https://en.wikipedia.org/wiki/Service-oriented_architecture" target="_blank">SOA</a> sense (although that is encouraged), but in the sense that you _focus_ on developing and using your service endpoints, in your favorite web framework.  
You don't waste time configuring your message broker or orchestrating a messaging platform.

Some benefits of having service endpoints in a web framework are:
* You can easily adhere to web service architectural styles such as <a href="https://en.wikipedia.org/wiki/Representational_state_transfer" target="_blank">REST</a>.
* You can still consume your endpoints over HTTP or you can turn off the HTTP interface if you desire.
* You don't need to re-invent service constructs that already exist in HTTP, such as HTTP headers or verbs.
* You can plug in the bells and whistles provided by the web framework such as authentication, razor views, session, middleware, routing etc.  

### Easy to Use

RestBus aims to make <a href="https://en.wikipedia.org/wiki/Message-oriented_middleware" target="_blank">Message Oriented Middleware</a> extremely easy to use in the most common scenarios.  
If you can develop web applications with Web API, ServiceStack or ASP.Net 5 and you are comfortable with <a href="https://msdn.microsoft.com/en-us/library/system.net.http.httpclient(v=vs.118).aspx" target="_blank">.Net's HttpClient</a>, then you can call your endpoints over RabbitMQ.

There's nothing more to do or configure.

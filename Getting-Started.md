RestBus lets you consume your ASP.Net 5, Web API and ServiceStack service endpoints via RabbitMQ.

To get started:

* [Install RabbitMQ](https://www.rabbitmq.com/download.html) if you don't have access to an installation. Alternatively, you can sign up for a cloud hosted RabbitMQ service such as <a href='https://www.cloudamqp.com/' target='blank'>CloudAMQP</a>.

* Develop your service using any of the following web frameworks:

Using RestBus in a ASP.NET 5 application
Using RestBus in a Web API service
Using RestBus in a Self-Hosted Web API service
Using RestBus in an ASP.NET hosted ServiceStack service
Using RestBus in a Self-Hosted ServiceStack service

* Install the RestBus Nuget Package
```
PM> Install-Package RestBus.RabbitMQ
```

* Call your service with the following code:
```csharp
var amqpUrl = "amqp://localhost:5672"; //AMQP URI for RabbitMQ server
var serviceName = "samba"; //The unique identifier for the target service

var client = new RestBusClient(new BasicMessageMapper(amqpUrl, serviceName));

//Call the /hello/random endpoint
var response = await client.GetAsync("/hello/random");
```


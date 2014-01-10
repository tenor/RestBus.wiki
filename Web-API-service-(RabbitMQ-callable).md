To create a RabbitMQ callable Web API service:

- Create a new Web API project. Detailed instructions can be seen at the <a href='http://www.asp.net/web-api/overview/getting-started-with-aspnet-web-api/tutorial-your-first-web-api' target='_blank'>Getting Started with ASP.NET Web API 2 tutorial</a>.

- Install the RestBus.RabbitMQ and RestBus.WebAPI NuGet packages.  
```
PM> Install-Package RestBus.RabbitMQ -Pre
PM> Install-Package RestBus.WebAPI -Pre
```

- Add code in the `Application_Start` method of the Global.asax file that starts the RestBus host.
```csharp

RestBusHost restbusHost = null; //Make this a field in the class

var amqpUrl = "amqp:localhost:5672"; //AMQP URL for RabbitMQ installation
var serviceName = "madagascar"; //Uniquely identifies this service

var msgMapper = new BasicMessageMapper(amqpUrl, serviceName);
var subscriber = new RestBusSubscriber(msgMapper);
restbusHost = new RestBusHost(subscriber, GlobalConfiguration.Configuration);
restbusHost.Start();
```

- Add code in the `Application_End` method of the Global.asax file that stops the RestBus host.
```csharp
if (restbusHost != null)
    restbusHost.Dispose();
```


A complete <a href='https://github.com/tenor/RestBus.Examples/tree/master/src/RabbitMQ/WebAPI/WebAPI_Example'>example</a> is available in the <a href='https://github.com/tenor/RestBus.Examples'>RestBus.Examples</a> repo.

To call this service from a client, see <a href='https://github.com/tenor/RestBus/wiki/Calling-a-RabbitMQ-RestBus-Service' target='_blank'>Calling a RabbitMQ RestBus Service</a>
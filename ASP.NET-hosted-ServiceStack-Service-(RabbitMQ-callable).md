To create a RabbitMQ callable ServiceStack service hosted on IIS (ASP.NET Webforms, MVC, etc.)

- Follow the instructions at <a href='https://github.com/ServiceStackV3/ServiceStackV3/wiki/Create-your-first-webservice' target='_blank'>Create your first (ServiceStack) webservice</a> and <a href='https://github.com/ServiceStackV3/ServiceStackV3/wiki/Run-servicestack-side-by-side-with-another-web-framework' target='_blank' >Run servicestack side by side with another web framework</a> to create the ServiceStack service.

- Install the RestBus.RabbitMQ and RestBus.ServiceStack NuGet packages.  
```
PM> Install-Package RestBus.RabbitMQ -Pre
PM> Install-Package RestBus.ServiceStack -Pre
```

- Add code in the `Application_Start` method of the Global.asax file that starts the RestBus host.
```csharp

RestBusHost restbusHost = null; //Make this a field in the class

var amqpUrl = "amqp:localhost:5672"; //AMQP URL for RabbitMQ server
var serviceName = "madagascar"; //Uniquely identifies this service

var msgMapper = new BasicMessageMapper(amqpUrl, serviceName);
var subscriber = new RestBusSubscriber(msgMapper);
restbusHost = new RestBusHost(subscriber);
restbusHost.Start();
```

- Add code in the `Application_End` method of the Global.asax file that stops the RestBus host.
```csharp
if (restbusHost != null)
    restbusHost.Stop();
```


Complete <a href='https://github.com/tenor/RestBus.Examples/tree/master/src/RabbitMQ/ServiceStack/ServiceStack_AspNet_WebForms_Example'>ASP.NET Webforms</a> and <a href='https://github.com/tenor/RestBus.Examples/tree/master/src/RabbitMQ/ServiceStack/ServiceStack_AspNet_Mvc4_Example'>ASP.NET MVC 4</a> examples are available in the <a href='https://github.com/tenor/RestBus.Examples'>RestBus.Examples</a> repo.

To call this service from a client, see <a href='https://github.com/tenor/RestBus/wiki/Calling-a-RabbitMQ-RestBus-Service' target='_blank'>Calling a RabbitMQ RestBus Service</a>
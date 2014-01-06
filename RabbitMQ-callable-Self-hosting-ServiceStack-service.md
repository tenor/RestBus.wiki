Calling a self hosted service stack service through RabbitMQ using the RestBus library is easy.

Create a new Console Application, which will serve as the service and install the RestBus.RabbitMQ and RestBus.ServiceStack NuGet packages.

    PM> Install-Package RestBus.RabbitMQ -Pre
    PM> Install-Package RestBus.ServiceStack -Pre


### Create the ServiceStack self hosting service and add RestBus.RabbitMQ subscriber start up code

This code example is a modification of the [ServiceStack self-hosting example](https://github.com/ServiceStackV3/ServiceStackV3/wiki/Self-hosting) 

- You need an installation of [RabbitMQ](http://www.rabbitmq.com/) to run the code sample.
- Note that *madagascar* is the unique name of the service in this example.

```csharp
	using RestBus.RabbitMQ;
	using RestBus.RabbitMQ.Subscriber;
	using RestBus.ServiceStack;
	using ServiceStack.ServiceInterface;
	using ServiceStack.WebHost.Endpoints;
	using System;
	
	class Program
	{
	    public class Hello
	    {
	        public string Name { get; set; }
	    }
	
	    public class HelloResponse
	    {
	        public string Result { get; set; }
	    }
	
	    public class HelloService : Service
	    {
	        public object Any(Hello request)
	        {
	            return new HelloResponse { Result = "Hello, " + request.Name };
	        }
	    }
	
	    //Define the Web Services AppHost
	    public class AppHost : AppHostHttpListenerBase
	    {
	        public AppHost()
	            : base("HttpListener Self-Host", typeof(HelloService).Assembly) { }
	
	        public override void Configure(Funq.Container container)
	        {
	            Routes
	            .Add<Hello>("/hello")
	            .Add<Hello>("/hello/{Name}");
	        }
	    }
	
	    //Run it!
	    static void Main(string[] args)
	    {
	        var listeningOn = args.Length == 0 ? "http://*:1337/" : args[0];
	        var appHost = new AppHost();
	        appHost.Init();
	        //appHost.Start(listeningOn); //Uncommenting this line will also enable this service to receive requests via HTTP
	
	        Console.WriteLine("AppHost Created at {0}, listening on {1}",
	            DateTime.Now, listeningOn);
	
	        //*** Start RestBus subscriber/host **//
	
	        var amqpUrl = "amqp:localhost:5672"; //AMQP URL for RabbitMQ installation
	        var serviceName = "madagascar"; //Uniquely identifies this service
	
	        var msgMapper = new BasicMessageMapper(amqpUrl, serviceName);
	        var subscriber = new RestBusSubscriber(msgMapper);
	        var host = new RestBusHost(subscriber);
	        host.Start();
	
	        //****//
	
	        Console.ReadKey();
	    }
	}
```

### Create a client to call the service via RabbitMQ ###

Create a new Console Application and install the RestBus.RabbitMQ NuGet package.

    PM> Install-Package RestBus.RabbitMQ -Pre

Call the service with the following code example

```csharp
	using RestBus.RabbitMQ;
	using RestBus.RabbitMQ.Client;
	using System;
	
	class Program
	{
	    static void Main(string[] args)
	    {
	
	        var amqpUrl = "amqp:localhost:5672"; //AMQP URL for RabbitMQ installation
	        var serviceName = "madagascar"; //The unique identifier for the target service
	
	        var msgMapper = new BasicMessageMapper(amqpUrl, serviceName);
	
	        RestBusClient client = new RestBusClient(msgMapper);
	
	        RequestOptions requestOptions = null;
	        /* 
	         * //Uncomment this section to get a response in JSON format
	         * 
	        requestOptions = new RequestOptions();
	        requestOptions.Headers.Add("Accept", "application/json");
	         */
	
	        //Send Request
	        var response = client.GetAsync("/hello/random", requestOptions).Result;
	
	        //Display reponse;
	        Console.WriteLine(response.StatusCode);
	        Console.WriteLine(response.Content.ReadAsStringAsync().Result);
	
	    }
	}
```
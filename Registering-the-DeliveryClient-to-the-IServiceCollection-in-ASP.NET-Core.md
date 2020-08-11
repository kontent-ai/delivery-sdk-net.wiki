Using dependency injection increases modularity, testability, maintainability, and improves the design of your application in general. It's even possible to use it for [console](https://andrewlock.net/using-dependency-injection-in-a-net-core-console-application/) apps. Use DI whenever possible.

## Standard usage

The Delivery SDK offers several methods that extend the `IServiceCollection` interface. This service enables you to register almost any IoC container available for .NET (including Autofac, Ninject, Castle Windsor, or Unity). 

The following sample shows registration to the [standard .NET Core container](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection) and [ASP.NET Core Configuration API](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration).

First, you need to create or extend the *appsettings.json* file. The properties should match the [`DeliveryOptions`](https://github.com/Kentico/kontent-delivery-sdk-net/blob/master/Kentico.Kontent.Delivery.Abstractions/Configuration/DeliveryOptions.cs) class.

```json
{
    "DeliveryOptions": {
        "ProductionEndpoint": "<ProductionEndpoint_Value>",
        "PreviewEndpoint": "<PreviewEndpoint_Value>",
        "ProjectId": "<ProjectId_Value>",
        "PreviewApiKey": "<PreviewApiKey_Value>",
        "UsePreviewApi": "true",
        "WaitForLoadingNewContent": "true"
    }
}
```

To register the `IDeliveryClient` instance with the configuration, you can use the `AddDeliveryClient` extension method on the `IServiceCollection` interface.

```csharp
public class Startup
{
    public IConfigurationRoot Configuration { get; }

    public Startup(IConfiguration configuration)
    {
        Configuration = configuration;
    }

    public void ConfigureServices(IServiceCollection services)
    {
        services.AddDeliveryClient(Configuration);
    }
}
```

Now, you can inject a fully configured `IDeliveryClient` object to your controller:

```csharp
public class HomeController : Controller
{
    private IDeliveryClient _deliveryClient;

    public HomeController(IDeliveryClient deliveryClient)
    {
        _deliveryClient = deliveryClient;
    }
}
```

## Registering custom implementations of the underlying logic

You can register your custom implementations of the SDK interfaces (such as `IContentLinkUrlResolver`, `ITypeProvider`, `IResiliencePolicyProvider`, `IDeliveryCacheManager`, etc.) through the `IServiceCollection` interface or the `DeliveryClientBuilder` class.

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services
        .AddSingleton<IContentLinkUrlResolver, CustomContentLinkUrlResolver>();
        .AddSingleton<IResiliencePolicyProvider, CustomPolicyProvider>();
        .AddDeliveryClient(Configuration);
}
```

You can also use the `DeliveryOptionsBuilder` in the `AddDeliveryClient` method.

```csharp
services.AddDeliveryClient(builder =>
    builder
        .WithProjectId("<ProjectId_Value>")

        // Example production configuration:
        .UseProductionApi("<SecuredApiKey_Value>")
        .WithCustomEndpoint("<ProductionEndpoint_Value>")
        .WithMaxRetryAttempts(3)

        /* Example alternative preview configuration:
        .UsePreviewApi("<PreviewApiKey_Value>")
        .DisableResilienceLogic
        .WithCustomEndpoint("<PreviewEndpoint_Value>")
        */
        .Build()
);
```

### Registering multiple clients

In case you need to register multiple differently configured `IDeliveryClient`s, you can take advantage of named clients.
The SDK provides extension methods upon the `IServiceCollection` that allow registering clients indexed by name.

```csharp
public class Startup
{
    public Startup(IConfiguration configuration)
    {
        Configuration = configuration;
    }

    public IConfigurationRoot Configuration { get; }

    public void ConfigureServices(IServiceCollection services)
    {
        services.AddDeliveryClient("production", Configuration, "DeliveryOptions1");
        services.AddDeliveryClient("preview", Configuration, "DeliveryOptions2");
    }
}
```

For resolving named clients, inject the [IDeliveryClientFactory](https://github.com/Kentico/kontent-delivery-sdk-net/blob/master/Kentico.Kontent.Delivery.Abstractions/IDeliveryClientFactory.cs), which is registered in the DI container.

```csharp
public class HomeController : Controller
{
    private IDeliveryClient _deliveryClient;

    public HomeController(IDeliveryClientFactory deliveryClientFactory)
    {
        _deliveryClient = deliveryClientFactory.Get("production");
    }
}
```

### HttpClientFactory

The default implementation of the `IDeliveryClient` internally uses an `HttpClient`. We recommend using `HttpClientFactory` for resolving a `HttpClient`. You can do so by adding the `IDeliveryHttpClient` to the `HttpClientFactory` pipeline.

```csharp
services.AddHttpClient<IDeliveryHttpClient, DeliveryHttpClient>();
```

Using the `HttpClientFactory` increases the [stability and performance](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/http-requests) of your application. It also allows you to set up other features on top of it, such as [Polly for Retry Logic](https://docs.microsoft.com/en-US/dotnet/architecture/microservices/implement-resilient-applications/implement-http-call-retries-exponential-backoff-polly).

![Analytics](https://kentico-ga-beacon.azurewebsites.net/api/UA-69014260-4/Kentico/delivery-sdk-net/wiki/Using-the-ASP.NET-Core-Configuration-API-and-DI-to-Instantiate-the-DeliveryClient?pixel)
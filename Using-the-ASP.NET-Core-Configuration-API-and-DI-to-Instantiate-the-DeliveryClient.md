## Basic usage

To create a new `DeliveryClient` instance, you have the option of passing a [`DeliveryOptions`](https://github.com/Kentico/delivery-sdk-net/blob/master/KenticoCloud.Delivery/Configuration/DeliveryOptions%20.cs) object to its constructor manually.

A better approach would be to use Dependency Injection. The `DeliveryClient` supports any IoC Container. Here's an example of usage with the [standard .NET Core container](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection) and [ASP.NET Core Configuration API](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration).

First of all, you need to create or extend the *appsettings.json* file. The properties should match the `DeliveryOptions` class.

```json
{
    "ProductionEndpoint": "<ProductionEndpoint_Value>",
    "PreviewEndpoint": "<PreviewEndpoint_Value>",
    "ProjectId": "<ProjectId_Value>",
    "PreviewApiKey": "<PreviewApiKey_Value>",
    "UsePreviewApi": "true",
    "WaitForLoadingNewContent": "true"
}
```

Then, you have to bind the configuration file to the `DeliveryOptions` object and configure Dependency Injection to automatically inject the `IOptions<DeliveryOptions>` interface.

```csharp
public class Startup
{
    public Startup(IHostingEnvironment env)
    {
        var builder = new ConfigurationBuilder()
            .SetBasePath(env.ContentRootPath)
            .AddJsonFile("appsettings.json", optional: true, reloadOnChange: true)
            .AddEnvironmentVariables();
        Configuration = builder.Build();
    }

    public IConfigurationRoot Configuration { get; }

    public void ConfigureServices(IServiceCollection services)
    {
        services.AddOptions();
        services.Configure<DeliveryOptions>(Configuration);
        
        // Use DI to create a singleton instance of IDeliveryClient which will be using IOptions<DeliveryOptions>
        services.AddSingleton<IDeliveryClient, DeliveryClient>();
    }
}
```

That's all. Now you can easily use the injected `DeliveryClient` object which uses `DeliveryOptions` internally.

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

## Advanced usage

The new DI-enabled constructor of the `DeliveryClient` class has the following signature:

```csharp
public DeliveryClient(IOptions<DeliveryOptions> deliveryOptions, IContentLinkUrlResolver contentLinkUrlResolver = null, IInlineContentItemsProcessor contentItemsProcessor = null, ICodeFirstModelProvider codeFirstModelProvider = null)
```

This means you can not only inject the `IOptions` interface but also replace the [core parts](https://github.com/Kentico/delivery-sdk-net/blob/master/KenticoCloud.Delivery.Tests/DependencyInjectionTests.cs) of the SDK's engine.

[![Analytics](https://ga-beacon.appspot.com/UA-69014260-4/Kentico/delivery-sdk-net/wiki/Using-the-ASP.NET-Core-Configuration-API-and-DI-to-Instantiate-the-DeliveryClient?pixel)](https://github.com/igrigorik/ga-beacon)
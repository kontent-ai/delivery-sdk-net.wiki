**Disclaimer:** This version has not been released yet.

***

## Basic usage

To create a new `IDeliveryClient` instance, you have the option of passing a function that returns valid  [`DeliveryOptions`](https://github.com/Kentico/delivery-sdk-net/blob/master/KenticoCloud.Delivery/Configuration/DeliveryOptions%20.cs) object to the `DeliveryClientBuilder` class.

A better approach would be to use Dependency Injection. The `DeliveryClient` supports any IoC Container. Here's an example of usage with the [standard .NET Core container](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection) and [ASP.NET Core Configuration API](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration).

First, you need to create or extend the *appsettings.json* file. The properties should match the `DeliveryOptions` class.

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
    public Startup(IConfiguration configuration)
    {
        Configuration = configuration;
    }

    public IConfigurationRoot Configuration { get; }

    public void ConfigureServices(IServiceCollection services)
    {
        services.AddDeliveryClient(Configuration);
    }
}
```

And that's it. Now you can use the injected `IDeliveryClient` object which uses `DeliveryOptions` internally.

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

You can register your custom implementations of the SDK interfaces (such as `IContentLinkUrlResolver`, `ICodeFirstTypeProvider`, `IResiliencePolicyProvider`, etc.) through the `IServiceCollection` interface or the `DeliveryClientBuilder` class.

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddSingleton<IContentLinkUrlResolver, CustomContentLinkUrlResolver>();
    services.AddSingleton<IResiliencePolicyProvider, CustomPolicyProvider>();

    services.AddDeliveryClient(Configuration);
}
```

There is also a possibility to use `DeliveryOptionsBuilder` in the `AddDeliveryClient` method.

```csharp
services.AddDeliveryClient(builder =>
    builder
        .WithProjectId("<ProjectId_Value>")

        // Sample production configuration
        .UseSecuredProductionApi("<SecuredApiKey_Value>")
        .WithCustomEndpoint("<ProductionEndpoint_Value>")
        .WithMaxRetryAttempts(3)
        /* Sample alternative preview configuration:

        .UsePreviewApi("<PreviewApiKey_Value>")
        .DisableResilienceLogic
        .WithCustomEndpoint("<PreviewEndpoint_Value>")
        */
        .Build()
);
```

![Analytics](https://kentico-ga-beacon.azurewebsites.net/api/UA-69014260-4/Kentico/delivery-sdk-net/wiki/Using-the-ASP.NET-Core-Configuration-API-and-DI-to-Instantiate-the-DeliveryClient?pixel)
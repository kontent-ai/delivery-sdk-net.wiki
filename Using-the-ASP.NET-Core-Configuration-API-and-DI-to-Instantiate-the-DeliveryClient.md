To create a new `DeliveryClient` instance you need to pass [`DeliveryOptions`](https://github.com/Kentico/delivery-sdk-net/blob/master/KenticoCloud.Delivery/Configuration/DeliveryOptions%20.cs) object to its constructor, which contains configuration properties.

You can do it manually, but a better approach would be to use [ASP.NET Core Configuration API](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration). 


First of all, you need to create or extend an existing *appsettings.json* file. The properties should match the `DeliveryOptions` class.

```json
{
    "ProductionEndpoint": "<ProductionEndpoint_Value>",
    "PreviewEndpoint": "<PreviewEndpoint_Value>",
    "ProjectId": "<ProjectId_Value>",
    "PreviewApiKey": "<PreviewApiKey_Value>",
    "UsePreviewApi": "true"
}
```


Then you have to bind the configuration file to `DeliveryOptions` object and configure Dependency Injection to automatically inject `IOptions<DeliveryOptions>`.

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
        
        // We use DI to create the singleton instance of IDeliveryClient, which will be using IOptions<DeliveryOptions>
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

## Web.config

When you use the *web.config* file, you can use the `ConfigurationManagerProvider` to access the settings. 
```xml
<configuration>
  	<appSettings>    
    	<add key="ProductionEndpoint" value="<ProductionEndpoint_Value>" />
        ...
  	</appSettings>
</configuration>
```

There are 2 approaches:

* Using the `ConfigurationManagerProvider` with Configuration API
  ```csharp
  var builder = new ConfigurationBuilder()
  		.Add(new ConfigurationManagerProvider())
        .Build();
  ```
* Simple `GetDeliveryOptions()` method call
  ```csharp
  var configurationProvider = new ConfigurationManagerProvider();
  var deliveryClient = new DeliveryClient(configurationProvider.GetDeliveryOptions());
  ```
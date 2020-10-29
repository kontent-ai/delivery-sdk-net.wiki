
Sometimes, it's handy to register multiple `IDeliveryClient`s with different configurations (e.g. while accessing different projects, accessing secured and non-secured data at once, or accessing preview and production data at the same time). In those cases, you can take advantage of named clients.

### Registering multiple named DeliveryClients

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
        services.AddDeliveryClient("projectA", Configuration, "ProjectAOptions");
        services.AddDeliveryClient("projectB", Configuration, "ProjectBOptions");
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
        _deliveryClient = deliveryClientFactory.Get("projectA");
    }
}
```

## Registering a shared type provider
If you're accessing two completely different projects, they'll probably have different content model and therefore the generated models for content types will differ.
Since all registered clients use the same instance of the `ITypeProvider`, it's necessary to create a "shared" type provider wrapping all others.


```csharp
    public class SharedTypeProvider : ITypeProvider
    {
        public ITypeProvider[] Providers { get; }

        public SharedTypeProvider(params ITypeProvider[] providers)
        {
            Providers = providers;
        }

        public Type GetType(string contentType)
        {
            return Providers.Select(p => p.GetType(contentType)).OfType<Type>().FirstOrDefault();
        }

        public string GetCodename(Type contentType)
        {
            return Providers.Select(p => p.GetCodename(contentType)).OfType<string>().FirstOrDefault();
        }
    }
```


```csharp
services
    .AddSingleton<ITypeProvider>(new SharedTypeProvider(new ProjectAProvider(), new ProjectBProvider()));
    .AddDeliveryClient(Configuration);
```
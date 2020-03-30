To add an extra layer of caching, use the [Kentico.Kontent.Delivery.Caching](https://www.nuget.org/packages/Kentico.Kontent.Delivery.Caching) NuGet package. The package relies on an in-memory cache based on [`MemoryCache`](https://docs.microsoft.com/en-us/aspnet/core/performance/caching/memory) and you can use the package to decorate any implementation of `IDeliveryClient`.

## Registration using DI

Use this approach to register the caching package for all `DeliveryClient` instances.

```csharp
public void ConfigureServices(IServiceCollection services)
{
    // Register for all instances
    services.AddDeliveryClient(Configuration);
    services.AddDeliveryClientCache(new DeliveryCacheOptions());

    // OR: Register for a single instance
    services.AddDeliveryClient("production", Configuration, "DeliveryOptions1");
    services.AddDeliveryClientCache("production", new DeliveryCacheOptions());
}
```

## Usage without DI

Use this approach to register the caching package for a specific `DeliveryClient` instance.

```csharp
   var client = DeliveryClientBuilder.WithProjectId("<PROJECT_ID>").Build();           
   var cacheOptions = Options.Create(new DeliveryCacheOptions() { DefaultExpiration = new TimeSpan(2, 0, 0) }) ;
   var memoryOptions = Options.Create(new MemoryCacheOptions());
   var cachedClient = new DeliveryClientCache(new DeliveryCacheManager(new MemoryCache(memoryOptions), cacheOptions), client);
```

## Customizing caching

You can also provide your own version of caching mechanism by implementing the [`IDeliveryCacheManager`](https://github.com/Kentico/kontent-delivery-sdk-net/blob/master/Kentico.Kontent.Delivery.Abstractions/IDeliveryCacheManager.cs) interface.
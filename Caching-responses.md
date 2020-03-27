To add an extra layer of caching, you can utilize the [Kentico.Kontent.Delivery.Caching](https://www.nuget.org/packages/Kentico.Kontent.Delivery.Caching) package which can decorate any implementation of `IDeliveryClient`. The package uses an in-memory cache based on [`MemoryCache`](https://docs.microsoft.com/en-us/aspnet/core/performance/caching/memory).

## Registration using DI

This registration is for all `DeliveryClient` instances.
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
```csharp
   var client = DeliveryClientBuilder.WithProjectId("<PROJECT_ID>").Build();           
   var cacheOptions = Options.Create(new DeliveryCacheOptions() { DefaultExpiration = new TimeSpan(2, 0, 0) }) ;
   var memoryOptions = Options.Create(new MemoryCacheOptions());
   var cachedClient = new DeliveryClientCache(new DeliveryCacheManager(new MemoryCache(memoryOptions), cacheOptions), client);
```

## Customizing caching
You can provide your own version of caching by implementing the [`IDeliveryCacheManager`](https://github.com/Kentico/kontent-delivery-sdk-net/blob/master/Kentico.Kontent.Delivery.Abstractions/IDeliveryCacheManager.cs) interface.
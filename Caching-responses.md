To add an extra layer of caching, use the [Kentico.Kontent.Delivery.Caching](https://www.nuget.org/packages/Kentico.Kontent.Delivery.Caching) NuGet package. The caching is facilitated by a decorated `IDeliveryClient` instance that uses an implementation of the `IDeliveryCacheManager` interface to retrieve items.

There are two implementations of the `IDeliveryCacheManager` interface:
- `MemoryCacheManager` - based on the [`IMemoryCache`](https://docs.microsoft.com/en-us/aspnet/core/performance/caching/memory)
- `DistributedCacheManager` - based on the [`IDistributedCache`](https://docs.microsoft.com/en-us/aspnet/core/performance/caching/distributed)

Unless specified otherwise, both implementations use in-memory implementations (`MemoryCache`, `MemoryDistributedCache`) of the respective interfaces.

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

## DeliveryCacheOptions

- `CacheType` - currently allows to select from [`Memory` and `Distributed`](https://github.com/Kentico/kontent-delivery-sdk-net/blob/master/Kentico.Kontent.Delivery.Caching/CacheTypeEnum.cs)
- `DefaultExpiration` - [sliding expiration](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.caching.memory.memorycacheentryextensions.setslidingexpiration) time - how long the cache entry can be inactive (e.g. not accessed) before it will be removed
- `StaleContentExpiration ` - [absolute expiration](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.caching.memory.cacheentryextensions.setabsoluteexpiration) (timespan relative to now) for content which is [yet to be refreshed on the CDN](https://github.com/Kentico/kontent-boilerplate-net/issues/94#issuecomment-602688995)

## Usage without DI

Use this approach to register the caching package for a specific `DeliveryClient` instance.

```csharp
   var client = DeliveryClientBuilder.WithProjectId("<PROJECT_ID>").Build();           
   var cacheOptions = Options.Create(new DeliveryCacheOptions() { DefaultExpiration = new TimeSpan(2, 0, 0) }) ;
   var memoryOptions = Options.Create(new MemoryCacheOptions());
   var cachedClient = new DeliveryClientCache(new MemoryCacheManager(new MemoryCache(memoryOptions), cacheOptions), client);
```

## Customizing caching

You can also provide your own version of the caching mechanism by implementing the [`IDeliveryCacheManager`](https://github.com/Kentico/kontent-delivery-sdk-net/blob/master/Kentico.Kontent.Delivery.Abstractions/IDeliveryCacheManager.cs) interface.
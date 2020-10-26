To add an extra layer of caching, use the [Kentico.Kontent.Delivery.Caching](https://www.nuget.org/packages/Kentico.Kontent.Delivery.Caching) NuGet package. The caching is facilitated by a decorated `IDeliveryClient` instance that uses an implementation of the `IDeliveryCacheManager` interface to retrieve items.

There are two implementations of the `IDeliveryCacheManager` interface:
- `MemoryCacheManager` - based on the [`IMemoryCache`](https://docs.microsoft.com/en-us/aspnet/core/performance/caching/memory)
- `DistributedCacheManager` - based on the [`IDistributedCache`](https://docs.microsoft.com/en-us/aspnet/core/performance/caching/distributed)

Unless specified otherwise, both implementations use in-memory implementations (`MemoryCache`, `MemoryDistributedCache`) of the respective interfaces.

## Registration using DI

Use this approach to register the caching package for all `IDeliveryClient` instances. (Order does matter.)

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddDeliveryClient(Configuration);
    services.AddDeliveryClientCache(new DeliveryCacheOptions());
}
```

### Selective registration
Use this approach if you wish to register the cache for a single [named `IDeliveryClient` instance](Accessing-Data-From-Multiple-Projects). Please not that the order of the method calls does matter.

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddDeliveryClient("production", Configuration, "DeliveryOptions1");
    services.AddDeliveryClientCache("production", new DeliveryCacheOptions());
}
```

## DeliveryCacheOptions

- `CacheType` - currently allows to select from [`Memory` and `Distributed`](https://github.com/Kentico/kontent-delivery-sdk-net/blob/master/Kentico.Kontent.Delivery.Caching/CacheTypeEnum.cs)
- `DefaultExpiration` - [sliding expiration](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.caching.memory.memorycacheentryextensions.setslidingexpiration) time - how long the cache entry can be inactive (e.g. not accessed) before it will be removed
- `StaleContentExpiration ` - [absolute expiration](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.caching.memory.cacheentryextensions.setabsoluteexpiration) (timespan relative to now) for content which is [yet to be refreshed on the CDN](https://github.com/Kentico/kontent-boilerplate-net/issues/94#issuecomment-602688995)

## Distributed caching - example (from [v14.0.0-rc1](https://github.com/Kentico/kontent-delivery-sdk-net/releases/tag/14.0.0-rc1))
This example shows how to use Redis cache on a local windows machine.

1. Install the [`Microsoft.Extensions.Caching.StackExchangeRedis`](https://www.nuget.org/packages/Microsoft.Extensions.Caching.StackExchangeRedis/) NuGet package.
2. Spin up an [Azure Cache for Redis](https://azure.microsoft.com/en-us/services/cache/) or install the [Windows port of Redis](https://github.com/tporadowski/redis/releases)
3. Adjust `Startup.cs`
```csharp
// First, add Azure Redis
services.AddStackExchangeRedisCache(options =>
{
    // Copy the connection string from the Access key tab in Azure Portal
    options.Configuration = "<your_instance>.redis.cache.windows.net:6380,password=<your_pwd>,ssl=True,abortConnect=False";
    options.InstanceName = "SampleInstance";
});

// Or local Redis cache
//services.AddStackExchangeRedisCache(options =>
//{
//    options.Configuration = "localhost";
//    options.InstanceName = "SampleInstance";
//});

// Second, add a DeliveryClient
services.AddDeliveryClientCache(new DeliveryCacheOptions()
{
    CacheType = CacheTypeEnum.Distributed
});
```
Read more in [Microsoft docs](https://docs.microsoft.com/en-us/aspnet/core/performance/caching/distributed).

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
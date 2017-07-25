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

* Using the `ConfigurationManagerProvider` with the [Configuration API](Using-the-ASP.NET-Core-Configuration-API-and-DI-to-Instantiate-the-DeliveryClient)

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
**Disclaimer:** This version has not been released yet.

***


**Using the following approach to load DeliveryClient settings from web.config is supported only up to version 7.0.0 of the SDK.**

When you want to use the *web.config* file to set up the `DeliveryClient`, you can take advantage of the `ConfigurationManagerProvider` which makes it easy to access the settings.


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

![Analytics](https://kentico-ga-beacon.azurewebsites.net/api/UA-69014260-4/Kentico/delivery-sdk-net/wiki/Loading-DeliveryClient-settings-from-web.config?pixel)
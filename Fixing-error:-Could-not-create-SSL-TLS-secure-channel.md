# Error 
```
The request was aborted: Could not create SSL/TLS secure channel.
```

# Cause
TLS 1.0 and TLS 1.1 are being deprecated by various service providers including [those](https://www.fastly.com/blog/phase-two-our-tls-10-and-11-deprecation-plan) that Kentico Kontent uses under the hood.

# Solution
To make your application compatible with the TLS v1.2 protocol, you should update your environment.

# How Can You Keep Your Application up to Date?
The steps needed to keep your environment up to date depend on the framework that you use. Below, you can learn more about the steps needed for .NET framework versions.

## .NET Framework 4.6 or Higher
No steps are needed. .NET 4.6 or newer is fully compatible with TLS v1.2 by default.

## .NET Framework 4.5 to .NET Framework 4.5.2
These versions of .NET do not enable TLS v1.2 by default, but you can enable it either by configuring your application to support TLS (by modifying your Startup 

    public partial class Startup
    {
      public void Configuration(IAppBuilder app)
      {
        ServicePointManager.SecurityProtocol |= SecurityProtocolType.Tls12; 
      }
    }
    
or by changing supported runtime to 4.6.1 or newer in your config file:

![](https://us.v-cdn.net/6029479/uploads/editor/72/d27cea49nlu2.png "")

## .NET Framework 4.0
To keep your integrations compatible with the latest standards, it is recommended to upgrade to the latest .NET framework version.

## .NET framework 3.5 and below
These .NET versions are not compatible with TLS v1.1 or higher. To keep your integrations compatible with the latest standards, it is recommended to upgrade to the latest .NET framework version.

## Best practices
Check out Microsoft's [Transport Layer Security (TLS) best practices with the .NET Framework
](https://docs.microsoft.com/en-us/dotnet/framework/network-programming/tls).

![Analytics](https://kentico-ga-beacon.azurewebsites.net/api/UA-69014260-4/Kentico/delivery-sdk-net/wiki/Fixing-error:-Could-not-create-SSL-TLS-secure-channel?pixel)
You can configure the `DeliveryClient` to retrieve either secured or unpublished content at one time.

# Secured content
To retrieve secured content, you need to create an instance of the `IDeliveryClient` with a Secure API key. Each Kentico Kontent project has its own Secure API key.

```csharp
IDeliveryClient client = DeliveryClientBuilder
    .WithOptions(builder => builder
        .WithProjectId("<YOUR_PROJECT_ID>")
        .UseProductionApi("<YOUR_SECURE_API_KEY>")
        .Build())
    .Build();
```

or in `appsettings.json`

```json
"DeliveryOptions": {
    "UseSecureAccess": true,
    "SecureAccessApiKey": "<YOUR_SECURE_API_KEY>"
  }
```

# Unpublished content
Similarly, to retrieve unpublished content, you need to create an instance of the `IDeliveryClient` with both Project ID and Preview API key. Each Kentico Kontent project has its own Preview API key.

```csharp
IDeliveryClient client = DeliveryClientBuilder
    .WithOptions(builder => builder
        .WithProjectId("<YOUR_PROJECT_ID>")
        .UsePreviewApi("<YOUR_PREVIEW_API_KEY>")
        .Build())
    .Build();
```

or in `appsettings.json`

```json
"DeliveryOptions": {
    "UsePreviewApi": true,
    "PreviewApiKey": "<YOUR_SECURE_API_KEY>"
  }
```

Learn more about [configuring content preview](https://docs.kontent.ai/tutorials/develop-apps/get-content/configuring-preview-for-content-items) for your app and Kontent project.
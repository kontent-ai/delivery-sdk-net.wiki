Sometimes, you want to use your custom types in your models and let the `DeliveryClient` to deserialize their values. This can be achieved by using so called "value converters".

You simply decorate properties of models with an attribute implementing the `KenticoCloud.Delivery.IPropertyValueConverter` interface.

**Model:**

```csharp
[NodaTimeValueConverter]
public ZonedDateTime PostDate { get; set; }
```

**Converter:**

```csharp
[AttributeUsage(AttributeTargets.Property)]
public class NodaTimeValueConverterAttribute : Attribute, IPropertyValueConverter
{
	public object GetPropertyValue(PropertyInfo property, JToken elementData, CodeFirstResolvingContext context)
	{
		var element = (JObject)elementData;
		var dt = element.Property("value")?.Value?.ToObject<DateTime>();
		if (dt != null)
		{
			var udt = DateTime.SpecifyKind(dt.Value, DateTimeKind.Utc);
			ZonedDateTime zdt = ZonedDateTime.FromDateTimeOffset(udt);
			return zdt;
		}
		return null;
	}
}
```

**Usage:**

```csharp
var item = await client.GetItemAsync<YourModelType>("codename");
ZonedDateTime dt = item.Item.PostDateNodaTime; // Your custom-typed property
```

See a sample unit test: https://github.com/Kentico/delivery-sdk-net/blob/master/KenticoCloud.Delivery.Tests/ValueConverterTests.cs

[![Analytics](https://ga-beacon.appspot.com/UA-69014260-4/Kentico/delivery-sdk-net/wiki/Support-for-custom-types-in-models-via-"Value-Converters"?pixel)](https://github.com/igrigorik/ga-beacon)


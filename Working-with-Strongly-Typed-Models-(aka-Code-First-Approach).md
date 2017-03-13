Besides the basic content item retrieval method described in the [README](https://github.com/Kentico/delivery-sdk-net/blob/master/README.md) file,

```csharp
new DeliveryClient("975bf280-fd91-488c-994c-2f04416e5ee3")
.GetItemAsync("article_about_coffee");
```

the `DeliveryClient` supports fetching of strongly-typed models in the following manner:

```csharp
new DeliveryClient("975bf280-fd91-488c-994c-2f04416e5ee3")
.GetItemAsync<Article>("article_about_coffee");
```

This approach can be beneficial in terms of:
- type safety during compile-time
- convenience of usage by a developer (`@Article.ArticleTitle` vs. `@Article.GetString("article_title")`)
- support of type-dependent functionalities (such as [display templates](http://www.growingwiththeweb.com/2012/12/aspnet-mvc-display-and-editor-templates.html) in MVC)

#How a model should look like
The models are simple [POCO](https://en.wikipedia.org/wiki/Plain_old_CLR_object) classes. 

## Typing the properties
### Typing simple fields
Here are the types that should be used for different field types:

- [built-in types](https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx) such as `string`, `decimal` and their nullable equivalents for simple fields like [number or text](https://developer.kenticocloud.com/docs/content-structure).
- `IEnumerable<KenticoCloud.Delivery.MultipleChoiceOption>` for multiple choice fields
- `IEnumerable<KenticoCloud.Delivery.Asset>` for assets
- `IEnumerable<KenticoCloud.Delivery.TaxonomyTerm>` for taxonomy

### Typing modular content fields
For modular content fields use either `IEnumerable<T>` or any concrete implementation of `ICollection<T>`. `List<T>` or `HashSet<T>` will do just fine.

As the type parameter, you can supply:
- a specific model type, e.g. `Article`. Use it in case the respective field doesn't and won't contain items of mixed content types.
- `ContentItem` - Use it when the field can contain mixed content types and you don't need the type safety.
- `object` - Use plain object in case the field contains mixed content types and you want the objects to be strongly-typed. For this to work, you have to supply an instance of a class implementing the `ICodeFirstTypeProvider` interface to `DeliveryClient.CodeFirstModelProvider.TypeProvider` as described later in the chapter about Customization.

## Naming the properties
By default, properties and content type fields are matched by their names. The system tries to convert the codename of a field to the [PascalCase](https://msdn.microsoft.com/en-us/library/x2dbyw72(v=vs.71).aspx). E.g. content type field with a codename "article_title" translates to a property called `ArticleTitle`.
If you need, you can change the field name a property is bound to by enriching the property with the `Newtonsoft.Json.JsonPropertyAttribute`. E.g.:

```csharp
[JsonProperty("text_field")]
public string ArticleTitle { get; set; }
```

##Examples
You can find sample models at https://github.com/Kentico/delivery-sdk-net/tree/master/KenticoCloud.Delivery.Tests/Models

#Generating models
:information_source: You can save some time by generate models for your project using the [generator utility](https://github.com/Kentico/cloud-generators-net).

#Retrieving content items
Both `GetItemAsync` and `GetItemsAsync` have their corresponding generic overloads `GetItemAsync<T>` and `GetItemsAsync<T>`. The parameters are the same as for the non-generic variants. The only difference is that you have to specify the type `<T>`.
The type parameter `<T>` represents the type of the model you want to load with data. You can either:
- specify the type directly (e.g. `GetItemAsync<Article>`)
- or pass the type of object: `GetItemAsync<object>` if you don't know what the type will be and you want the system to resolve it during the runtime. For this to work, you have to supply an instance of a class implementing the `ICodeFirstTypeProvider` interface to `DeliveryClient.CodeFirstModelProvider.TypeProvider` as described later in the chapter about Customization.

#Casting to strong types
Note that it's possible to cast `ContentItem` and `DeliveryItemResponse` to strongly-typed equivalents by calling `.CastTo<T>()`.

#Customizing the strong-type binding logic

## Adding support for runtime type resolution
As mentioned above, the `DeliveryClient` supports runtime type resolution. This means that instead of explicitly specifying the type in the model or when calling `GetItemAsync<>` you can pass [`object`](https://msdn.microsoft.com/en-us/library/system.object(v=vs.110).aspx) and the type will be resolved dynamically during the runtime.

```csharp
object model = await client.GetItemAsync<object>(...);
Type type = model.Item.GetType(); // type will be e.g. 'Article'
```

To make this work the system needs to know the mappings between the content types and your models. 

If you want to support the runtime type resolution you have to implement the [`KenticoCloud.Delivery.ICodeFirstTypeProvider`](https://github.com/Kentico/delivery-sdk-net/blob/master/KenticoCloud.Delivery/CodeFirst/ICodeFirstTypeProvider.cs) interface. And pass it to the `DeliveryClient`. E.g.

```csharp
public class CustomTypeProvider : ICodeFirstTypeProvider
{
  public Type GetType(string contentType)
  {
    switch(contentType)
    {
      case "article":
        return typeof(Article);
      case "office":
        return typeof(Office);
      ...

      default:
        return null;
    }
  }
}
```

```csharp
DeliveryClient client = new DeliveryClient(...);
client.CodeFirstModelProvider.TypeProvider  = new CustomTypeProvider();
```

## Customizing the property matching
If you want to customize how content type fields and model's properties are matched you need to implement the [`KenticoCloud.Delivery.ICodeFirstPropertyMapper`](https://github.com/Kentico/delivery-sdk-net/blob/master/KenticoCloud.Delivery/CodeFirst/ICodeFirstPropertyMapper.cs) interface. E.g.:

```csharp
public class CustomPropertyMapper : ICodeFirstPropertyMapper
{
  public bool IsMatch(PropertyInfo modelProperty, string fieldName, string contentType)
  {
    // Add your logic here, e.g.:
    return modelProperty.Name.ToLower() == fieldName;
  }
}
```

```csharp
DeliveryClient client = new DeliveryClient(...);
client.CodeFirstModelProvider.PropertyMapper = new CustomPropertyMapper();
```
## Customizing the whole strong-type resolution mechanism
If you wish to replace the whole mechanism you'll have to implement the [`KenticoCloud.Delivery.ICodeFirstModelProvider`](https://github.com/Kentico/delivery-sdk-net/blob/master/KenticoCloud.Delivery/CodeFirst/ICodeFirstModelProvider.cs) interface. On top of `ICodeFirstTypeProvider` and `ICodeFirstPropertyMapper` (described above), it contains only one extra member:
- `T GetContentItemModel<T>(JToken item, JToken modularContent);` - your job is to create an instance of `<T>` by utilizing data in the `item` and `modularContent` properties.
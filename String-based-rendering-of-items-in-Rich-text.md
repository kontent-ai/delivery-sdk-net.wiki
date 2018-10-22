## Contents

<!-- TOC -->

1. [Introduction](#introduction)
1. [Linked items in Rich text](#linked-items-in-rich-text)
1. [Defining a model](#defining-a-content-type-model)
1. [Implementing a resolver](#implementing-a-resolver)
1. [Registering a resolver](#registering-a-resolver)
    1. [Custom default resolver](#custom-default-resolver)
1. [Retrieving Rich text content](#retrieving-rich-text-content)

<!-- /TOC -->

## Introduction

This information applies to Rich text model properties typed as `string`. In case you are using structured data model type 'IRichTextContent', see [Structured Rich text rendering](https://github.com/Kentico/delivery-sdk-net/wiki/Structured-Rich-text-rendering)

## Content items and components in Rich text

[Rich text elements](http://help.kenticocloud.com/authoring-experience-and-collaboration/creating-content/authoring-content-in-the-rich-text-editor#adding-linked-items) in Kentico Cloud can contain components and other content items. For example, if you write a blog post, you might want to insert a video or testimonial to a specific place in your article.

Without adjusting your application, any component or content item in a Rich text element will resolve to an empty object reference, which won't be rendered on the page.

```html
<object type="application/kenticocloud" data-type="item" data-codename="donate_with_us"></object>
```

To display the component or content item in the rich text on your website, you need to define exactly how it should be rendered:

1. [Define a model](#defining-a-content-type-model) for the content type of the item or component.
2. [Implement a resolver](#implementing-a-resolver) of inline content.
3. [Register the resolver](#registering-a-resolver) within the `DeliveryClient` instance.
4. [Retrieve content](#retrieving-rich-text-content) of a Rich text element.

For example, let's say you want to add YouTube videos to your article. In such case, you would need a content type *YouTube video* with a single Text element for the *Video ID*.

To learn more about content items and components in rich text, see our [API Reference](https://developer.kenticocloud.com/v1/reference#linked-content).

## Defining a content type model

First, you need to define a strongly typed model of the *YouTube video* content type. For more information about models, see [Working with strongly typed models](https://github.com/Kentico/delivery-sdk-net/wiki/Working-with-Strongly-Typed-Models-(aka-Code-First-Approach)). 

For example, a model for the *YouTube video* can look like this:

```csharp
namespace DancingGoat.Models.ContentTypes
{
    public class YoutubeVideo
    {
        public string VideoId { get; set; }
    }
}
```

You will also want to register your new model in your implementation of the [ICodeFirstTypeProvider](https://github.com/Kentico/delivery-sdk-net/blob/master/KenticoCloud.Delivery/CodeFirst/ICodeFirstTypeProvider.cs) interface. See an example in our [sample application](https://github.com/Kentico/cloud-sample-app-net/blob/master/DancingGoat/Models/ContentTypes/CustomTypeProvider.cs).

```csharp
      ...
      case "youtube_video":
          return typeof(YoutubeVideo);
      ...
```

 > **Tip**: To save time, you can use the [Kentico Cloud .NET code generator](https://github.com/Kentico/cloud-generators-net) and have the strongly typed models of your project's content types generated for you.

## Implementing a resolver

Your resolver must implement the `IInlineContentItemsResolver` interface, which defines the `Resolve()` method for resolving components and linked items to HTML markup.

**Note**: Make sure the resolver returns a valid HTML5 fragment. Providing an invalid HTML5 fragment can cause the item or component to be rendered incorrectly.

```csharp
// Sample resolver implementation
public class YoutubeVideoResolver : IInlineContentItemsResolver<YoutubeVideo>
    {
        public string Resolve(ResolvedContentItemData<YoutubeVideo> data)
        {
            return
                $"<div><iframe type=\"text/html\" width=\"640\" height=\"385\" style=\"display:block; margin: auto; margin-top:30px ; margin-bottom: 30px\" src=\"https://www.youtube.com/embed/{data.Item.VideoId}?autoplay=1\" frameborder=\"0\"></iframe></div>";
        }
    }
```

If the resolver or the content item itself is not available, the object reference is replaced by an empty string (in a live environment) or an appropriate error message (in a preview environment).

When are content items available?

* For live environment, a content item is available when published, and unavailable when deleted or unpublished.
* For preview environment, a content item is available when it exists in the project inventory, and unavailable when deleted.

Components are always available, as they are an integral part of their Rich text element.

## Registering a resolver

Once you implement the resolver, you need to register it in the `DeliveryClient`.

```csharp
using KenticoCloud.Delivery;
using KenticoCloud.Delivery.InlineContentItems;

...

// Instantiates the Delivery Client
DeliveryClient client = new DeliveryClient("975bf280-fd91-488c-994c-2f04416e5ee3");

// Registers inline content item resolver for the 'Youtube video' type
client.InlineContentItemsProcessor.RegisterTypeResolver(new YoutubeVideoResolver());

// Registers strongly typed models
client.CodeFirstModelProvider.TypeProvider = new CustomTypeProvider();
```

### Custom default resolver

If you need to customize the application behavior for cases when no resolver exists for the type of linked items, you need to implement a resolver for the `object` type and register it as the default resolver.

```csharp
// Sample default resolver
public class MyDefaultResolver : IInlineContentItemsResolver<object>
{
    public string Resolve(ResolvedContentItemData<object> data)
    {
            return "Content not available.";
    }
}

...

// Registers a custom resolver as the default resolver
client.InlineContentItemsProcessor.DefaultResolver = new MyDefaultResolver();
```

## Retrieving Rich text content

Now, when you retrieve content of a Rich text element via a strongly typed property, content items or components based on the *Youtube video* type will be resolved correctly.

```csharp
// Retrieves the 'Coffee beverages explained' article
DeliveryItemResponse response = await client.GetItemAsync<Article>("coffee_beverages_explained");
Article article = response.Item;

// Retrieves text from the 'body_copy' Rich text element
string articleBody = article.BodyCopy;
```

The HTML output of your content item resolver is now included in the Rich text.

```html
<div><iframe type=\"text/html\" width=\"640\" height=\"385\" style=\"display:block; margin: auto; margin-top:30px ; margin-bottom: 30px\" src=\"https://www.youtube.com/embed/wZZ7oFKsKzY?autoplay=1\" frameborder=\"0\"></iframe></div>
```

![Analytics](https://kentico-ga-beacon.azurewebsites.net/api/UA-69014260-4/Kentico/delivery-sdk-net/wiki/String-based-rendering-of-linked-items-in-Rich-text?pixel)
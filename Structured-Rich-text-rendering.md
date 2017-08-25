## Introduction

This information applies to Rich text model properties typed as `IRichTextContent`. In case you are using `string` data model, see [String-based rendering of modular content items in Rich text](String-based-rendering-of-modular-content-items-in-Rich-text). 

You can influence which approach to use by [applying](https://github.com/Kentico/cloud-generators-net#parameters) the `--structuredmodel` parameter during model generation.

## Structured Rich text data model

`IRichTextContent` provides a list of blocks of one of the following types:
* `IInlineImage`
* `IHtmlContent`
* `IInlineContentItem`

By iterating over the blocks, you can render the Rich text content.

## Rich text rendering in MVC

For rendering of rich text in MVC, you can use the standard approach with `Html.DisplayFor(model => model.RichTextProperty)`.

Individual blocks are rendered with their default HTML representation which matches the content provided by the Delivery API.

You can provide display templates for the following block types:
* Modular content items (required) - Display template named `<ModelTypeName>.cshtml` where model type name is based on the modular content item type, e.g. `Tweet.cshtml`
* Inline images (optional) - Display template named `InlineImage.cshtml`

Display templates can be provided to all MVC Controllers through the Shared folder, or relatively based on the current controller.
## The Code Generator

Of course, you don't have to generate your strong types manually. We've created a simple but powerful command-line generator.

You can use it either manually, in a pre-build event or as part of your complex continuous integration process.

The [generator](https://github.com/Kentico/kontent-generators-net "generator") is open source and available on GitHub (as well as the [.NET SDK](https://github.com/Kentico/delivery-sdk-net ".NET SDK")). Just download the .exe file and run:

`KontentModelGenerator.exe --projectid "<projectid>" [--namespace "<custom-namespace>"] [--outputdir "<output-directory>"] [--withtypeprovider]`

The following is a real-world example of our [MVC sample app](https://github.com/Kentico/kontent-sample-app-net/) …

`KontentModelGenerator.exe --projectid "975bf280-fd91-488c-994c-2f04416e5ee3" --namespace "DancingGoat.Models" --outputdir "C:\Users\jan.lenoch\Source\Repos\kontent-sample-app-net\DancingGoat\Models\ContentTypes" --withtypeprovider`

This is what it produces:

![](https://us.v-cdn.net/6029479/uploads/editor/om/9m0zsikrmtaw.png "")

![](https://us.v-cdn.net/6029479/uploads/editor/ow/apet6zu6a451.png "")

The utility connects to the public API endpoint for content types, fetches the names, code names, content elements, their types etc. It's easy; you don't even have to provide any credentials since the endpoint is public.

### What Types Does It Produce

The following table shows all Kentico Kontent element types with their corresponding .NET types.

| **Content Type** | **.NET Type** |
|-----------------|-----------------------------------|
| Text | `string` |
| Rich text | `string` |
| Number | `decimal?` |
| Multiple choice | `IEnumerable` of `MultipleChoiceOption` |
| Date & time | `DateTime?` |
| Asset | `IEnumerable` of `Asset` |
| Modular content | `IEnumerable` of `object` |
| Taxonomy | `IEnumerable` of `TaxonomyTerm` |
| URL slug  | `string` |

All generated classes are partial. If you extend them in separate files, you can re-generate the original ones without worrying about losing your code.

### The Type Provider

The `--withtypeprovider` option makes the generator also produce a simple class that maps code names of content types to the generated .NET types. Like so:

	switch (contentType)
	{
		case "about_us":
			return typeof(AboutUs);
		case "accessory":
			return typeof(Accessory);
		…
	}

The important point is that you can override this simple logic with your own one.

As an example, you can create several Kentico Kontent content types that don't necessarily need separate .NET types. You can name these content types with some prefix (like 'Aggregated') and return the common .NET type for all of them:

	if (contentType.StartsWith("Aggregated"))
	{
		return typeof(SomeAggregateType)
	}

You can mix and match to your liking.

Unless you wish to get goodies explained in [part 4](https://github.com/Kentico/delivery-sdk-net/wiki/Strong-Types-Explained---Why-the-Runtime-Typing), you can omit the `--withtypeprovider` option altogether. This way you can rely on automatic matching (codenames converted to [PascalCase](https://msdn.microsoft.com/en-us/library/x2dbyw72(v=vs.71) "PascalCase")).

### Wrapping Up

In this part of the series, we've explained why strong types for content items are so important. Literally, all of the goodness of .NET comes to life with strong types. Also, we've covered how quickly you can generate (and re-generate) code for strong types using the code generator utility.

What about you? Do you like the idea of strongly typed content? In which situations do you use strongly typed content? Is there anything you miss in the article, the code generator or in the overall concept of strongly typed content? Let us know in the comments below!

Now, let's continue to the [part 2](https://github.com/Kentico/delivery-sdk-net/wiki/Strong-Types-Explained---Usage) that covers how easily you can use strong typing.

![Analytics](https://kentico-ga-beacon.azurewebsites.net/api/UA-69014260-4/Kentico/delivery-sdk-net/wiki/Strong-Types-Explained---Code-Generator?pixel)

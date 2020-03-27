In one of our first [webinars](https://www.youtube.com/watch?v=9dae0R3pkEo&feature=youtu.be "webinars"), we showed how easy it was to display Kentico Kontent content in .NET MVC sites using the [Delivery .NET SDK](https://github.com/Kentico/delivery-sdk-net "Delivery .NET SDK").

Now, let me be informal for a moment: We've made the .NET developers' experience way sexier! We've introduced strong types and the automatic typing at runtime.

In .NET, most of the time you want strong types. Why?

* Your code knows what content item has what elements, of what kind.
* You can use [generic strongly typed collections](http://www.techrepublic.com/article/take-advantage-of-strongly-typed-collection-classes-in-net/ "generic strongly typed collections").
* Most bugs can be revealed early as you write code or at compile-time, not at runtime.
* You get [IntelliSense](https://docs.microsoft.com/en-us/visualstudio/ide/using-intellisense "IntelliSense") support.
* You name it …

Moreover, the sweetest spot lies in ASP.NET MVC. Why?

* You can have [strongly typed views](https://docs.microsoft.com/en-us/aspnet/mvc/overview/views/dynamic-v-strongly-typed-views "strongly typed views").
* You can scaffold views according to the models.
* You can use powerful [data annotations](https://docs.microsoft.com/en-us/aspnet/mvc/overview/older-versions/mvc-music-store/mvc-music-store-part-6 "data annotations"), [display templates](http://bradwilson.typepad.com/blog/2009/10/aspnet-mvc-2-templates-part-1-introduction.html "display templates"), and [HTML helpers](https://docs.microsoft.com/en-us/aspnet/mvc/overview/older-versions-1/views/creating-custom-html-helpers-cs "HTML helpers").
* In .NET Core MVC you can use [tag helpers](https://docs.microsoft.com/en-us/aspnet/core/mvc/views/tag-helpers/intro "tag helpers").
* You can [test your presentation code](https://docs.microsoft.com/en-us/aspnet/mvc/overview/older-versions-1/unit-testing/creating-unit-tests-for-asp-net-mvc-applications-cs "test your presentation code") reliably.

In this short series of articles, we'll explain how you can use strong types at best.
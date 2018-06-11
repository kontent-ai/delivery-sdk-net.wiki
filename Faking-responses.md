If you need to instantiate `Delivery*Response`, `ContentItem`s, or your custom strongly-typed models with custom data (e.g. when you don't want to connect to the Delivery service directly from your unit tests), you may want to inject a your own instance of `HttpClient` to the `DeliveryClient`.


First, you need to fake `HttpMessageHandler`. The method is well described at [StackOverflow](https://stackoverflow.com/questions/22223223/how-to-pass-in-a-mocked-httpclient-in-a-net-test/22264503#22264503). We recommend using [RichardSzalay.MockHttp](https://www.nuget.org/packages/RichardSzalay.MockHttp/) NuGet package:

```
// Arrange
var mockHttp = new MockHttpMessageHandler();
mockHttp.When("https://deliver.kenticocloud.com/*").Respond("application/json", "<desired json>");
```

Then you create an instance of `HttpClient`:
```
var httpClient = mockHttp.ToHttpClient();
```
And finally, inject it to the `DeliveryClient`:
```
DeliveryClient client = new DeliveryClient(Guid.NewGuid().ToString()) { HttpClient = httpClient };
```
You can see the whole example [here](https://github.com/Kentico/delivery-sdk-net/blob/master/KenticoCloud.Delivery.Tests/FakeHttpClientTests.cs).

[![Analytics](https://ga-beacon.appspot.com/UA-69014260-4/Kentico/delivery-sdk-net/wiki/Faking-responses?pixel)](https://github.com/igrigorik/ga-beacon)


The `PostmarkClient` allows you to search and process bounces from email that you send through the Postmark API.

#### Get Delivery Stats:

```csharp
var client = new PostmarkClient("<server token>");

var deliveryStats = await client.GetDeliveryStatsAsync();
```

#### Get Bounces:

```csharp
var client = new PostmarkClient("<server token>");

var bounces = await client.GetBouncesAsync();
```

#### Get Bounce Dump:

```csharp
var client = new PostmarkClient("<server token>");

var bounceId = 42;
var bounceDump = await client.GetBounceDumpAsync(bounceId);
```

#### Activate a Bounce:

```csharp
var client = new PostmarkClient("<server token>");

var bounceId = 42;
var bounceActivationStatus = await client.ActivateBounceAsync(bounceId);
```

#### Get Bounce Tags:

```csharp
var client = new PostmarkClient("<server token>");
var bounceTags = await client.GetBounceTagsAsync();
```
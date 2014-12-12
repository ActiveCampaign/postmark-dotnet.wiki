You can retrieve Open Events for emails that you send through Postmark with the `PostmarkClient` class.

#### Get Open Events for Filtered Messages:

```csharp
var client = new PostmarkClient("<server token>");

// You may filter on sent messages based on many optional parameters
// In this example, we're getting the first 100 open events for messages
// Sent to "customer@example.com"
var filteredOpenEvents = await client
	.GetOpenEventsForMessagesAsync(0,100,"customer@example.com");
```

#### Get Open Events for a Single Message:
```csharp
var client = new PostmarkClient("<server token>");

var messageId = "sent message id";
var messageDetail = await client
	.GetOpenEventsForMessageAsync(messageId);
```





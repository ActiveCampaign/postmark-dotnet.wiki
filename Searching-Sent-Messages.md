You can search for messages that you have previously sent using Postmark with the `PostmarkClient` class.

#### Get Sent Messages Matching Criteria:

```csharp
var client = new PostmarkClient("<server token>");

var matchedSentMessages = await client
    .GetOutboundMessagesAsync(
        0, 100, "customer@example.com", "support@example.com",
        "onboarding-message", "Welcome to the best service ever!");
```

#### Get Sent Message Detail:

```csharp
var client = new PostmarkClient("<server token>");

var messageId = "sent message id";
var messageDetail = await client
	.GetOutboundMessageDetailsAsync(messageId);
```

#### Get Sent Message Dump:

```csharp
var client = new PostmarkClient("<server token>");

var messageId = "sent message id";
var messageDump = await client
	.GetOutboundMessageDumpAsync(messageId);
```
#### Postmark Templates Overview

Before trying to send email using Postmark Templates from .net, we recommend [reviewing how the Postmark Templates feature works](http://support.postmarkapp.com/article/786-using-a-postmark-starter-template).

#### Sending Using a Template

1) Create a Template. This can be done via the API, or using our editor from a server dashboard at [https://postmarkapp.com](https://postmarkapp.com). Each template created is assigned an `Id`, this will be used when sending a templated email:

2) Create a message object, assigning a `TemplateModel`

```csharp
var message = new TemplatedPostmarkMessage();

// Set normal message properties:
message.From = "sender@example.com";
message.To = "recipient@example.com";

// Set which template should be used for this email.
message.TemplateId = <Template Id from Step 1>;

// These are the values that will be merged with your template
// You can use a POCO, or Dictionary<Key,Value> here.
// You **cannot** use scalar values or collections for TemplateModel 
// (though they can be used _inside_ of a model.)
message.TemplateModel = new {
    Name = "Johnny"
    Company = "Wildbit"
}
```

3) Finally, send the email: 
```csharp
var client = new PostmarkClient("<server token>");
await client.SendMessageAsync(message);
```
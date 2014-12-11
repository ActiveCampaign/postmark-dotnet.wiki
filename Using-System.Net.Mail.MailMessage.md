On plaforms that include the `System.Net.Mail` assembly, you may make use the system-provied `MailMessage` class to compose messages.

``` csharp
string to = "Some User <someone@example.com>";
string from = "Another User <someone_else@example.com>";
var mailMessage = new System.Net.MailMailMessage(from, to);
mailMessage.Subject = "Sending with Dotnet!";
mailMessage.Body = "Test Message";
```

The `PostmarkMessage` class accepts a `MailMessage` object as a constructor parameter:

``` csharp 
	var postmarkMessage = new PostmarkMessage(mailMessage);
```

After you have acquired the `postmarkMessage` object, you may send it using the `PostmarkClient` as described on the [Sending-text-and-html-emails](Sending-text-and-html-emails) wiki article.

*Note: In the 2.x library, you can send a `MailMessage` using the `PostmarkClient` without first converting it to a `PostmarkMessage`.*
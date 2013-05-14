You may add custom smtp headers to any message. These may be useful for parsing messages later or for special use cases with your application.

    var message = new PostmarkMessage();`

    message.To = "someone@someplace.com";
    message.Cc = "someoneelse@someplace.com";
    message.Subject = "Custom Headers!";
    message.Textbody = "Some plain text";
    message.From = "you@yourdomain.com";
    message.Headers = new NameValueCollection { { "CUSTOM-HEADER", "value" } },

    var newClient = new PostmarkClient("server_token");

    var response = newClient.SendMessage(message);

Usually header names are in the form "X-Custome-Header".
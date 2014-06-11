Sending plain text or html email messages with the Postmark API is quite simple.

## Sending a plain text message
First, let's create our PostmarkMessage object.

`var message = new PostmarkMessage();`

We can now add recipients to the To, CC, and BCC fields as needed.

    message.To = "someone@someplace.com";
    message.Cc = "someoneelse@someplace.com";
    message.Subject = "A fun test email!";
    message.Textbody = "Some plain text";
    message.From = "you@yourdomain.com";

We'll need a PostmarkClient object in order to send our message.

`var newClient = new PostmarkClient("server_token");`

Now we're ready to send our message.

`var response = newClient.SendMessage(message);`

If there was a problem sending your message to the API, the error message will be contained in the `response` object. Note: When sending messages in this fashion, you may only add one address to each of the To, CC, and BCC fields.

## Sending an html message
To send an html-based email, simply add the HtmlBody field to the PostmarkMessage object.

`message.HtmlBody = "<h1>Hello!</h1>";`

## Tracking Opens
By setting TrackOpens to `true` we can use Postmark's [open tracking](http://developer.postmarkapp.com/developer-build.html#open-tracking) feature.

`message.TrackOpens = true;`
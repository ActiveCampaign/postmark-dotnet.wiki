By setting TrackOpens to `true` we can use Postmark's [open tracking](http://developer.postmarkapp.com/developer-build.html#open-tracking) feature.


## Sending a message with OpenTracking turned on
First, let's create our PostmarkMessage object.

`var message = new PostmarkMessage();`

We can now add recipients to the To, CC, and BCC fields as needed.

    message.To = "someone@someplace.com";
    message.Cc = "someoneelse@someplace.com";
    message.Subject = "A fun test email!";
    message.HtmlBody = "<html><h1>hello</h1></html>";
    message.From = "you@yourdomain.com";
    message.TrackOpens = true;

`var newClient = new PostmarkClient("server_token");`

Now we're ready to send our message.

`var response = newClient.SendMessage(message);`

If there was a problem sending your message to the API, the error message will be contained in the `response` object. Note: When sending messages in this fashion, you may only add one address to each of the To, CC, and BCC fields.

## Sending an html message
To send an html-based email, simply add the HtmlBody field to the PostmarkMessage object.

`message.HtmlBody = "<h1>Hello!</h1>";`

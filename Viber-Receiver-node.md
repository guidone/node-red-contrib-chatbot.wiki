In order to create a chatbot in Viber, you have to register at the parters site [here](http://partners.viber.com), then click on _"Create Bot account"_.
Fill in the form then the copy the **access token**.

Like other platforms, Viber requires a callback URL (web hook) to send the notifications to and must be accessible from internet (not just your local network), in order to test in your local environment, you can use ngrok to createa bridge between a public address and your local instance of **RedBot**:

```
ngrok http localhost:1880
```
You should get something like

![ngrok](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/facebook-1.png)

Grab the https address you get, something like https://123123.ngrok.io, this is the base url that points back to your **Node-RED** instance.

The callback is

```
http://youraddress.ngrok.io/redbot/viber
```

A Viber bot needs at least the access token and a working web hook in order to work. Note that unless other platform that requires a callback (like Slack or Facebook Messenger), the web hook is required in the configuration of the 

image

It should be someting like _https://abc12345.ngrok.io_.
Now create a new Viber configuration for DEV and fill in the access token and the webhook url **https://abc12345.ngrok.io**_/redbot/viber_ (replace the bold part of this URL with your forwarding https address) 
 
Setting up a **Facebook Messenger** bot is quite tricky since Facebook API talks to Red-Node via a https callback (a self signed certificate is not enough). It also requires a verify token that makes the whole process non linear and confusing.
We'll use **ngrok** to create a https tunnel for our local Node-RED instance. Install it, then open a shell window and run
```
ngrok http 127.0.0.1:1088
```

image1

Grab the https address you get, something like https://123123.ngrok.io, this is the base url of the Facebook callback (update: now the Facebook web hook is mounted on the same address/port of Node-Red),

The callback is
```
http://youraddress.ngrok.io/redbot/facebook
```
Replace the hostname in bold with what you got above.
Start here create a new Facebook app

image2

Then click on _"get started with Messenger"_. Your Facebook app must be connected to a Facebook page, select one from the drop down menu (or create one if you don’t have any) and confirm, that will create a new access token

image3

Copy this value as well as the app secret that you find in the _"dashboard"_ section. Don’t close this page yet and open Node-Red.
Add a new `Facebook Receiver Node`, then open the configuration of the node and fill up form with the access token and app secret you got before, then give a name to this configuration for your convenience and specify the verify token: this is an arbitrary string, you can put here whatever you like, just remember it you’ll need in the next step.

image4

Save your node and switch back to the Facebook App configuration page, click on _"Setup webhooks"_

image5

Copy the callback url you got before and the arbitrary verify token you put in **Node-RED**, don’t forget to check _"messages"_.
Click on “Verify and Save”, if you don’t get any error means Facebook is able to contact your Node-RED instance and everything is ok.
If you get an error means that you have used wrong parameters (access token, app secret, etc) or, for some reason, Facebook APIs cannot reach the your callback url.
To exclude the second option and be sure that your Node-RED instance works correctly, grab your ngrok url and open this address
```
http://youraddress.ngrok.io/redbot/facebook/test
```
If you get an _"ok"_ then **Node-RED** is up and running.
In order test if it works: connect a `Debug Node` to the `Facebook Receiver Node`, then open the Facebook page selected before (when the access token was generated), click on the _"Message"_ button and type something, then check the console. 

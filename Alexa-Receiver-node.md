Open the [Alexa Developer Console](https://developer.amazon.com/alexa/console/ask) and create a new **skill**:

example-alexa-1

Be sure to select the _custom_ model and _Start from scracth_ in the following step.

Then you have to pickup the invocation name, it the name of your chatbot that will answer to sentences like _"Alexa, ask my-chatbot-name to ..."_.

Alexa needs a callback to send the requests to: it must be a https endpoint (a self signed certificate it's not enough). For testing we'll use **ngrok** to create a https tunnel for our local **Node-RED** instance. Install it, then open a shell window and run

```
ngrok http 127.0.0.1:1880
```
You should get something like

![ngrok](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/facebook-1.png)

Grab the https address you get, something like _https://123123.ngrok.io_, this is the base url that points back to your **Node-RED** instance.

The callback is

```
http://youraddress.ngrok.io/redbot/alexa
```

This callback should fill the field _Default region_ in the _Endpoint_ session

example-alexa-2


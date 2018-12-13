Open the [Alexa Developer Console](https://developer.amazon.com/alexa/console/ask) and create a new **skill**:

![Example 1](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/Alexa-Speech-node/example-alexa-1.png)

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

![Example 2](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/Alexa-Speech-node/example-alexa-2)

We're ready to create the first simple flow:

![Example 3](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/Alexa-Speech-node/example-alexa-3)

Note: the Alexa Receiver node configuration doesn't need any particular configuration (no tokens or secret key like other chatbots), for testing the default one is ok.

Now switch to the test page from the menu and type

```
start my-chatbot-name
```

you should hear the answer defined in the [[Speech node|Alexa-Speech-node]] and see in the console the [[events|Events]] of type _start_

![Example 4](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/Alexa-Speech-node/example-alexa-4)
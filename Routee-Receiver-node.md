Create an [account on Routee](https://www.routee.net) (you'll need to verify a mobile number to proceed).
Once subscribed go to **Applications** and grab the _application id_ and the _app secret_:

![Application id and secret](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/routee-1.png)

Puth these two in the configuration panel of the `Routee Sender`, a valid access token will be generated at every session and refreshed in case it expires. 
To be able to receive SMS messages it's necessary to get a number, go in **Numbers** then **Rent a Number** and pick up one.  

**Routee** sends notification of incoming messages with a callback, use [ngrok](https://ngrok.com/) to expose your development instance of **Node-RED** to a public address, open a **Terminal** window and

```
ngrok http localhost:1880
```

You should get something like this

![Open ngrok in Terminal window](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/example-twilio-1.png)

The address _https://*.nkrok.io_ is the public URL that points back to your development machine.

Open the **My Numbers** and click on edit, then set the callback URL to the _ngrok_ address _https://abcd1234.nkrok.io/redbot/routee_ 

![Edit Number](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/routee-2.png)

Also don't forget to fill the _Sender Number_ (the **Routee** number you bought in the first step) in order to catch the answer messages from the chatbot's users.
To verify that everything is working fine, try a simple flow to send out an SMS

![Send SMS](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/routee-3.png)

In the [Conversation node](https://github.com/guidone/node-red-contrib-chatbot/wiki/Conversation-node) set the _chatId_ with the recipient's phone number (complete with the international prefix).

In order to have multiple **Routee** chatbots running on the same **RedBot** instance it's necessary to have different endpoints for each chatbot: enable _"Support Multiple Chatbots"_ and choose a different path for each of the chatbots (the same address, for example _https://abcd1234.nkrok.io/redbot/routee/my-chatbot-1_) must be set in the _"My Numbers"_ section in the **Routee** control panel

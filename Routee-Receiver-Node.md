Create an [account on Twilio](https://www.twilio.com/try-twilio) (you'll need to verify a mobile number to proceed).
In order to create a SMS service you have to buy a **Twilio** phone number (any country is fine).

**Twilio** sends notification of incoming messages with a callback, use [ngrok](https://ngrok.com/) to expose your development instance of **Node-RED** to a public address, open a **Terminal** window and

```
ngrok http localhost:1880
```

You should get something like this

![Open ngrok in Terminal window](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/example-twilio-1.png)

The address _https://*.nkrok.io_ is the public URL that points back to your development machine.

First go to the [Messaging services](https://www.twilio.com/console/sms/services) section, create a new service and pick up _"Chatbot/Interactive 2-way"_ from the drop down menu.
Associate the **Twilio** number to this new service

![Associate number](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/example-twilio-2.png)

Then check the _"Process inbound message"_ and fill it using the **ngrok** address from the **Terminal** window, it should be something like

![Associate number](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/example-twilio-3.png)

Now switch to **RedBot** and create a connection for the `Twilio Sender node`: the **Accound SID** and **Auth Token** will be requested, you'll find both in the **Twilio**'s _Dashboard_

![Associate number](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/example-twilio-4.png)

Also don't forget to fill the _Sender Name_ (the **Twilio** number you bought in the first step).
To verify that everything is working fine, try a simple flow to send out an SMS

![Associate number](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/example-twilio-5.png)

In the [Conversation node](https://github.com/guidone/node-red-contrib-chatbot/wiki/Conversation-node) set the _chatId_ with the recipient's phone number (complete with the international prefix). 

* Be sure that the international prefix of recipient phone number is included in the [Geographic Permissions](https://www.twilio.com/console/sms/settings/geo-permissions).

* Two way communications with SMS is possible if the bought number is local to the recipient number (i.e. you need to buy an Italian number to be able to answer chat with an Italian number) otherwise the message will have the recipient _"InfoSMS"_

* You will need to upgrade your account to avoid the message _"Sent from your Twilio trial account"_
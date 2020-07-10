**Warning: this doc is outdated due to some breaking changes in Slack API. Refactoring is under development**

In order to use all **RedBot** functionalities with **Slack**, it's necessary to create a _Slack App_. Go [here](https://api.slack.com/apps) and create a new one

![Create App](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/slack-tutorial-1.png)

**Slack** API talks to **Red-Bot** via a https callback (a self signed certificate is not enough). 
We'll use [ngrok](https://ngrok.com/) to create a https tunnel for our local **Node-RED** instance. Install it, then open a shell window and run

```
ngrok http 3001
```

You should get something like

![ngrok](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/facebook-1.png)

Grab the https address you get, something like _https://123123.ngrok.io_, this is the base url that points back to your **Node-RED** instance.

PS. _Slack API_ libraries are not compatible with the stack of middlewares used by **Node-RED**, for this reason the **Slack** webhooks in **RedBot** run in a separate _Express_ server on a different port (the default one in 3001).
Keep in mind that in production it's needed to open the firewall in order to expose this port.

Next attach a chat bot to the app

![Attach Bot](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/slack-tutorial-2.png)

































------ 
Select the name of the chatbot

![Attach Bot](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/slack-tutorial-3.png)
 
Then install the app in your **Slack** in your workspace (the _"Install App"_ link on the left)

![Install App](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/slack-tutorial-4.png)

and finally get the chatbot **token** to use in the **RedBot** configuration panel

![Get The Bot Token](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/slack-tutorial-5.png)

You can now start working with your chatbot. 
Slack requires a secure URL as webhook  





Now use this address in the _"Request URL"_ field in _"Interactive Components"_ section

![Get The Bot Token](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/slack-tutorial-6.png)

`Slack Receiver` and `Slack Sender` have a double bot configuration for _development_ and _production_. By default is used the _development_ configuration. To use _production_ configuration, edit **Node-RED** settings file (_settings.js_) and set the _environment_ global variable to _"production"_. See [[here|Deploying-RedBot]] for more details.

**RedBot** also supports **Slack** events. In order to receive them, events must be enable in the _"Event subscription section"_ of in the app dashboard: for the _"Request URL"_ use the same endpoint used for interactive buttons (i.e. `http://youraddress.ngrok.io/redbot/slack`),  **Slack** will verify the callback URL, so **RedBot** (and **ngrok** if it's used in development) must be up and running to setup correctly the URL.
Finally select the events the chatbot should listen to using the comboboxes.
In chatbot use the [[Rules node||Rules-node]] to check for incoming events (the payload of the event will be in `msg.payload`) and use the [[Support table node||Support-table]] to see the list of supported events.
In order to use all **RedBot** functionalities with **Slack**, it's necessary to create a _Slack App_. Go [here](https://api.slack.com/apps) and create a new one

![Create App](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/slack-tutorial-1.png)

Next attach a chat bot to the app

![Attach Bot](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/slack-tutorial-2.png)

Select the name of the chatbot

![Attach Bot](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/slack-tutorial-3.png)
 
Then install the app in your **Slack** in your workspace (the _"Install App"_ link on the left)

![Install App](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/slack-tutorial-4.png)

and finally get the chatbot **token** to use in the **RedBot** configuration panel

![Get The Bot Token](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/slack-tutorial-5.png)

`Slack Receiver` and `Slack Sender` have a double bot configuration for _development_ and _production_. By default is used the _development_ configuration. To use _production_ configuration, edit **Node-RED** settings file (_settings.js_) and set the _environment_ global variable to _"production"_. See [[here|Deploying-RedBot]] for more details.

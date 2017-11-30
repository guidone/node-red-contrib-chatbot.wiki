In order to use all RedBot functionalities with Slack, it's necessary to create a Slack App. Go [here](https://api.slack.com/apps) and create a new one

![Create App](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/slack-tutorial-1.png)

Next you have to attach a chat bot to the app

![Attach Bot](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/slack-tutorial-2.png)

Select the name of the chatbot. Pay attention to the bot name in the **RedBot** configuration, **must be the same bot name here** (otherwise and endless loop may occur while sending a file to the chatbot).

![Attach Bot](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/slack-tutorial-3.png)
 
Then install the app in your Slack in your workspace (the "Install App" link on the left)

![Install App](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/slack-tutorial-4.png)

and finally you get the Chat bot **token** to use in the **RedBot** configuration panel

![Get The Bot Token](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/slack-tutorial-5.png)

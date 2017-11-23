Creating a chatbot in **Telegram** is very easy, since it allows polling in order to to receive messages, it doesn't required a callback url and a https certificate (like **Facebook Messenger**)

**Telegram** is really coherent and you have to use a chat bot to create a chatbot. Connect to **@BotFather** and type `/newbot`, then in the next two steps give the bot a name and username (this will be the real unique address of your chatbot), you’ll get something like this for **@my_new_chat_bot**

![Telegram create chatbot](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/telegram-token.png)

Copy and paste the access token. For more information [read here](https://core.telegram.org/bots#6-botfather).
Then open your Node-RED and add a Telegram Receiver, in the configuration panel, add a new bot and paste the token

![Paste Telegram token](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/telegram-token-2.png)

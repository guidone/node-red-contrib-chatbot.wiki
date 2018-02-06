Creating a chatbot in **Telegram** is very easy, since it allows polling in order to to receive messages, it doesn't required a callback url and a https certificate (like **Facebook Messenger**)

**Telegram** is really coherent and you have to use a chat bot to create a chatbot. Connect to **@BotFather** and type `/newbot`, then in the next two steps give the bot a name and username (this will be the real unique address of your chatbot), you’ll get something like this for **@my_new_chat_bot**

![Telegram create chatbot](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/telegram-token.png)

Copy and paste the access token. For more information [read here](https://core.telegram.org/bots#6-botfather).
Then open your Node-RED and add a Telegram Receiver, in the configuration panel, add a new bot and paste the token

![Paste Telegram token](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/telegram-token-2.png)

`Telegram Receiver` and `Telegram Sender` have a double bot configuration for _development_ and _production_. By default is used the _development_ configuration. To use _production_ configuration, edit **Node-RED** settings file (_settings.js_) and set the _environment_ globoal variable to _"production"_.

```
{
  // ...
  functionGlobalContext: {
    environment: 'development',
    // ...
  }
}
```

In this way the same Node-RED project (the same git repository) will work in two  
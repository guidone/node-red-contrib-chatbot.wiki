The next step is to create a chat bot, I recommend to use Telegram since the setup it’s easier ( Telegram allows polling to receive messages, Facebook requires a https callback and a valid https certificate).
Telegram is really coherent and you have to use a chat bot to create a chatbot. Connect to **@BotFather** and type **/newbot**, then in the next two steps give the bot a name and username (this will be the real unique address of your chatbot), you’ll get something like this for **@my_new_chat_bot**



Copy and paste the access token. For more information read here.
Then open your Node-RED and add a Telegram Receiver, in the configuration panel, add a new bot and paste the token


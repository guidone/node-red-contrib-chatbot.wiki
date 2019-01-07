First [create and account](https://discordapp.com/register) on **Discord**: this will create a new **Discord** server, name it with something like _"RedBotTest"_.

Next [create the bot application](https://discordapp.com/developers/applications) and grab the _clientId_

![Create Application](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/discord-1.png)

Then switch to the section _"Bot"_ and click on _"Add Bot"_, grab here the _token_

![Add Bot](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/discord-2.png)

Now switch to Node-RED and create a new connection in the `Discord Receiver node`, fill-in the _clientId_ and _token_, then click on the _"Authorize Application Bot"_ button: this will open a popup that will authorize your application with the previously created server (_"RedBotTest"_).

Once authorized the bot will appear on the online roster of the **Discord** app, direct message the bot to start interacting.
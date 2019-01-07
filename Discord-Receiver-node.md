First [create and account](https://discordapp.com/register) on **Discord**: this will create a new **Discord** server, name it with something like _"RedBotTest"_.

Next [create the bot application](https://discordapp.com/developers/applications) and grab the _clientId_

discord-1.png

Then switch to the section "Bot" and click on "Add Bot", grab here the _token_

discord-2.png

Now switch to Node-RED and create a new connection in the `Discord Receiver node`, fill-in the _clientId_ and _token_, then click on the "Authorize Application Bot" button: this will open a popup that will authorize your application with the previously created server (_"RedBotTest"_).

Once authorized the bot will appear on the online roster of the **Discord** app, direct message the bot to start interacting.

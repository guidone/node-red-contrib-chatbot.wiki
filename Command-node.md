This node is deprecated use the [[Rules node|Rules-node]] 

Listen for _Telegram_-like commands, for example <code>/my-command</code>

The node pass through the message to the output only if the message content equals the command.
  
In **Telegram** are available shortcuts for commands (can be defined in <code>@BotFather</code>).

Messages that starts with `/` are not parsed by nodes like `Listen node` and `Rivescript node`.

**Slack:** When the user executes a command in the **Slack** client a callback is triggered to the **Node-RED** server. Commands must be defined in the [Slack API](http://api.slack.com), as _Request URL_ use the address `https://my-node-red-server.com/redbot/slack/command` (an _https_ address is required, in development mode use **ngrok** `https://123466.ngrok.io/redbot/slack/command`)  

![Telegram](https://img.shields.io/badge/platform-Telegram-blue.svg?colorB=7cbaea)
![Slack](https://img.shields.io/badge/platform-Slack-green.svg)
![Facebook](https://img.shields.io/badge/platform-Facebook-blue.svg)
![Smooch](https://img.shields.io/badge/platform-Smooch-orange.svg)
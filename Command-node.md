Listen for Telegram-like commands, for example <code>/my-command</code>

The node pass through the message to the output only if the message content equals the command.
  
In **Telegram** are available shortcuts for commands (can be defined in <code>@BotFather</code>).
In **Slack** commands in the form `/my_command` are used in a different way.

Messages that starts with `/` are not parsed by nodes like `Listen node` and `Rivescript node`.

![Telegram](https://img.shields.io/badge/platform-Telegram-blue.svg?colorB=7cbaea)
![Facebook](https://img.shields.io/badge/platform-Facebook-blue.svg)
![Smooch](https://img.shields.io/badge/platform-Smooch-orange.svg)
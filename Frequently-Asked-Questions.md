### Duplicated messages after deploying some changes (all platforms)

When deploying always select _"Full deploy"_.

### Function .chat() is not defined

The method `.chat()` is only available in Node-RED messages coming from a Receiver node (Telegram, Slack, etc) or a `Conversation node`. 
A very common mistake is, for example, trying to manipulate the chat context in a `Function node` _before_ the `Conversation node`.

### I got "Darn – that didn’t work. Only Slack Apps can add interactive elements to messages." with Slack
Some nodes (like dialogs and inline buttons) requires a Slack app to work properly, be sure to follow [[this tutorial|Slack-Receiver-node]] to create the Slack bot.

### Using Debug node or console.log in Discord breaks everything
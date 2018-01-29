**This node is deprecated, use the [[rules node|Rules-node]]**.

Control the flow based on the topic. Use the topic to restrict the working area of your bot's parsers based on
the user intentions.

The first matched topic skips the rest of the matching. To get a else-like behaviour, use a <code>*</code>
  at the end of the list to capture all messages that don't match any topic.
  
Chat topic is stored in the chat context _"topic"_, use the `Context node` to change it or the `{topic=my_topic}` directive in _RiveScript_.

The chat topic can also be changed in a `Function node`
```
var chat = msg.chat();
chat.set('topic', 'my_topic');
return msg;
```

The chat context could have more than one topic (in that case is an array of string).

![Telegram](https://img.shields.io/badge/platform-Telegram-blue.svg?colorB=7cbaea)
![Facebook](https://img.shields.io/badge/platform-Facebook-blue.svg)
![Slack](https://img.shields.io/badge/platform-Slack-green.svg)
![Smooch](https://img.shields.io/badge/platform-Smooch-orange.svg)
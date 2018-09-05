> **This node is deprecated and will be removed in version _0.15.0_, use the [[Rule node|Rules-node]].**

Used to control the flow of the chatbot based on the type message.

The first matched topic skips the rest of the matching. To get a else-like behaviour, use the default value <code>Any</code> at the end of the list to capture all messages that don't match any type.
  
The message type is stored in the `payload` of the message

```
{
  originalMessage: { 
  // ...
  },
  payload: {
    type: 'document',
    // ... 
  }
}
```
This is useful for example when a **Telegram** and inline queries: since the inline query comes out a `Telegram Receiver node` with the type `inline-query`, id could be useful to intercept this kind of messages and redirect to a proper parser.

![Example Switch](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/example-switch.png)

![Telegram](https://img.shields.io/badge/platform-Telegram-blue.svg?colorB=7cbaea)
![Facebook](https://img.shields.io/badge/platform-Facebook-blue.svg)
![Slack](https://img.shields.io/badge/platform-Slack-green.svg)
![Smooch](https://img.shields.io/badge/platform-Smooch-orange.svg)
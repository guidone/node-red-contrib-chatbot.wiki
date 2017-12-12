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

![Telegram](https://img.shields.io/badge/platform-Telegram-blue.svg?colorB=7cbaea)
![Facebook](https://img.shields.io/badge/platform-Facebook-blue.svg)
![Slack](https://img.shields.io/badge/platform-Slack-green.svg)
![Smooch](https://img.shields.io/badge/platform-Smooch-orange.svg)
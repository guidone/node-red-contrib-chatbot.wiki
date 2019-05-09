Send a position message to the chatbot (a tiny clicable map).

It's possible to programmatically send a location node by passing the parameters from a upstream `Function node`:

```
msg.payload.latitude = 45.00;
msg.payload.longitude = 23.00;
return msg;
```

Available parameters for the `msg.payload`

| Name | Type |Description |
| --- | --- | --- |
| latitude | float | The position latitude |
| longitude | float | The position longitude  |
| place | string | The position description  |

Platform exceptions
- **Telegram** only supports live location when using the *webHook* connection mode and not *polling*

![Telegram](https://img.shields.io/badge/platform-Telegram-blue.svg?colorB=7cbaea)
![Facebook](https://img.shields.io/badge/platform-Facebook-blue.svg)
![Slack](https://img.shields.io/badge/platform-Slack-green.svg)
![Viber](https://img.shields.io/badge/platform-Viber-8079d0.svg)
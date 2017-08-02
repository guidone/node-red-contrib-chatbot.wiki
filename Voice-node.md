Create MP3 from plain text. Can be connected directly to a sender node (there's no need of `Audio node`).

The text message can be passed through the payload by the upstream node:</p>
```
msg.payload = 'I am a message to be converted in audio file';
return msg;
```

![Telegram](https://img.shields.io/badge/platform-Telegram-blue.svg?colorB=7cbaea)
![Facebook](https://img.shields.io/badge/platform-Facebook-blue.svg)
![Slack](https://img.shields.io/badge/platform-Slack-green.svg)
![Smooch](https://img.shields.io/badge/platform-Smooch-orange.svg)
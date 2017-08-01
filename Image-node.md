Send image, prepares the payload to send an image to the chat sender using the <code>Buffer</code> as input or loading the file if specified in the node config.

The image can be passed through the payload by the upstream node:</p>
```
msg.payload = {
  caption: 'I am the caption',
  image: msg.payload // an instance of Buffer
}
return msg;
```

It's also possible to wire directly a file or http node (choosing _binary buffer_ in the _return_ drop down)
to the `Image node`.

![Telegram](https://img.shields.io/badge/platform-Telegram-blue.svg?colorB=7cbaea)
![Facebook](https://img.shields.io/badge/platform-Facebook-blue.svg)
![Slack](https://img.shields.io/badge/platform-Slack-green.svg)
![Smooch](https://img.shields.io/badge/platform-Smooch-orange.svg)
The `Video node` can send a file from the local filesystem, from a Buffer payload from the upstream node or
from a `File node`.

Some file types are not supported by a specific platform, for example *Telegram* and *Facebook Messenger* only supports _.mp4_. Different video format che be sent with the `Document node`.

To programmatically send a video, in the upstream `Function node`
```
msg.payload.file = new Buffer(<my-buffer>);
msg.payload.filename = 'my-video.mp4';
return msg;
```
`.file` is a `Buffer` type. To pass the path of a local file from the upstream node
```
msg.filename = '/my/local/my-video.mp4';
return msg;
```

![Facebook](https://img.shields.io/badge/platform-Facebook-blue.svg)
![Telegram](https://img.shields.io/badge/platform-Telegram-blue.svg?colorB=7cbaea)
![Slack](https://img.shields.io/badge/platform-Slack-green.svg)
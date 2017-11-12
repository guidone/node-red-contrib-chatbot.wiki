Send a document, automatically zip it if the used platform doesn't support the file format [Telegram, Facebook].

The `Document node` can send a file from the local filesystem or from a Buffer payload from the upstream node or
from a `File node`.

Some file types are not supported by a specific platform, for example *Telegram* only supports *.zip*, *.pdf*, *.gif*. A file not supported is automatically zipped.

To programmatically send a document, in the upstream <code>Function node</code>
```
msg.payload.file = new Buffer(<my-buffer>);
msg.payload.filename = 'my-file-name.pdf';
return msg;
```
`.file` is a `Buffer` type. To pass the path of a local file from the upstream node
```
msg.filename = '/my/local/file.pdf';
return msg;
```

![Telegram](https://img.shields.io/badge/platform-Telegram-blue.svg?colorB=7cbaea)
![Facebook](https://img.shields.io/badge/platform-Facebook-blue.svg)
![Slack](https://img.shields.io/badge/platform-Slack-green.svg)
![Smooch](https://img.shields.io/badge/platform-Smooch-orange.svg)

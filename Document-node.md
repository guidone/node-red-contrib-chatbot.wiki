This node sends a document to the chatbot and automatically zip it if the used platform doesn't support the file format.

The `Document node` can send a file from the local filesystem or downloading the file from a URL or from a Buffer passed by the upstream node (for example a `File node`).

Some file types are not supported by a specific platform, for example *Telegram* only supports *.zip*, *.pdf*, *.gif*. If a file not supported is automatically zipped.

To programmatically send a document, in the upstream <code>Function node</code>
```
msg.payload.document = new Buffer(<my-buffer>);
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
![Viber](https://img.shields.io/badge/platform-Viber-8079d0.svg)

This node sends a document to the chatbot and automatically zip it if the used platform doesn't support the file format.

The `Document node` can send a file from the local filesystem or downloading the file from a URL or from a Buffer passed by the upstream node (for example a `File node`).

Some file types are not supported by a specific platform, for example *Telegram* only supports *.zip*, *.pdf*, *.gif*. If a file not supported is automatically zipped.

To programmatically send a document, in the upstream <code>Function node</code>
```javascript
msg.payload.document = '/my-file.pdf';
return msg;
```
Or using a `Buffer`:

```javascript
msg.payload.document = new Buffer(<my-buffer>);
msg.payload.filename = 'my-file-name.pdf';
return msg;
```

In case the upstream node pass through a `Buffer`, the node tries to extract a proper file name (visible to user in the chat client) using the payload of the upstream `File node` or the name of the node itself. 

Available parameters for the `msg.payload`

| Name | Type |Description |
| --- | --- | --- |
| document | string or buffer | The document string could be a path for a local file or a URL (context variables can be used) |
| caption | string | Caption of the document. Only for Telegram, Slack and Viber |



![Telegram](https://img.shields.io/badge/platform-Telegram-blue.svg?colorB=7cbaea)
![Facebook](https://img.shields.io/badge/platform-Facebook-blue.svg)
![Slack](https://img.shields.io/badge/platform-Slack-green.svg)
![Viber](https://img.shields.io/badge/platform-Viber-8079d0.svg)

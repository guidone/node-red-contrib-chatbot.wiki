![Facebook](https://img.shields.io/badge/platform-Facebook-blue.svg)

This node will set the persistent menu next to the editable area in Facebook Messenger, there two kind of options:

- **URL**: it opens a specific url. In the mobile version it's possible to specify the size of the browser window.
Also supports [Messenger Extensions](https://developers.facebook.com/docs/messenger-platform/webview)
- **Postback**: sends the text defined in "payload" field to the chat

Maximum 3 menu items.

The menu can be passed through the payload by the upstream node:
```
msg.payload = [
  {
    type: 'url',
    title: 'JavaScript Jedi',
    url: 'http://javascript-jedi.com',
    webview_height_ratio: 'full' // tall|full|compact
  },
  {
    type: 'postback',
    title: 'Help',
    payload: '/help'
  }
];
return msg;
```
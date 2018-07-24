This node will set the persistent menu next to the editable area in Facebook Messenger, there two kind of options:

- **URL**: it opens a specific url. In the mobile version it's possible to specify the size of the browser window.
Also supports [Messenger Extensions](https://developers.facebook.com/docs/messenger-platform/webview)
- **Postback**: sends the text defined in "payload" field to the chat

Maximum 3 menu items. If more items are needed, it's possible to create nested menus via `Function node`.

It also allows the disable the text area (user will interact only with menu with the chatbot) or to delete a previous menu. **On desktop, remember to reload the chat window in order to see the menu changes**. 

The menu items can be passed through the payload by the upstream node:
```
msg.payload = [
  {
    type: 'url',
    label: 'JavaScript Jedi',
    url: 'http://javascript-jedi.com',
    webview_height_ratio: 'full' // tall|full|compact
  },
  {
    type: 'postback',
    label: 'Help',
    value: '/help'
  }
];
return msg;
```
otherwise all parameters can be passed by the upstream node
```
msg.payload = {
  composerInputDisabled: true,
  command: 'set',
  items: [
    {
      type: 'url',
      label: 'JavaScript Jedi',
      url: 'http://javascript-jedi.com',
      webview_height_ratio: 'full' // tall|full|compact
    },
    {
      type: 'postback',
      label: 'Help',
      value: '/help'
    }
  ]
}
```
Available parameters for the `msg.payload`

| Name | Type |Description |
| --- | --- | --- |
| composerInputDisabled | boolean | Disable text input, user will interact only with menu |
| command | string | Set or delete menu. Valid values: _set_, _delete_ |
| items | array of [item] | Items of the menu |

The `[item]` object

| Name | Type |Description |
| --- | --- | --- |
| type | string | Type of button: _url_, _postback_, _nested_ |
| label | string | Label of the button |
| value | string | Value returned as payload in `postback` buttons |
| url | string | Url to redirect to for `url` buttons or authentication URL for `login` buttons |
| messengerExtensions | boolean | Include Messenger Extensions for `url` buttons|
| answer | string | The feedback shown on Telegram client for `url` and `postback` buttons|
| alert | boolean | Show the feedback as alert on Telegram client for `url` and `postback` buttons|
| webViewHeightRatio | string | Aspect ratio of the webview in Facebook Messenger for `url buttons`. Valid values: _tall_, _compact_, _full_ |
| call_to_actions | array of [item] | Nested menu items |

![Facebook](https://img.shields.io/badge/platform-Facebook-blue.svg)


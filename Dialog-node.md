In **Slack** it's possible to trigger modal dialogs on the chat client.
Dialogs supports three field types: `text`, `textarea` and `select` and can only be initiated by click on a button.

A dialog flow must implement 3 steps

![Example dialog node](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/example-dialog.png)

1. Add a `Open Dialog` button in a `Inline button node` or `Generic Template node`. Specify _Modal id_ if there are several dialog forms
2. When a user clicks on a `Open Dialog` button, a message type `dialog` is triggered from the `Slack Receiver node`, the content of the payload is the _Modal id_ specified in the button. At this point the chat flow should answer with a `Dialog node` which defines the modal fields. Use the `Switch node` to redirect incoming messages based on type.
3. When the user answers to a modal dialog, a message type `response` is triggered from the `Slack Receiver node`,
and contains the response hash (key is the name of the field, value is the answer). In order to extract the hash from the `response` message use a `Parse node` using the _Dialog response_ type. Use the `Switch node` to redirect the `response` message to the proper `Parse node`.

After the parse node the `message.payload` will contain
```
{ 
  my_text_field: 'test',
  my_textarea_field: 'sadasda',
  my_select_field: 'one' 
}
```



| Name | Type |Description |
| --- | --- | --- |
| chatId | string | The chatId the message will be delivered to |
| transport | string | Which kind of transport: telegram, facebook, slack, smooch |
| messageId | string | The message id to modify, leave blank for a new message |
| contextMessageId | boolean | If the message id is to be taken from the chat context (means the last sent message will be modified) |

![Slack](https://img.shields.io/badge/platform-Slack-green.svg)



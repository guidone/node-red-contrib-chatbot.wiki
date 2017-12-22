In Slack it's possible to trigger modal dialogs on the chat client.
Dialogs supports three field types: `text`, `textarea` and `select` and can only be initiated by click on a button.


![Example dialog node](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/example-dialog.png)


| Name | Type |Description |
| --- | --- | --- |
| chatId | string | The chatId the message will be delivered to |
| transport | string | Which kind of transport: telegram, facebook, slack, smooch |
| messageId | string | The message id to modify, leave blank for a new message |
| contextMessageId | boolean | If the message id is to be taken from the chat context (means the last sent message will be modified) |

![Slack](https://img.shields.io/badge/platform-Slack-green.svg)



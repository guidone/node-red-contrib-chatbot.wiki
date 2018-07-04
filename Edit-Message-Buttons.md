In **Telegram** it's possible to modify an already sent message in the chat history, even a message with buttons.
This example flow sends the user a message with two buttons _"Yes"_ and _"No"_ and when one of them is clicked, the buttons are replace by a _"Clicked!"_ button.

![Edit Buttons](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/example-edit-buttons.png)

The first `Buttons node` just sends out the two buttons, see [[here|Buttons-node]] for more detail.

The `Function node` prepares the payload for the the next `Conversation node` and `Buttons node`

```javascript
var chat = msg.chat();
var messageId = chat.get('messageId');
var chatId = chat.get('chatId');
msg.payload = {    
  chatId: chatId,    
  messageId: messageId,
  buttons: [{ type: 'postback', value: 'clicked', label: 'Clicked!' }]
};
return msg;
```
The `Conversation node` requires a mandatory _chatId_ and an optional _messageId_ to target a specific message in the chat history: in this way the message sent in this conversation will replace the message in the history rather than creating a new one.

The chat context always contains the current _chatId_ and the id of the the last send message (_messageId_).

The _buttons_ key is the payload for the `Buttons node`: the button _"Clicked!"_ will then replace the two previous buttons.

![Clicked Button](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/example-edit-buttons-2.png)
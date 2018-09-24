Check if the current chat is authorized, in that case, the message will be forwarded to the first output, otherwise the second output.

![Authorized Node](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/example-authorized.png)

The authorization scheme is very simple: a flag `authorized` in the [[chat context|Chat-Context]] is set if the _chatId_ is included in a whitelist defined in the bot configuration. All messages will go out of the receiver node, no matter if the user is authorized or not, it just affects the `authorized` flag.

For example, the same check can be obtained with a [[Rules node|Rules-node]] or a `Function node`

```javascript
const chat = msg.chat();
Promise.resolve(chat.get('authorized'))
  .then(authorized => {
    node.send(authorized ? [msg, null] : [null, msg]);
  });
```
In order to obtain a custom authorization scheme, use the [[Extend node|Extend-node]], for example

```javascript
// this middleware will be execute before any 'in' middleware
node.chat.use(function(message) {
  const chat = message.chat();
  // always return a promise, this ensure it's a promise even if using the 
  // sync memory context
  return Promise.resolve(chat.get('chatId'))
    .then(chatId => Promise.resolve(myAuthScheme(chatId)))
    .then(authorized => Promise.resolve(chat.set('authorized', authorized)));
});
```
In that case the custom function `myAuthScheme` can also be an asynchronous call to an external service.


![Telegram](https://img.shields.io/badge/platform-Telegram-blue.svg?colorB=7cbaea)
![Facebook](https://img.shields.io/badge/platform-Facebook-blue.svg)
![Slack](https://img.shields.io/badge/platform-Slack-green.svg)
![Smooch](https://img.shields.io/badge/platform-Smooch-orange.svg)
![Viber](https://img.shields.io/badge/platform-Viber-8079d0.svg)
![Twilio](https://img.shields.io/badge/platform-Twilio-ee324a.svg)


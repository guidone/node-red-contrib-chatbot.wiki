**Under development**

The `Universal Connector node` allows to connect the the RedBot ecosystem any kind of messaging service (like email, an SMS gateway, a testing stub, etc). It's an advanced component and a good kwowledge of JavaScript and Promises is required in order to use it.

Unlike other receiver nodes the `Universal Connector node` has an input pin, this is where the external service will send the payload in order to be translated and injected in the **RedBot** flow.
The `Universal Connector node` takes care of providing the chat context, the _pass thru_ and _track_ features, the _production_/_development_ configuration, etc; while the implementation detail about **how** the incoming message is implemented is left to the user and must be implemented with an [[Extend node|Extend-node]].

In order to properly _translate_ an incoming message the connector must:
1. Extract a **chatId **from the payload: it's a unique identifier of the user in the connected platform (for example the mobile nunmber for a SMS gateway, the email for an email system, etc)
2. Extract or infer the message type. Some messaging platform support different type of messages (for example Telegrams supports _message_, _audio_, _photo_, etc) while a service like a SMS gateway just support one type of message.
3. Extract the message content
it also should (but is not mandatory)
4. Extract or infer the timestamp of the message
5. Extract a messageId to properly reference inbound and outbound messages in the external service timeline

Like explained in [[Extend node|Extend-node]] a connector handles inbound messages with a chain of middlewares: chunck of codes executed sequentially in order to accomplish steps 1 to 3, in order to keep the code simple and maintanable is a good practice to let middleware takes care of detecting and translating one kind of message, as soon as a message has been _resolved_ (means that a message type is assigned to the incoming message), the chain of middleware is skipped and the message is injected in the **RedBot**'s flow.

For example suppose that a SMS gateway calls the Node-RED instance webhook with this payload

```javascript
{
  message: {
    from: '+39347123456',
    to: '+39338654321',
    id: '_xyz',
    text: 'Hello there!',
    sender_name: 'Alan Turing'
  }
}
```

the code in the `Extend node` should be

```javascript
node.chat.onChatId(payload => payload.message.from);
node.chat.onMessageId(payload => payload.message.id);
node.chat.in(message => {
  return new Promise((resolve, reject) => {
    message.payload.content = message.originalMessage.text;
    resolve(message);
  });
}); 
```

The incoming messages are passed through the middlewares chain when the _chatId_ is detected, this is the reason why the chatId is handled in a callback: when a message is passed to the middlewares has already extracted the chatId, messageId, etc. It the callback fails to extract the chatId an exception is raised.

In the example above there is additional information in the payload, it's a good practise use the chat context to store this information, for example

```javascript
node.chat.onChatId(payload => payload.message.from);
node.chat.onMessageId(payload => payload.message.id);
node.chat.in(message => {
  const chat = message.chat();
  return Promise.resolve(chat.set('name', message.originalMessage.sender_name))
    .then(() => {
      message.payload.content = message.originalMessage.text;
      return message; 
    });
}); 
```

Note that a middleware should always return a promise that resolves in the translated message that will be injected in the flow.
> This is an experimental feature still in beta, to install `npm install node-red-contrib-chatbot@0.14.0-beta-1`

The `Universal Connector node` allows to connect the the **RedBot** ecosystem any kind of messaging service (like email, an SMS gateway, a testing stub, etc). It's an advanced component, a good kwowledge of **JavaScript** and _Promises_ is required in order to use it.

Unlike other receiver nodes the `Universal Connector node` has an input pin, this is where the external service will send the payload in order to be translated and injected in the **RedBot** flow.
The `Universal Connector node` takes care of providing the chat context, the _pass thru_ and _track_ features, the _production_/_development_ configuration, etc; while the implementation detail about **how** the incoming message is implemented is left to the user and must be implemented with an [[Extend node|Extend-node]].

In order to properly _translate_ an incoming message the implementation in the `Universal Connector node` must:
1. Extract a **chatId** from the payload: it's a unique identifier of the conversation in the connected platform (for example the mobile number for a SMS gateway, the email for an email system, etc)
2. Extract or infer the message type. Some messaging platform support different type of messages (for example Telegrams supports _message_, _audio_, _photo_, etc) while a service like a SMS gateway just support one type of message.
3. Extract the message content
it also should (but is not mandatory)
4. Extract the _timestamp_ of the message
5. Extract a _messageId_ to properly reference inbound and outbound messages in the external service timeline

Like explained in [[Extend node|Extend-node]] a connector handles inbound messages with a chain of middlewares: chunck of codes executed sequentially in order to accomplish steps 1 to 3. In order to keep the code simple and maintanable is a good practice to let middleware takes care of detecting and translating one kind of message in each middleware, as soon as a message has been _resolved_ (means that a message _type_ is assigned to the incoming message), the rest of middlewares chain is skipped and the message is injected in the **RedBot**'s flow.

For example suppose that a SMS gateway calls the **Node-RED** instance webhook with this payload

```javascript
{
  sms: {
    from: '+39347123456',
    to: '+39338654321',
    id: '_xyz',
    text: 'Hello there!',
    sender_name: 'Alan Turing'
  }
}
```
The _from_ key is a good candidate for the _chatId_ while the content of the message is in the _text_ key.
the code in the `Extend node` to handle this

```javascript
node.chat.onChatId(message => message.originalMessage.sms.from);
node.chat.onMessageId(message => message.originalMessage.sms.id);
node.chat.in(message => {
  return new Promise((resolve, reject) => {
    // check that the incoming payload is an actual message
    if (message.originalMessage.sms != null && message.originalMessage.sms.text != '') {
      message.payload.type = 'message';  
      message.payload.content = message.originalMessage.sms.text;
    }
    resolve(message);
  });
}); 
```
When a new payload arrives to the input pin the _chatId_ value is extracted from the callback `.onChatId()` (there are callbacks for other information like _messageId_, _timestamp_, _language_, etc) and a _neutral_ version of the **RedBot** message is passed to the middlewares.
A _neutral message_ is a regular **RedBot** message (the messages that flow out of a receiver node) except the type and content key are left blank: is up to the developer to fill in this keys using the information contained in _originalMessage_, all values needed to build a _neutral message_ (_chatId_, _messageId_, _timestamp_, _language_) are extracted using callbacks.
If the callback in `.onChatId()` fails to extract the _chatId_ then an exception is raised and the message will never go through the middlewares.

In the example above there is additional information in the payload, it's a good practise use the chat context to store this information, for example

```javascript
node.chat.onChatId(message => message.originalMessage.sms.from);
node.chat.onMessageId(message => message.originalMessage.sms.id);
node.chat.in(message => {
  const chat = message.chat();
  // check that the incoming payload is an actual message, if not return and resolve immediately
  // this will skip to the next middleware
  if (message.originalMessage.sms == nulll || message.originalMessage.sms.text == null) {
    return Promise.resolve(message);
  }
  // not all context provider return a promise
  return Promise.resolve(chat.set('name', message.originalMessage.sms.sender_name))
    .then(() => {
      message.payload.type = 'message';
      message.payload.content = message.originalMessage.sms.text;
      return message; 
    });
}); 
```

Note that a middleware should always return a _Promise_ that resolves in the translated message which will be injected in the flow (a warning on the console will log any middleware not returning a Promise).
If none of the middlewares in the inbound chain is able to infer a message type and fill in the type and content of the neutral message, then the message is discarded (enable the _debug_ option in the receiver configuration to log the discarded messages in the system console).

| Variable| Default key in payload | Callback in Extend Node |
| --- | --- | --- |
| node.chat.onChatId(func) | chatId | Callback to extract the _chatId_. The passed function takes the incoming payload as a paramenter and must return a string (a unique identifier of the conversation) |
| node.chat.onTimestamp(func) | ts | Callback to extract the _ts_ (timestamp). The passed function takes the incoming payload as a paramenter and must return a moment.js value (the date and time of the message), leave blank to get the current date and time |
| node.chat.onUserId(func) | userId |Callback to extract the _userId_. The passed function takes the incoming payload as a paramenter and must return a string (a unique identifier of the user) |
| node.chat.onMessageId(func) | messageId| Callback to extract the _messageId_. The passed function takes the incoming payload as a paramenter and must return a string (a unique identifier of the incoming message) |

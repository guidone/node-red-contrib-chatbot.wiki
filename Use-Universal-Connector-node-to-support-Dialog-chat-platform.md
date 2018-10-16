This is a tutorial on how to use the [[Universal Connector node|Universal-Connector-node]] to support the [Dialog](https://dlg.im) chat platform.

We'll use the [Dialog Bot SDK](https://github.com/dialogs/dialog-bot-sdk): open a terminal window in the Node-RED home dir (generally $HOME/.node-red) and install it with `npm install @dlghq/dialog-bot-sdk`, then edit the _settings.js_ to make the library available in **Node-RED** in the global context

```javascript
{
  // ...
  functionGlobalContext: {
    // ...
    environment: 'development',
    DialogBot: require('@dlghq/dialog-bot-sdk')
  }
}
```
Node-RED must be restarted now.

Download the Dialog client and use the **Dialog Bot** to create a new chatbot

```
/bot new mybotnickname mybotname
```
and grab the access token. Next add a `Universal Connector node` and store the token in the configuration

[universal-dialog-2.png]

Then add an [[Extend Node|Extend-node]], this is where the magic happens. 
The strategy is to make the Dialog Bot up and running in Node-RED and discovery what payload is sent for each message and then implement all necessary middlewares to in the `Extend node`.

Add an `Extend node` and select _Universal Connector_ from the drop down:

```javascript
const DialogBotSDK = node.context().global.get('DialogBot');
node.chat.onStart(function() {
  var chatServer = this;
  var options = chatServer.getOptions();
  options.connector = new DialogBotSDK.Bot(options.token);
  options.connector.onMessage(function(peer, message) {
    console.log(message);  
    chatServer.receive(message);
  });
  return true;    
});
``` 
The onStart is executed once at the startup and it's the right place to initialize the Dialog Bot library using the access token stored in the connector's configuration (_this.getOptions()).
When a message is received by the .onMessage() callback in injected in the middlewares chain with the method _chatServer.receive()_, if you're unsure about what a middleware chain is, check [[here|Extend-node]].

Just send a test message from the Dialog client and inspect the received payload, it should look like this

```
{ 
  rid: '46016707201745159',
  mid: '4f4176c0-cbf0-11e8-db0a-f43a15df867f',
  sortKey: '1539109361708',
  sender: { 
    peer: { type: 'user', id: 246093853, key: 'u246093853' },
    type: 'user',
    title: 'Guido Bellomo',
    userName: null,
    avatar: null,
    bigAvatar: null,
    placeholder: 'yellow' 
  },
  isOut: false,
  date: '20:22',
  fullDate: 2018-10-09T18:22:41.708Z,
  state: 'unknown',
  isOnServer: true,
  content: { 
    type: 'text',
    text: 'test message',
    media: [],
    extensions: [] 
  },
  attachment: null,
  reactions: [],
  sortDate: 1539109361.708,
  isEdited: false 
}
```
In order to make the Universal connector to work we have to extract the chatId from the payload, in the payload aboive a good candidate is the _peer_ key in the _sender_ hash

```javascript
node.chat.onChatId(message => message.sender.peer.id);
```
Now we are ready to write the first middleware to handle inbound text message

```javascript
node.chat.in(function(message) {
  const chat = message.chat();
  if (message.originalMessage.content.type === 'text') {
    message.payload.type = 'message';
    message.payload.content = message.originalMessage.content.text;
  }
  return message;  
});
```
The _originalMessage_ key of message contains the original payload injected in the middlewares chain previously by _chatServer.receive()_, the middleware should now extract data from _originalMessage_ and fill in message.payload appropriately: in **RedBot** the content of the message is always stored in `message.payload.content` while the type the message is stored in `message.payload.type`.

The middleware above takes into account translating textual messages (in RedBot the corresponding type is _"message"_), if the incoming message is not the right type in just returns the _message_ variable as is, continuing the middleware chain.
The middleware chain continues untile a middleware fill-in the message _type_, resolving in this way the message that will then emerge from the ouput pin of the `Universal connector`.
Remember that every middleware **must** return the _message_ variable or a promise returning the _message_ variable.

Next step is to enable outgoing text message, that means handling message of type `message` speaking in **RedBot** terms:

```javascript
node.chat.out('message', function(message) {
  const bot = this.getConnector();
  const chat = message.chat();
  const peer = { type: 'user', id: message.payload.chatId };  
  return bot.sendTextMessage(peer, message.payload.content)
    .then(mid => chat.set('messageId', mid))
    .then(() => message);
});
```
We're going to use the _,sendTextMessage()_ method of the [Dialog Bot SDK](https://github.com/dialogs/dialog-bot-sdk) (it's crucial here to understand what method/convention belongs to **RedBot** and what belongs to the DSK we're trying to interface with).
We previously stored the Dialog's client instance in the _connector_ key, we can easily get it back with the _.getConnetor()_ method.
Using the _chatId_ we create a _peer_ object required by Dialog API, this method returns a promise so we can easily fulfil the requirement of the RedBot middleware which is to always return a promise.

A promise is a JavaScript object that holds a value that will be available in the future at some point after the execution. It's a good pattern with the asynchronous nature of NodeJS. One useful feature of promises is that they can be chained

Please refere [here]





If the message type is _"text"_ then 





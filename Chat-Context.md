**Node-RED** has two variable context *global* and *flow*, the first is available everywhere in the app, the second just in the executed flow.

**RedBot** introduces the *chat* context where is possible to store information related to the specific user. The `Receiver node` store here some default information like *chatId*, *username*, *authorized*, *firstName*, *lastName*, etc. but it's possible to store any kind of information.

Two chat context providers are available
- **Memory** _(default)_: it's a very fast and volatile storage, means that when the server is restarted all the stored data is lost. It' the default one (good for experimenting) and all the methods are synchronous
- **Plain file**: it stores data in a plain _json_ file, all the methods are asynchronous.

To get the chat context in a `Function node` (using the **Memory** context provider): 

```javascript
var chat = msg.chat();
console.log(chat.get('authorized')); // is the user authorized
console.log(chat.get('username')); // guidone72
chat.set('my_stuff', 'remember that');
```

The same with **Plain file** context provider

```javascript
var chat = msg.chat();
chat.get('authorized')
  .then(function(authorized) {
    console.log(authorized); // is the user authorized
    node.send(msg);
  });
```

since it's asynchronous all methods return a Promise. It's also possibile to combine multiple calls

```javascript
var chat = msg.chat();
chat.get('authorized', 'username')
  .then(function(variables) {
    console.log(variables.authorized); // is the user authorized
    console.log(variables.username); // guidone72
    return chat.set('my_stuff', 'remember that');
  })
  .then(function() {
    node.send(msg);  // pass thru when the chat.set is over
  });
```

### Chat context methods
All context providers support these methods:

| Method | Type | Description |
| --- | --- | --- |
| .get(key) | any | Return the value of the key |
| .get(key1, key2, ...keyN) | object | Return an hash with the values of the requested keys { key1: ..., key2: ... } |
| .set(key, value) | context | Set the value of the key |
| .set({key1: ..., key2: ...}) | context | Set multiple key values |
| .remove(key) | context | Remove value for the key |
| .remove(key1, key2, ...keyN) | context | Remove multiple keys |
| .clear() | context | Clear all the chat context |
| .dump() | context | Dump in console the chat context |
| .all() | context | Get all keys/values |

**Plain file** context always returns a Promise.

### Template Variables
Some most of the nodes like `Message node` evaluates the specified text with a very simple template system (Handlebars-like syntax).
For example to say hello to the user

```
Hi, {{firstName}}!
```

There are some predefined variables in each chat context

| Method     | Type    | Description                                                  |
|------------|---------|--------------------------------------------------------------|
| chatId     | string  | The chat id (same for a specific user)                       |
| userId     | string  | The userId                                                   |
| messageId  | string  | The message id of the last sent message                      |
| firstName  |         | First name, when available (in Telegram must be specified in preferences) |
| lastName   |         | Last name, when available (in Telegram must be specified in preferences) |
| authorized | boolean | Whether the user is authorized or not                        |
| transport  | string  | the current transport, could be *telegram*, *facebook*, *slack*, etc  |
| message    | string  | the current message from the user in string format           |
| language   | string  | the language of the chat client (i.e. *en*, *it*, etc). Not all chat platforms set the client language |
| pending    | boolean | Tells if the chatbot has some pending requests and cannot answer (for example `Dialogflow node` set this flag while requesting the external API) |

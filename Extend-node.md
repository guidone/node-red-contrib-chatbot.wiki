At the heart of **RedBot** there's _chat-platform.js_, a library to translate messages from different platform (Telegram, Slack, Facebook Messenger, etc) to common payloads in order to be used inside Node-RED.
In this way a text message containing _"Hello world!"_ from Facebook and Telegram will be translated to the same payload by the receivers node and treated in the same flow, the answer to this message (_"Hello to you!"_) will be then translated and sent back to the platform using the appropriate API call.

_chat-platform.js_ it's a kind of framework to build connectors for different platforms, it provides basic functionalities (like handling the chat context) while the implementation details for the specific platform is delegated to chunck of codes called middlewares. It's very similar to Express.js in it's philosophy, a middleware is something like this

```javascript
node.chat.in(function(message) {
  return new Promise(function(resolve, reject) {
    if (message.type === 'my-type') {
      // do something
      resolve(message);
    }
  });
});
```

A middleware is a function that returns and [promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise), it receives a message as argument and - in general - resolves the promise with a message or, if an error occured during the computation, it rejects with an error.

The implementation of _chat-platform.js_ consists in two chains of middlewares, one for inbound messages and one for outbound messages, that are executed sequentially when e message in received **from** the chat platform and when a message has to be sent **to** the chat platform.

Each middleware generally takes care of one type of message, keeping up with all chat platform's API is hard, for this reason keeping the code small, modular and maintable is vital.
For example a middleware that handles incoming photo message could be something like this:

```javascript
node.chat.in(message => {
  return new Promise((resolve, reject) => {
    if (message.originalMessage.type === 'picture' && message.originalMessage.url != null) {
      fetch(message.originalMessage.url)
        .then(
          buffer => {
            message.payload.content = buffer;
            message.payload.type = 'photo';
            resolve(message);            
          },
          error => reject(`Error downloading ${message.originalMessage.url}`) 
        );
    } else {
      resolve(message);
    }
  });
});
```


 
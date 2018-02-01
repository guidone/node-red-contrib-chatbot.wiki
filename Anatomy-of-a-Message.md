Messages exchanged by **Node-RED** nodes are JavaScript objects look like

```
{
  /* some keys */
  payload: 'some content from the previous node'
}
```

Generally each node put the result of its computation in the `payload` key of the message after cloning the incoming message, any other key except `payload` is left untouched.

All RedBot receivers work this way: the incoming message of the different platforms (Telegram, Slack, etc.) is translated in a common format and stored in the `payload` key of the message and the information to keep track of the current chat in the `originalMessage` key.
In this way every node between a receiver and a sender can make any kind of computation and sice everyone of the only changes the `payload`, the sender node will always be able to handle a proper response using the information of `originalMessage`.

```
// the msg object in a function node
{
  originalMessage: {
    // internal values
  },
  payload: {
    transport: 'telegram',
    chatId: '123456',
    userId: '456789',
    type: 'message',
    inbound: true,
    ts: // instance of moment(),
    content: 'the incoming message'
  }
}
```

The `content` key it's a _string_ for plain text messages, _buffer_ for images and files, etc.

The `msg` object has also some methods:


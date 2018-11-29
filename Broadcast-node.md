The `Broadcast node` allows sending a message to all users that have an open conversation with the chatbot.

Only few message types are allowed: `message`, `generic-template`, `list-template` and `inline-buttons`.

A message must be _stored_ before it can be broadcasted

image

In this example a simple text message is broadcasted: first the `Broadcast node` store the message and returns a `broadcast` type message that will actually sent by the Facebook sender node.
A [[Conversation node|Conversation-node]] is required in order at the beginning of the flow (in that chat the _chatId_ is left blank).

Text messages allows the use of some tokens

```
Hello {{first_name}} {{last_name}}!
``` 
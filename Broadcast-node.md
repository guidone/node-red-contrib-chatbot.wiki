The `Broadcast node` allows sending a message to all users that have an open conversation with the chatbot.

Only few message types are allowed: `message`, `generic-template`, `list-template` and `inline-buttons`.

A message must be _stored_ before it can be broadcasted

![Broadcast Text Message](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/example-broadcast-1.png)

In this example a simple to broadcast a text message: the `Broadcast node` store the message and returns a `broadcast` type message that will actually sent by the `Facebook Sender node`.
A [[Conversation node|Conversation-node]] is required in order at the beginning of the flow (in that case the _chatId_ is left blank).

In the text messages tokens can be used

```
Hello {{first_name}} {{last_name}}!
``` 

that will be replaced by the recipient's first name and last name.

If the `Facebook sender` has the the pass-thru option enabled, the resulting message will the _broadcastId_ which can be used to fetch the status and the metrics of the broadcasted message.

```
{ 
  // ...
  payload: {
    broadcastId: '123456' 
  }
};
```

A `broadcast` message (which is basically a message stored on Facebook Messenger server ready to be sent) can also  be scheduled

![Broadcast Text Message](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/example-broadcast-2.png)

Given the _broadcastId_ it's also possible to cancel or get the status of a scheduled message.

Available parameters for the `msg.payload`

| Name | Type |Description |
| --- | --- | --- |
| command | string | The method of the Broadcast API to execute. Could be: _store_, _schedule_, _metrics_, _list_,  _cancel_, _status_ |
| broadcastId | string | The id of a broadcasted (or scheduled message)  |
| messageId | string | The id of a stored message, ready to be broadcasted  |
| messagingType | string | Type of notification for the message. Could be: _REGULAR_, _SILENT_PUSH_, _NO_PUSH_ |
| sendAt | string | ISO-8601 date format of the schedule date and time (_'1970-01-02T00:00:00+0000'_) 

![Facebook](https://img.shields.io/badge/platform-Facebook-blue.svg)
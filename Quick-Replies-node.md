`Quick Replies node` provide a way to present buttons to the user in response to a message.

Quick Replies appear prominently above the composer, with the keyboard less prominent. When a quick reply is tapped, the message is sent in the conversation with developer-defined metadata in the callback.

After the user taps one, they are dismissed, which prevents the scenario where users could tap on buttons attached to old messages in a conversation.

Only two types of buttons can be specified here: 
- **quick-reply**: very similar to `postback` (see `Buttons node` for more details), has a _label_ and _value_ (which is the text sent back to the chat when the button is pressed). The button can also have an icon with specified by the _url_ field
- **location**: allows the user to share his position

![Facebook](https://img.shields.io/badge/platform-Facebook-blue.svg)

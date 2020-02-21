Used to send a plain text message to the chatbot's user, a handlebars-like syntax can be used to insert values from the chat context, for example:
```
Hi {{firstName}}, your check is {{total}} euros
```
Some special values (like `{{firstName}}`, `{{lastName}}`, `{{chatId}}`, etc) are always available.

It's possible to specify more content versions for the same message, one will we randomly chosen with an even distribution.

If a _language_ is specified in the drop down menu, then the message will be added only if the specified language matches the one in the chat context. Most of the platform provide the user language, this value is stored in the chat context when the user starts a conversation.
In order to support multiple languages in a chatbot, just chain different `Message node` with different languages, the ones that don't match the user language will be skipped.

![Multi language support](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/example-language.png)

The text message can be passed through the payload by the upstream node:

```
msg.payload = 'I am a message';
return msg;
```
or for multiple versions of the message
```
msg.payload = [
  'First version of the message',
  'Second version of the message'
];
return msg;
```

Available parameters for the `msg.payload`

| Name | Type |Description |
| --- | --- | --- |
| message | string / array of [string] | String or array of strings to send. If array, a random one will be chosen |
| language | string | Language of the message |
| fallback | string | Fallback message to use in case of a message broadcast containing tokens like {{first_name}} or {{last_name}} and the bot doesn't have privileges to access profile info. _Facebook_  |


![Alexa](https://img.shields.io/badge/platform-Alexa-blue.svg?colorB=23cbfd)
![Facebook](https://img.shields.io/badge/platform-Facebook-blue.svg)
![Slack](https://img.shields.io/badge/platform-Slack-green.svg)
![Smooch](https://img.shields.io/badge/platform-Smooch-orange.svg)
![Telegram](https://img.shields.io/badge/platform-Telegram-blue.svg?colorB=7cbaea)
![Twilio](https://img.shields.io/badge/platform-Twilio-ee324a.svg)
![Viber](https://img.shields.io/badge/platform-Viber-8079d0.svg)
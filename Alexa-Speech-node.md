In order to send a voice message to an **Alexa** device it's possible to use the a [[Message node|Message-node]] or a `Alexa Speech node` to be able to use all **Alexa**'s features.

Alexa and its NLP it's able to perform text recognition, then only messages than will pass through the output pin on the [[Alexa Receiver node|Alexa-receiver-node]] are [[events|Events]] and [[intents|Intents]].
Generally after a `Alexa Receiver node` there is a [[Rules node|Rules-node]] in order to detect which intent name was detected, like in this example

![Example Alexa Card](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/example-alexa-card.png)

The `Alexa Speech node` can reproduce normal text or special tags of the [Speech Synthesis Markup Language](https://developer.amazon.com/it/docs/custom-skills/speech-synthesis-markup-language-ssml-reference.html).





In order to create a card programmatically in a upstream `Function node`:

```javascript
msg.payload = {
  cardType: 'standard',
  title: 'Title of the card',
  text: 'Some descriptive text here',
  smallImage: 'https://placeimg.com/320/240/any',
  largeImage: 'https://placeimg.com/640/480/any'
};
```

Available parameters for the `msg.payload`

| Name | Type |Description |
| --- | --- | --- |
| speechType | string | Type of speech. One of _plainText_ or _ssml_ |
| text | string | Text of _plainText_ speech type |
| ssml | string | Markup of _ssml_ speech type |
| playBehavior | string | Type of playing: _enqueue_ (add the speech to the queue), _replaceAll_ (replace all messages in queue and plays immediately), _replaceEnqueued_ (replace all messages in queue) |
| reprompt | boolean | ?? | 


![Alexa](https://img.shields.io/badge/platform-Alexa-blue.svg?colorB=23cbfd)
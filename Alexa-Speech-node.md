In order to send a voice message to an **Alexa** device it's possible to use the a [[Message node|Message-node]] or a `Alexa Speech node` to be able to use all **Alexa**'s features.

Alexa and its NLP it's able to perform text recognition, then only messages than will pass through the output pin on the [[Alexa Receiver node|Alexa-receiver-node]] are [[events|Events]] and [[intents|Intents]].
Generally after a `Alexa Receiver node` there is a [[Rules node|Rules-node]] in order to detect which intent name was detected, like in this example

![Example Alexa Card](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/example-alexa-card.png)

The `Alexa Speech node` can reproduce normal text or special tags of the [Speech Synthesis Markup Language](https://developer.amazon.com/it/docs/custom-skills/speech-synthesis-markup-language-ssml-reference.html).

When sending a request speech to the user, the microphone stay open for 8 seconds, if the user doesn't respond, the _reprompt_ speech is played, if the user doesn't respond in the next 8 seconds, the session is closed. The _reprompt_ speech is optional and need to be chained with the normal speech: 

![Example Alexa Card](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/example-alexa-speech.png)

In order to create a speeck programmatically in a upstream `Function node`:

```javascript
msg.payload = {
  speechType: 'plainText',
  text: 'Anything to say',
  playBehavior: 'enqueue',
  reprompt: false
};
```

Available parameters for the `msg.payload`

| Name | Type |Description |
| --- | --- | --- |
| speechType | string | Type of speech. One of _plainText_ or _ssml_ |
| text | string | Text of _plainText_ speech type |
| ssml | string | Markup of _ssml_ speech type |
| playBehavior | string | Type of playing: _enqueue_ (add the speech to the queue), _replaceAll_ (replace all messages in queue and plays immediately), _replaceEnqueued_ (replace all messages in queue) |
| reprompt | boolean | Mark this speech as reprompt | 


![Alexa](https://img.shields.io/badge/platform-Alexa-blue.svg?colorB=23cbfd)
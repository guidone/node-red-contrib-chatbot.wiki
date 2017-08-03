Use **Api.ai** NLP engine to parse user input. With **Api.ai** it's easy to parse sentences like _"I want to switch on the lights of the living room"_ and extract key variables.

Some **Api.ai** terminology:
- **Context**: have the same meaning of _topic_ in **RedBot** (do not confuse with chat context in **RedBot**), the purpose is to restrict the working area of the parsers based on a context of the sentence. For example the words _"the email is an_email@gmail.com"_ can trigger a particular action it the user is signing up with the chat bot (for example topic or context _"signup"_) and a different one if the user intention is to send an email to someone with the chat bot (for example topic or context _"send_message"_)
- **Intent**: is a set of rules for parsing user's sentences and detect a set of entities in order to consider the sentence complete. For example in the sentence _"I want to switch on the lights in the living room"_, the entities are _Furniture_ (lights), _OnOff_ (on) and _Room_ (living room). By setting these entities as mandatory to consider the sentence complete, the **Api.ai** intent is able to parse them and ask question if the sentence is missing some information (for example after _"I want to switch on the lights"_ it could ask _"In which room?"_).
When the sentence is complete the Intent changes the context/topic, for example to _"switch_lights"_, in this way it's possible to let **RedBot** takes action for this context.
- **Entity**: are sets of objects of the same class. For example in a sentence like _"I want to switch on the lights in the living room"_ the entity _Room_ can contain: living room, kitchen, lavatory, etc

The `Api.ai node` works like a kind of loop: the first output is always connected to a message node, this allows the `Api.ai node` to keep asking question to the user until all the intent requirements are met.

When the sentence is complete and **Api.ai** transitioned to a new topic (context) the message is forwarded to the proper output based on the matched topic (just like the `Topic node`).

![Telegram](https://img.shields.io/badge/platform-Telegram-blue.svg?colorB=7cbaea)
![Facebook](https://img.shields.io/badge/platform-Facebook-blue.svg)
![Slack](https://img.shields.io/badge/platform-Slack-green.svg)
![Smooch](https://img.shields.io/badge/platform-Smooch-orange.svg)
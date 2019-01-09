### Object nodes

* [[Audio Node|Audio-node]]: takes the `msg.payload` binary (or a local file) and sends out as audio to the chat
* [[Buttons Node|Buttons-node]]: inline buttons
* [[Conversation Node|Conversation-node]]: starts a conversation to a specific user
* [[Document Node|Document-node]]: takes the `msg.payload` binary (or a local file) and sends out as generic file to the chat (with zip on the fly if needed)
* [[Dialog Node|Dialog-node]]: open dialog forms on the Slack client
* [[Generic Template Node|Generic-Template-node]]
* [[Image Node|Image-node]]: takes the `msg.payload` binary (or a local file) and sends out as image to the chat
* [[Inline Query|Inline-Query-node]]: inline query chatbots for Telegram
* [[Invoice Node|Invoice-node]] and [[Invoice Shipping Node|Invoice-Shipping-node]]: payments node for Telegram
* [[Keyboard Node|Keyboard-node]]: custom keyboard for quick replies
* [[List Template Node|List-Template-node]]: list templates for *Facebook Messenger*
* [[Message Node|Message-node]]: sends a text message from the chat bot, supports templating (variable like `{{firstName}}`, etc), tracking of response and quoting a previous comment
* [[Messenger Menu Node|Messenger-Menu-node]]: create a persistent menu next to the editable area in Facebook Messenger
* [[QR Code Node|QR-Code-node]]: create a QR code image
* [[Quick Replies Node|Quick-Replies-node]]: Quick replies for *Facebook Messenger*
* [[Request Node|Request-node]]: request special information from the chat client like the current location or the phone numbers
* [[Waiting Node|Waiting-node]]: sets the waiting status on the chat client (something like _your_chatbot is typing_)
* [[Video Node|Video-node]]: sends a video
* [[Voice Node|Voice-node]]: create an audio mp3 from text

### Parsing and flow control nodes

* [[Authorized Node|Authorized-node]]: detect if the current chat user is authorized
* [[Command Node|Command-node]]: listen to a command type message (for example `/command1`, `/my-command`, etc)
* [[Dialogflow.com Node|Dialogflow-node]]: use NLP of [Dialogflow.com](https://www.dialogflow.com)
* [[Language Node|Language-node]]: detect message language
* [[Listen Node|Listen-node]]: listen for a set of tokens, it's a very simple way to match sentences
* [[Parse Node|Parse-node]]: parse the incoming message searching for some type of data (string, number, date, location, contact, etc)
* [[Recast.ai node|Recast-node]]: use NLP of [Recast.ai](https://www.recast.ai)
* [[Rules node|Rules-node]]: redirect the incoming message based on rules (topic, variables, etc)
* [[Rivescript Node|Rivescript-node]]: use [RiveScript.com](https://www.rivescript.com/) to elaborate answers
* [[Transport Node|Transport-node]]: filter by type of transport
* [[Topic Node|Topic-node]]: Control the flow based on the topic

### Miscellaneous

* [[Analytics Node|Analytics-node]]: use an external platform to track chatbot usage
*  [[Context Node|Context-node]]: manipulate chat context variables
* [[Debug Node|Debug-node|]]: debug incoming messages and chat contexts (useful to get the `chatId`)
* [[Log Node|Log-node]]: convert a chat message (inbound or outbound) to a single line string suitable to be sent to a log file
* [[Extend Node|Extend-node]]: extend chat platform functionalities with JavaScript
* [[Broadcast Node|Broadcast-node]]: send message using Facebook Messenger Broadcast API

### Platform Availability

|                  | Telegram | Facebook | Smooch | Slack | Viber | Twilio | Discord | Alexa |
|------------------|----------|----------|--------|-------|-------|--------|---------|-------|
| Alexa Card       |          |          |        |       |       |        |         |   ✓   |
| Alexa Directive  |          |          |        |       |       |        |         |   ✓   |      
| Alexa Speech     |          |          |        |       |       |        |         |   ✓   |
| Analytics        |     ✓    |     ✓    |    ✓   |   ✓   |   ✓   |        |         |   ✓   |
| Audio            |     ✓    |     ✓    |    ✓   |   ✓   |       |        |         |       |
| Authorized       |     ✓    |     ✓    |        |   ✓   |   ✓   |        |         |   ✓   |
| Broadcast        |          |     ✓    |        |       |       |        |         |       |
| Buttons          |     ✓    |     ✓    |    ✓   |   ✓   |   ✓   |        |         |       |
| Command          |     ✓    |     ✓    |    ✓   |       |   ✓   |        |         |       |
| Context          |     ✓    |     ✓    |    ✓   |   ✓   |   ✓   |        |         |       |
| Conversation     |     ✓    |     ✓    |    ✓   |   ✓   |   ✓   |   ✓    |    ✓    |   ✓   |
| Debug            |     ✓    |     ✓    |    ✓   |   ✓   |   ✓   |   ✓    |    ✓    |   ✓   |
| Dialog           |          |          |        |   ✓   |       |        |         |       |
| Dialogflow.com   |    ✓     |     ✓    |    ✓   |   ✓   |   ✓   |   ✓    |    ✓    |       |
| Document         |     ✓    |     ✓    |        |       |   ✓   |        |         |       |
| Extend           |     ✓    |     ✓    |    ✓   |   ✓   |   ✓   |   ✓    |    ✓    |   ✓   |
| Generic Template |          |     ✓    |        |   ✓   |       |        |         |       |
| Image            |     ✓    |     ✓    |    ✓   |   ✓   |   ✓   |        |    ✓    |       |
| Inline Query     |     ✓    |          |        |       |       |        |         |       |
| Invoice          |     ✓    |          |        |       |       |        |         |       |
| Invoice Shipping |     ✓    |          |        |       |       |        |         |       |
| Keyboard         |     ✓    |          |        |       |       |        |         |       |
| Language         |     ✓    |     ✓    |    ✓   |   ✓   |   ✓   |   ✓    |    ✓    |       |
| Listen           |     ✓    |     ✓    |    ✓   |   ✓   |   ✓   |   ✓    |    ✓    |       |
| Log              |     ✓    |     ✓    |    ✓   |   ✓   |   ✓   |   ✓    |    ✓    |   ✓   |
| Message          |     ✓    |     ✓    |    ✓   |   ✓   |   ✓   |   ✓    |    ✓    |   ✓   |
| Messenger Menu   |          |     ✓    |        |       |       |        |         |       |
| Parse            |     ✓    |     ✓    |    ✓   |   ✓   |   ✓   |   ✓    |    ✓    |   ✓   |
| QR Code          |     ✓    |     ✓    |    ✓   |   ✓   |   ✓   |   ✓    |    ✓    |       |
| Quick Replies    |          |     ✓    |        |       |       |        |         |       |
| Recast.ai        |     ✓    |     ✓    |    ✓   |   ✓   |   ✓   |   ✓    |    ✓    |       |
| Request          |     ✓    |     ✓    |        |       |       |        |         |       |
| Rules            |     ✓    |     ✓    |    ✓   |   ✓   |   ✓   |   ✓    |    ✓    |   ✓   |
| RiveScript       |     ✓    |     ✓    |    ✓   |   ✓   |   ✓   |   ✓    |    ✓    |       |
| Topic            |     ✓    |     ✓    |    ✓   |   ✓   |   ✓   |   ✓    |    ✓    |       |
| Waiting          |     ✓    |     ✓    |        |   ✓   |       |        |         |       |
| Voice            |     ✓    |     ✓    |        |   ✓   |   ✓   |        |         |       |
| Video            |     ✓    |     ✓    |        |   ✓   |   ✓   |        |         |       |
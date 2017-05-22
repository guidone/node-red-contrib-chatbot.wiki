### Object nodes
* **Audio**: takes the `msg.payload` binary (or a local file) and sends out as audio to the chat, can track response
* **Buttons**: inline buttons for quick replies
* **Keyboard**: custom keyboard for quick replies
* **Debug**: Debug incoming messages and chat contexts (useful to get the `chatId`)
* **Image**: takes the `msg.payload` binary (or a local file) and sends out as image to the chat, can track response
* **Log**: Convert a chat message (inbound or outbound) to a single line string suitable to be sent to a log file
* **Location**: Send a location type message that will be shown with a map by the chat client
* **Message**: sends a text message from the chat bot, supports templating (variable like `{{firstName}}`, etc), tracking of response and quoting a previous comment  [All]
* **QRCode**: create a QR code image
* **Request**: request special information from the chat client like the current location or the phone numbers
* **Waiting**: sets the waiting status on the chat client (something like _your_chatbot is typing_ )
* **Voice**: create an audio mp3 from text
*  **Account Linking**: Link current session to an external account

|              | Telegram | Facebook | Smooch | Slack |
|--------------|----------|----------|--------|-------|
| Audio        |     ✓    |     ✓    |    ✓   |   ✓   |
| Buttons      |     ✓    |     ✓    |    ✓   |       |
| Keyboard     |     ✓    |          |        |       |
| Conversation |     ✓    |     ✓    |    ✓   |   ✓   |
| Debug        |     ✓    |     ✓    |    ✓   |   ✓   |
| Image        |     ✓    |     ✓    |    ✓   |       |
| Log          |     ✓    |     ✓    |    ✓   |   ✓   |
| Location     |     ✓    |     ✓    |        |       |
| Message      |     ✓    |     ✓    |    ✓   |   ✓   |
| QR Code      |     ✓    |     ✓    |    ✓   |   ✓   |
| Request      |     ✓    |          |        |       |
| Waiting      |     ✓    |     ✓    |        |       |
| Voice        |     ✓    |     ✓    |        |       |
| Menu         |          |     ✓    |        |       |
| Account Link |          |     ✓    |        |       |
| Document     |     ✓    |     ✓    |        |       |

### Parsing and flow control nodes

* **Authorized**: detect if the current chat user is authorized
* **Command**: listen to a command type message (for example `/command1`, `/my-command`, etc)
* **Language**: detect message language
* **Listen**: listen for a set of tokens, it's a very simple way to match sentences
* **Parse**: parse the incoming message searching for some type of data (string, number, date, location, contact, etc)
* **RiveScript**: use [RiveScript.com](https://www.rivescript.com/) to elaborate answers
* **Transport**: filter by type of transport

|              | Telegram | Facebook | Smooch | Slack |
|--------------|----------|----------|--------|-------|
| Authorized   |     ✓    |          |        |       |
| Command      |     ✓    |     ✓    |    ✓   |   ✓   |
| Language     |     ✓    |     ✓    |    ✓   |   ✓   |
| Listen       |     ✓    |     ✓    |    ✓   |   ✓   |
| Parse        |     ✓    |     ✓    |    ✓   |   ✓   |
| RiveScript   |     ✓    |     ✓    |    ✓   |   ✓   |
| Transport    |     ✓    |     ✓    |    ✓   |   ✓   |
| Context      |     ✓    |     ✓    |    ✓   |   ✓   |
| Api.ai       |     ✓    |     ✓    |    ✓   |   ✓   |
| Topic        |     ✓    |     ✓    |    ✓   |   ✓   |

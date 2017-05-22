### Basic Send Message
![Example Message](https://github.com/guidone/node-red-contrib-chatbot/raw/master/docs/images/example-message.png)
The first node `/hi` listen the incoming messages for the string *"/hi"*, if it finds it pass through the outpin otherwise nothing.

The second node `Hi!` simply outputs a message using the templating `Hi {{username}}!`, the message node just prepares the payload for the message, the node `Telegram Sender` actually sends out the message.

The node `Telegram Receiver` sets up some variables in the chat context flow: *firstName*, *lastName*, *chatId* , *username*, *transport*, *messageId*.
*Note*: username is only available in Telegram if it's specified in the chat settings.

### Collect Email
![Example Collect Email](https://github.com/guidone/node-red-contrib-chatbot/raw/master/docs/images/example-collect-email.png)
This is an example of how to parse the user input. The first **Email** block after the receiver just show a prompt message, note that the sender block tracks the user answer, that means that next message from the user will start from here and will be re-routed to the output to the `Telegram Sender` node.

If a valid email is found then the parsed value will be routed to the first output otherwise the second. The parsed email is available as payload or can be stored in the flow context,  for example in the `email` variable.

The **Show Email** is just a simple message block that uses templating to show variables store in flow context (or global): `Your email is {{email}}`

### Authorized Users
![Authorized Users](https://github.com/guidone/node-red-contrib-chatbot/raw/master/docs/images/example-autorized-users.png)
In the node `Telegram Receiver` it's possible to specify a comma seprated list of authorized users (either the userId or the username), for every inbound message the `authorized` boolean variable will be updated in the chat context.

The node `Authorized?` sends the message through the first output is the user is authorized, otherwise the second output.

### Send Image
![Authorized Users](https://github.com/guidone/node-red-contrib-chatbot/raw/master/docs/images/example-image.png)
This example respons to a command `/cam` in the chat sending an image.
The first node `/cam` triggers an http request (for example to the URL of a web cam), then resulting payload is sent to the `Image` node which prepares the payload for the `Telegram Sender` node.
The **/cam** command also triggers a waiting message *"Uploading a photo..."* while the image is downloaded.

### Log Chats
![Authorized Users](https://github.com/guidone/node-red-contrib-chatbot/raw/master/docs/images/example-log.png)
The Log node takes a message payload (inbound or outbound) and trasforms it in a string suitable to be appended to a log file.

```
196520947 [Guidone72] > Thu Jun 30 2016 18:46:31 GMT+0200 - /help
196520947 [Guidone72] < Thu Jun 30 2016 18:46:31 GMT+0200 - Hi this the outbound message as answer
```

### Parse Sentences
The `Listen Node` is able to detect and parse a set of simple sentence with a very simple keyword detection algorithm.
For example suppose we would like to offer the the chatbot user the option to request our curriculum vitae and deliver that by email

![Example Email](https://github.com/guidone/node-red-contrib-chatbot/raw/master/docs/images/example-email.png)

The first block listen to incoming message and verify that it matches a set of tokens, if it matches the message is routed to the first output or second output, otherwise the last one.
The `Listen Node` is configured in this way

![Example Listen Node](https://github.com/guidone/node-red-contrib-chatbot/raw/master/docs/images/example-listen.png)

All the keywords for a row must match the input message in order to have the message go through the related output. Smaller keywords requires an exact match, longer ones match with Levehnstein algorithm (so for example the keyword "building" also matches "boilding").

The token `->email` it's used to save the matched word to the chat context variable *email*.
The keyword `*` matches everything and it's generally used as a catch-all in case all previous rules failed. Remember that if a rules is matched, the following rules are skipped and not tested.

For example:
```
"send your cv to an_email@gmail.com" // ok
"send your curriculum to an_email@gmail.com" // ok
"send your curricula to an_email@gmail.com" // ok
"send your curriculum" // no, missing email
"send to an_email@gmail.com" // no, missing cv or curriculum token
```

Listen node is also capable of a basic simple analysis of the sentence (only available for **English**) and a more specific match is possible to specify also the type for a keyword.

Available types are: *word* (catches everything), *noun*, *verb*, *adjective*, *conjunction*, *adverb*, *symbol*, *date*, *determiner*, *person*, *number*, *email*, *url*, *currency*.

For a better match we can rewrite the rules in this way, in that case only valid email will be catched

![Example Listen Node](https://github.com/guidone/node-red-contrib-chatbot/raw/master/docs/images/example-listen-2.png)

The generic syntax of a token is `text-to-match[type]->variable`

* *text-to-match*: the text to match
* *type*: the type of token (verb, number, url, etc.)
* *variable*: the variable name to store the value into

A little bit of coding is required to prepare the payload for the email node

```
// get the chat context
var chat = msg.chat();
// email payload
msg.to = chat.get('email');
msg.payload = 'Hi, this is my curriculum vitae';
msg.attachments = [
  {
   filename: 'my_cv.pdf',
   path: '/my_cv.pdf'
}];
return msg;
```

The output 1 and 2 of the `Listen Node` are connected to a confirmation message to be sent back to the user: `Sending resume to {{myemail}}`. Here the variable `{{myemail}}` is automatically replaced by the value present in the chat context.

### Start a conversation
Sometimes it's useful to trigger a conversation after an external event, for example an http call or a sensor.
The `Conversation Node` is used to initialize a conversation

![Example Conversation](https://github.com/guidone/node-red-contrib-chatbot/raw/master/docs/images/example-conversation.png)

The configuration of the node requires the *chatId* of the recipient and the type of transport (*Telegram, Facebook, Slack, etc*). In order to get the *chatId* of the current user just use a Debug Node and grab it from the console log.
In order to initiate a conversation the recipient must have started the chatbot.

### Tracking answers
Complex chatbots may require to request some information to the user and then go on with the rest of the flow, in this example

![Track Conversation](https://github.com/guidone/node-red-contrib-chatbot/raw/master/docs/images/example-track.png)

The user receive a message `"Please enter your email:"`, note that the `Telegram Sender` node has an output, that means that the next message from the same user will be automatically re-routed to the rest of the flow connected to that output, continuing in this way the conversation. The `Parse Node` scan the message for the email and store it the chat context, the final message just show the captured value `"Your email is {{email}}"`.

After 5 minutes if inactivity from the user, the conversation is considered ended and the next messages will be routed the the root of the flow.
In order to enable the output pin `Telegram Sender` check the *track* option in the configuration panel.

### Send a Location
Here is an example where the chatbot request the user location. The user can share his location with the *"share"* button in **Telegram** and **Facebook** or can insert manually the address, here is the flow

![User Position](https://github.com/guidone/node-red-contrib-chatbot/raw/master/docs/images/example-position.png)

First is presented a message to the user asking to share his position, this is connected to a `Telegram Sender`  with the *tracking* option activated, the answer to this message will not start over the flow but will continue to the nodes attached to this sender output.

The answer of the user is then captured by the `Parse node`, which parse the incoming message searching for a location-type message (an object containing latitude and longitude) and it's the result of the user sharing the position with the chat client ( *Telegram* or *Facebook* ). If it doesn't match the message is routed to the second output, (this happens when the user writes his location manually) to the **Google Geolocation** node.

The final message just the coordinates `"Your position is {{location.latitude}}, {{location.longitude}}"`

### RiveScript parser
[RiveScript](https://www.rivescript.com/) is a simple scripting language for chatbots with an easy to learn syntax.

![RiveScript](https://github.com/guidone/node-red-contrib-chatbot/raw/master/docs/images/example-rivescript.png)

The most simple script
```
! version = 2.0

+ hello bot
- Hello, human!
```
If the user input matches *"Hello bot"* it returns on the first output the string *"Hello, human!"*.
If the `RiveScript node` doesn't match anything, it sends the error message to the second output.
Read the [RiveScript tutorial](https://www.rivescript.com/docs/tutorial) for all language details.

`RiveScript node` is able to read user input and store it in the chat context
```
! version = 2.0

+ my name is guido
- <set name=<star>>ok, I'll remember your name as <get name>
```
`RiveScript node` its also able to deal with topics. Topics are a way to restrict parsers context based on the user intention, for example the same the user question *"what to do next?"* could have different answers based on the user topic, for example
```
! version = 2.0

+ what to do next
- Please register, what is your email?

+ *
% please register what is your email
+ <set email=<star>><topic=registered>Thank your <get firstName>

> topic registered
  + what to do next
  - Time to buy a ticket...
< topic
```

### Api.ai
Api.ai has a powerful NLP and it's possible to exploit it through the **API.ai** node.
With **Api.ai** it's easy to parse sentences like *"I want to switch on the lights of the living room"* and extract key variables.

- **Context:** have the same meaning of **topic** in **RedBot** (do not confuse with chat context in **RedBot** ), the purpose is to restrict the working area of the parsers based on a context of the sentence. For example the words *"the email is an_email@gmail.com"* can trigger a particular action it the user is signing up with the chat bot (for example topic or context *"signup"* ) and a different one if the user intention is to send an email to someone with the chat bot (for example topic or context *"send_message"*)
* **Intent:** is a set of rules for parsing user's sentences and detect a set of entities in order to consider the sentence complete. For example in the sentence *"I want to switch on the lights in the living room"*, the entities are *Furniture* (lights), *OnOff* (on) and *Room* (living room).
By setting these entities as mandatory to consider the sentence complete, the **Api.ai** intent is able to parse them and ask further questions if the sentence is missing some informations (for example after *"I want to switch on the lights"* it could ask *"In which room?"*).
When the sentence is complete the Intent changes the context/topic, for example to *"switch_lights"*, in this way it's possible to let  **RedBot** takes action for this context.
 * **Entity:** are sets of objects of the same class. For example in a sentence like *"I want to switch on the lights in the living room"* the entity **Room** can contain: living room, kitchen, lavatory, etc

The `Api.ai node` works like a kind of loop: the first output is always connected to a message node, this allows the `Api.ai node`  to keep asking question to the user until all the intent requirements are met.
When the sentence is complete and **Api.ai** has moved  to a new topic (context in **Api.ai** ) the message is forwarded to the proper output based on the matched topic (just like the `Topic node` ).

## Chat Context
**Node Red** has two variable context *global* and *flow*, the first is available everywhere in the app, the second just in the executed flow.

 **Node-red-contrib-chatbot** adds the *chat* context where is possible to store information related to the specific user. The Receiver store here some default information like *chatId*, *username*, *authorized*, *firstName*, *lastName*, etc.

To get the chat context in a function node:

```
var chat = msg.chat();
console.log(chat.get('authorized')); // is the user authorized
console.log(chat.get('username')); // guidone72
chat.set('my_stuff', 'remember that');
```
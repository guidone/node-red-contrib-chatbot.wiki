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
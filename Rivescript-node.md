![Telegram](https://img.shields.io/badge/platform-Telegram-blue.svg?colorB=7cbaea)
![Facebook](https://img.shields.io/badge/platform-Facebook-blue.svg)
![Slack](https://img.shields.io/badge/platform-Slack-green.svg)
![Smooch](https://img.shields.io/badge/platform-Smooch-orange.svg)

Reply to an incoming message using **RiveScript**.

This node answers with a string to the first output if the script is able to elaborate a reply, otherwise a string error is sent to the second output. This node output is generally connected to a `Message Node`. The node will not try to parse command-like sentences (for example `/my_command`).

A **RiveScript** file looks like
```
! version = 2.0

+ hello bot
- Hello, human!
```
It's also able to parse the sentence and store data to the chat context
```
! version = 2.0

+ my name is guido
- &lt;set name=&lt;star&gt;&gt;ok, I'll remember your name as &lt;get name&gt;
```
**RiveScript** can get/set variables in the chat context.

You can use the chat context variable _topic_ to scope some **RiveScript** triggers into specific subjects

```
! version = 2.0

> topic name_ok
  + *
  + hello!
< topic
```
In this case the trigger _"*"_ will be executed only if the topic is _name_ok_
(it's possible to set the intent using a `Context node` or in **RiveScript** with
`{topic=new_topic}`). Note that **RiveScript**'s _topic_ and **RedBot**'s _intent_ are the same thing.

Read a **RiveScript** tutorial [tutorial here](https://www.rivescript.com/docs/tutorial)

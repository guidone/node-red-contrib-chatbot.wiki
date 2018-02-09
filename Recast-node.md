[Recast.ai](http://recast.ai) is a chatbot / AI platform that allows to easily train a bot in order to detect the user intent and extract relevant data.

For a complete tutorial about **Recast.ai** give a look [here](https://recast.ai/blog/build-your-first-bot-with-recast-ai/). The `Recast node` sends the text of the incoming message to the **Recast.ai** servers, then:

- if no _intent_ is detected, then the incoming message is redirected to the second output
- if an _intent_ is detected, then it's stored in the context variable `topic` and a key/value hash of all relevant information extracted is sent to the first output

For example, create an intent `want-drink` and train with these phrases

```
I want a martini
May I have a martini
Can I have a moscow mule
May I have a mojito
```

and mark the words "martini", "moscow mule" and "mojito" as a new entity called `drink`, then prepare a flow like this

![Recast flow](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/example-recast.png)

If the user says _"I want a martini"_, the topic will be switched to _"want-drink"_ and the output will be

```
{
  payload: { 
    pronoun: 'I', 
    number: 1, 
    drink: 'martini' 
  }
}
```
Generally after a `Recast.ai node` it's useful a `Rules node` to test the _topic_ variable and redirect the flow based on user's intent.

Grab the access token at the bottom of the **Recast.ai** page

![Recast token](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/example-recast-2.png)

![Telegram](https://img.shields.io/badge/platform-Telegram-blue.svg?colorB=7cbaea)
![Facebook](https://img.shields.io/badge/platform-Facebook-blue.svg)
![Slack](https://img.shields.io/badge/platform-Slack-green.svg)
![Smooch](https://img.shields.io/badge/platform-Smooch-orange.svg)



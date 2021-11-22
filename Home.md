![RedBot](https://github.com/guidone/node-red-contrib-chatbot/raw/master/docs/logo/RedBot_logo_small.png)

With **RedBot** you can visually build a full featured chat bot for **Telegram**, **Facebook Messenger** and **Slack** with Node-RED. ~~Almost~~ no coding skills required.

![Release](https://img.shields.io/npm/v/node-red-contrib-chatbot.svg)
![npm](https://img.shields.io/npm/dm/node-red-contrib-chatbot.svg)
![Build](https://travis-ci.org/guidone/node-red-contrib-chatbot.svg?branch=master)

> Node-RED is a tool for wiring together hardware devices, APIs and online services in new and interesting ways.

1. RedBot nodes
    * [[Alexa Card Node|Alexa-Card-node]]
    * [[Alexa Directive node|Alexa-Directive-node]]
    * [[Alexa Speech Node|Alexa-Speech-node]]
    * [[Analytics Node|Analytics-node]]
    * [[Animation node|Animation-node]]
    * [[Audio Node|Audio-node]]
    * [[Authorized Node|Authorized-node]]
    * [[Broadcast Node|Broadcast-node]]
    * [[Buttons Node|Buttons-node]]
    * [[Command Node|Command-node]]
    * [[Context Node|Context-node]]
    * [[Conversation Node|Conversation-node]]
    * [[Debug Node|Debug-node|]]
    * [[Dialog Node|Dialog-node]]
    * [[Dialogflow.com Node|Dialogflow-node]]
    * [[Document Node|Document-node]]
    * [[Extend Node|Extend-node]]
    * [[Generic Template Node|Generic-Template-node]]
    * [[Image Node|Image-node]]
    * [[Inline Query|Inline-Query-node]]
    * [[Invoice Node|Invoice-node]]
    * [[Invoice Shipping Node|Invoice-Shipping-node]]
    * [[Keyboard Node|Keyboard-node]]
    * [[Language Node|Language-node]]
    * [[List Template Node|List-Template-node]]
    * [[Log Node|Log-node]]
    * [[Message Node|Message-node]]
    * [[Messenger Menu Node|Messenger-Menu-node]]
    * [[Messenger Template Node|Messenger-Template-node]]
    * [[NLPjs Entity|NLPjs-Entity]]
    * [[NLPjs Intent|NLPjs-Intent]]
    * [[NLPjs Load|NLPjs-Load]]
    * [[NLPjs Process|NLPjs-Process]]
    * [[NLPjs Save|NLPjs-Save]]
    * [[NLPjs Train|NLPjs-Train]]
    * [[Params Node|Params-node]]
    * [[Pop Message Node|Pop-Message-node]]
    * [[Parse Node|Parse-node]]
    * [[QR Code Node|QR-Code-node]]
    * [[Quick Replies Node|Quick-Replies-node]]
    * [[Request Node|Request-node]]
    * [[Rules node|Rules-node]]
    * [[Rivescript Node|Rivescript-node]]
    * [[Slack Blocks Node|Slack-blocks-node]]
    * [[Sticker Node|Sticker-node]]
    * [[Telegram Menu Node|Telegram-Menu-node]]
    * [[Topic Node|Topic-node]]
    * [[Transport Node|Transport-node]]
    * [[Waiting Node|Waiting-node]]
    * [[Video Node|Video-node]]
    * [[Voice Node|Voice-node]]
2. Chat Platform Nodes
    * [[Alexa|Alexa-Receiver-node]]
    * [[Discord|Discord-Receiver-node]]
    * [[Facebook|Facebook-Receiver-node]]
    * [[Microsoft Teams|Microsoft-Teams-Receiver-node]]
    * [[Routee|Routee-Receiver-node]]
    * [[Slack|Slack-Receiver-node]]
    * [[Telegram|Telegram-Receiver-node]]
    * [[Twilio|Twilio-Receiver-node]]
    * [[Universal Connector|Universal-Connector-node]]
    * [[Viber|Viber-Receiver-node]]
    * [[Support Table|Support-table]]
3. [Examples](#examples)
    * [[Basic Send Message|Basic-send-message]]
    * [[Collect Email|Collect-email]]
    * [[Authorized Users|Authorized-users]]
    * [[Send image|Send-image]]
    * [[Parse sentence|Parse-sentence]]
    * [[Start a conversation|Start-conversation]]
    * [[Tracking answer|Tracking-answer]]
    * [[Send position|Send-position]]
    * [[RiveScript parser|Rivescript-parser]]
    * [[Chat commands|Chat-commands]]
4. [Advanced examples](#advanced-examples)
    * [[Prepare messages in upstream nodes|Prepare-messages-in-upstream-nodes]]
    * [[Error handling|Error-handling]]
    * [[Edit message buttons|Edit-Message-Buttons]]
    * [[Use Universal Connector with emails|Universal-connector-email]]
    * [[Universal Connector for Dialog chat platform|Universal-Connector-for-Dialog-chat-platform]]
    * [[Multi-turn dialogs with Alexa|Multi-turn-dialogs-with-Alexa]]
5. [[Mission Control|Mission-Control]]
    * [[Introduction|Mission-Control-Introduction]]
    * [[Installation|Mission-Control-Installation]]
    * [[MC Configuration|Mission-Control-Configuration]]
    * [[MC Content|Mission-Control-Content]]
    * [[MC Event|Mission-Control-Event]]
    * [[MC GraphQL|Mission-Control-GraphQL]]
    * [[MC Input|Mission-Control-Input]]
    * [[MC Output|Mission-Control-Output]]
    * [[MC Simulator|Mission-Control-Simulator]]
    * [[MC User Payload|Mission-Control-User-Payload]]
    * [[Extending Mission Control|Extending-Mission-Control]]
6. Advanced topics
    * [[Event message|Events]]
    * [[Intent message]]
    * [[Chat context|Chat-Context]]
    * [[Anatomy of a message|Anatomy-of-a-Message]]
    * [[Best practice|Best-practice]]
    * [[Deploying|Deploying-RedBot]]
    * [[Global Configuration|Global-Configuration]]
    * [[Multi-transport|Multi-transport]]
    * [[White label|White-label]]
    * [[Frequently Asked Questions|Frequently-Asked-Questions]]
7. Extensions nodes
    * [node-red-contrib-chatbot-discord](https://github.com/guidone/node-red-contrib-chatbot-discord): support for **Discord** platform
8. Third party nodes & projects
    * [Slack nodes](https://github.com/eperry/node-red-contrib-chatbot-slacknodes): List channels and users for **Slack**
    * [Chat Mediator Bot](https://github.com/joelpurra/conversation-augmentation-chat-mediator-bot): Reduce anger and improve two-way human-to-human conversations with the help of a mediating/moderating chatbot. This particular bot blocks angry messages which have a bad sentiment score from being delivered to the other chat participant
9. [[Changelog|Changelog]]
8. Test projects
    * [Amazon Alexa Sandbox](https://github.com/guidone/redbot-alexa-sandbox)    
    * [Discord Sandbox](https://github.com/guidone/redbot-discord-sandbox)
    * [Facebook Messenger Sandbox](https://github.com/guidone/redbot-facebook-sandbox)
    * [Telegram Sandbox](https://github.com/guidone/redbot-telegram-playground)
10. Development
    * [[Node boilerplate|Node-boilerplate]]
11. [Product Development Board and Roadmap](https://trello.com/b/JkrjeswQ)
Rules node is a multi-output node that allows to control the flow of the chatbot based on simple rules (for example "The topic is myTopic", "The context variable myVar is not defined").

The first rule that matches trigger the redirect of the incoming message to the related output and stops the chain of rules.

Available parameters for the `msg.payload`

| Name | Type |Description |
| --- | --- | --- |
| rules | array of [rule] | The list of rules |

The `[button]` object

| Name | Type |Description |
| --- | --- | --- |
| type | string | Type of rule: _inbound_, _outbound_, _isTopicEmpty_, _catchAll_, _isNotTopic_, _isTopic_, _hasNotVariable_, _hasVariable_ |
| topic | string | Match the rule if the flow topic matches/doesn't match the specified topic. Required for  _isNotTopic_ and _isTopic_  |
| variable | string | Match the rule if the context variable is defined/not defined. Required for _hasVariable_ and _hasNotVariable_ |


![Telegram](https://img.shields.io/badge/platform-Telegram-blue.svg?colorB=7cbaea)
![Facebook](https://img.shields.io/badge/platform-Facebook-blue.svg)
![Slack](https://img.shields.io/badge/platform-Slack-green.svg)
![Smooch](https://img.shields.io/badge/platform-Smooch-orange.svg)


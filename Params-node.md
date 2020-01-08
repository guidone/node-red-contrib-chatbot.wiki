The `Params node` is used to specify some platform related parameters or flag. For example in Telegram it's possible to deliver a message silently while in Twilio it's possible to specify the originator number (overriding the bot configuration).

The text-like values of parameters also accepts chat contexts variables. For example in **Telegram** to modify the previous sent message instead of sending a new one, just add a parameter, select platform **Telegram** then select _"Reply to message"_ and then type `{{messageId}}`

![Modify message flow](https://github.com/guidone/node-red-contrib-chatbot/blob/master/docs/images/params-node.png)

The same can obtained with in a upstream `Function node`:

```javascript
msg.payload.params = [
  { platform: 'telegram', name: 'modifyMessageId', value: '{{messageId}}'
];
return msg;
```
Available parameters for the `msg.payload`

| Name | Type |Description |
| --- | --- | --- |
| params | array of [param] | Array of parameters to send to the Sender node |

The _param_ object

| Name | Type |Description |
| --- | --- | --- |
| platform | string | The specific platform (transport) this parameter is used for (_telegram_, _slack_, _facebook_, etc)  |
| name | string | The name of the parameter  |
| value | any | The value of the parameter  |

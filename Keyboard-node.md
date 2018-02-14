Show quick alternatives (canned answers) to the users with custom peristent keyboards.

The custom keyboards can also be passed through the payload by an upstream node `Function node`:
```
msg.payload = {
  message: 'The message with the buttons',
  buttons: [
    {value: 'text 1', label: 'label of the button 1'},
    {value: 'text 2', label: 'another label'}
  ]
}
return msg;
```
Available parameters for the `msg.payload`

| Name | Type |Description |
| --- | --- | --- |
| message | string | The message text above the buttons |
| buttons| array of [button] | The list of inline buttons  |

The `[button]` object

| Name | Type |Description |
| --- | --- | --- |
| label | string | Label of the button |
| value | string | Value returned by the button |

![Telegram](https://img.shields.io/badge/platform-Telegram-blue.svg?colorB=7cbaea)